My initial goal was to get a few of the simple ATA READ commands implemented in interrupt-driven PIO mode. I was able to transfer a single block easily, but am having difficulties with multiple blocks using the READ MULTIPLE command.

With ATA READ/WRITE MULTIPLE commands data is transferred to/from the device in blocks, not sectors. Upon startup/reset a device can be configured with a default number of sectors per block. During an interrupt service for a data request, the DRQ status bit is set and the host must read/write a single data block (again, not sector.) The number of sectors per block can be configured withe the SET MULTIPLE MODE command. I believe my issues revolve around properly acknowledging an interrupt for a data block in a give MULTIPLE request. So I would issue the READ MULTIPLE command, receive and interrupt and process the first data block, but from that point on I wouldn't receive any interrupts. So, last night through frustration I was moving some things around when finally I got the READ MULTIPLE command to read multiple blocks (at 1 sector/block) with interrupts firing. However, looking at the code I am trying to understand why this works now when it didn't before.

## ATA PIO data-in command protocol

I am working on a basic ATA driver for my project OS and my goal is to implement interrupt driven programmed IO (PIO) first, and then try DMA after. I've had problems with consecutive interrupts on certain commands, particularly PIO data-in commands. I was hoping we could get agreement on what this protocol actually means. I am looking at this at the perspective of an interrupt driven implementation, as I think it is important to understand.

[b]PIO data-in protocol[/b]

The data-in protocol defines that when a host writes a data-in command, and a device is selected with nIEN=0, the host shall enter the INTRQ_wait state.  From there, the shall wait for INTRQ to be asserted. At this point I would expect to have an ISR configured which is aware of the impending data transfer and has proper data structures in place (initialized before the data-in command.)

