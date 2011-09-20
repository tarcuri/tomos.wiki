My initial goal was to get a few of the simple ATA READ commands implemented in interrupt-driven PIO mode. I was able to transfer a single block easily, but am having difficulties with multiple blocks using the READ MULTIPLE command.

With ATA READ/WRITE MULTIPLE commands data is transferred to/from the device in blocks, not sectors. Upon startup/reset a device can be configured with a default number of sectors per block. During an interrupt service for a data request, the DRQ status bit is set and the host must read/write a single data block (again, not sector.) The number of sectors per block can be configured withe the SET MULTIPLE MODE command. I believe my issues revolve around properly acknowledging an interrupt for a data block in a give MULTIPLE request. So I would issue the READ MULTIPLE command, receive and interrupt and process the first data block, but from that point on I wouldn't receive any interrupts. So, last night through frustration I was moving some things around when finally I got the READ MULTIPLE command to read multiple blocks (at 1 sector/block) with interrupts firing. However, looking at the code I am trying to understand why this works now when it didn't before.

## Initialization

The first step taken is to issue the ATA SET MULTIPLE MODE command to defined the number of sectors to be transferred per block.

    // select device 0, LBA
    __outb(ata_cmd_reg | ATA_CMD_R_DEVICE, ATA_DEV_LBA_BIT | ATA_PRI_CHANNEL);

    // set the sector multiple
    // write SECTOR COUNT only when BUSY and DRQ are clear
    if ((ata_alt_status(5) & (ATA_STATUS_BUSY | ATA_STATUS_DRQ)) == 0)
      __outb(ata_cmd_reg | ATA_CMD_R_SECTOR_COUNT, 1);
    else
      c_printf("Unable to write SECTOR COUNT register (0x%x)\n", ata_alt_status(0));

    __outb(ata_cmd_reg | ATA_CMD_R_COMMAND, ATA_SET_MULTIPLE);

    if (ata_alt_status(0) & ATA_STATUS_ERROR)
      c_printf("ERROR: ATA SET MULTIPLE\n");