Once the INTRQ is asserted, the host should enter a Check_Status state. During Check_Status, the host waits for BSY to clear and DRQ to be set. Having said that, I would think an ISR should temporarily clear CPU interrupts ("cli"), and then check the Alternate Status register (which doesn't clear processor interrupts) to make sure or wait for BSY to clear and DRQ to set. Once that is done, you transfer a single [i]block[/i] of data. A block can be a number of sectors, which from what I've read can be configured on most devices with the SET MULTIPLE MODE command. Most people use inline assembly to transfer the data words, but I've use a for loop in C to get a quick implementation going.

The ATA spec states that if a host has read the DRQ block and all data for command has not been transferred (we have more blocks to go), and if nIEN is clear, that we should return to the INTRQ_wait state for another interrupt to let us know when we can transfer the next block. If this was the last block, simple return to Host_idle state.

## Initialization

The first step taken is to issue the ATA SET MULTIPLE MODE command to defined the number of sectors to be transferred per block.

    // select device 0, LBA
    __outb(ata_cmd_reg | ATA_CMD_R_DEVICE, ATA_DEV_LBA_BIT | ATA_PRI_CHANNEL);

    // set the sector multiple
    // write SECTOR COUNT only when BUSY and DRQ are clear
    __outb(ata_cmd_reg | ATA_CMD_R_SECTOR_COUNT, 1);
    __outb(ata_cmd_reg | ATA_CMD_R_COMMAND, ATA_SET_MULTIPLE);

Now here is where it gets interesting. SET MULTIPLE MODE is a ATA non-data command. You issue the command, and if interrupts are enabled, you simply wait for busy to clear and return from the ISR. In this case, I just read the STATUS register to clear the pending interrupt (at this point processor interrupts are still off) and then clear the nIEN bit in the control register.

    // clear pending interrupt
    __inb(ata_cmd_reg | ATA_CMD_R_STATUS);

    // clear nIEN
    __outb(ata_ctrl_reg | ATA_CTRL_R_DEVICE, 0x0);

The problem is that if I don't clear the interrupt by reading the STATUS register it never goes away. That is, the interrupt keeps firing. In my ISR I send the EOI to both the master and slave PICs before executing an `sti` instruction and returning from the ISR. I guess what this implies is that the proper way to service an ATA interrupt is to handle its specifics first (r/w data, etc) and then read the STATUS register to sort of acknowledge the interrupt. I do a similar thing when issuing the IDENTIFY DEVICE command

## READ MULTIPLE

Before the ISR gets executed, I issue a READ MULTIPLE command.

    current_disk_request = dr;

    unsigned char status = ata_alt_status(0);
    while ((status & ATA_STATUS_BUSY) || !(status & ATA_STATUS_READY))
      status = ata_alt_status(0);

    // inputs
    __outb(ata_cmd_reg | ATA_CMD_R_DEVICE, ATA_DEV_LBA_BIT | ATA_PRI_CHANNEL
                     | ((dr->lba >> 24) & 0xF));

    __outb(ata_cmd_reg | ATA_CMD_R_SECTOR_COUNT, dr->num_blocks);
    __outb(ata_cmd_reg | ATA_CMD_R_LBA_LOW, dr->lba & 0xFF);
    __outb(ata_cmd_reg | ATA_CMD_R_LBA_MID, (dr->lba >> 8) & 0xFF);
    __outb(ata_cmd_reg | ATA_CMD_R_LBA_HIGH, (dr->lba >> 16) & 0xFF);

    __outb(ata_cmd_reg | ATA_CMD_R_COMMAND, ATA_READ_MULTIPLE);

From there it just enters a loop probing the disk request structure waiting for the ISR to fill its buffer.

## ISR

Now something else happens in the ISR when we receive the first interrupt. After executing `cli`, I found (through trial + error) that I don't receive successive interrupts unless I first set the nIEN bit here at the beginning of the ISR. There are probably other factors at play, but comment this single line and interrupts won't continue to fire.

    asm("cli");
    __outb(ata_ctrl_reg | ATA_CTRL_R_DEVICE, ATA_DEV_CONTROL_nIEN);

From there we get a pointer to our current write location in the buffer and read in a data block.

     int i;
     for (i = 0; i <  DISK_BLOCK_SIZE/2; ++i)
          *buf++ = __inw(ata_cmd_reg | ATA_CMD_R_DATA);

     current_disk_request->blocks_complete += ((i*2)/DISK_BLOCK_SIZE);

Through some printf's I noticed that DRQ is clear after reading a block (as it should be.) If there is another block to be transferred, we clear nIEN (again this seems to be required), send EOI to both PICs and then execute `sti` and wait for the next interrupt. If after reading a block our request is complete, we update the disk request and read the STATUS register. Without reading the STATUS register, another interrupt fires even though we read SECTOR_COUNT sectors. Now, after looking back at the ATA spec, section 6.3 states that the device shall enter the interrupt pending state when any command except a PIO data-int command completes successfully. READ MULTIPLE is a PIO data-in command so I am confused as to why I get the final interrupt (and need to read STATUS to clear it.) Note: after completion the ISR exits in the same way:

    __outb(ata_ctrl_reg | ATA_CTRL_R_DEVICE, 0x00);
    __outb(PIC_MASTER_CMD_PORT, PIC_EOI);
    __outb(PIC_SLAVE_CMD_PORT, PIC_EOI);

    asm("sti");

## Questions

What is the proper way to handle an ATA interrupt? After initially reading the documentation I thought that sending an EOI to the PICs was enough. When I expect more data (i.e. only some of the requested blocks have been read) I can just send the EOIs and wait for the next interrupt. However, when I've read all the data and don't expect any more interrupts I need to read the STATUS register to clear the pending one. One would think that if that was the case, that all interrupts would be handled the same way (by reading the STATUS register), but if I read it before all my blocks have been transferred no more interrupts arrive and I wait forever for the next interrupt.

How do I pinpoint differences in emulators? The code I have now works on VirtualBox with the PIIX3 chipset, but on both Bochs and Qemu I never successive interrupts (my original problem.) They do seem to generate the first interrupt, but from there I am not sure what happens. Either way I need to figure out the differences so that I can make the driver handle all cases.

What is the proper way to complete a PIO data-in command? Reading the ATA spec one might think that after the last data block has been transferred, that you simply send the EOIs to the PICs and return from the ISR (to HOST IDLE as the spec says.) However, I found that unless I read the STATUS register after transferring the last block that I receive another interrupt (STATUS: 0x50 - BUSY, OVERLAPPED MODE SERVICE REQUEST).