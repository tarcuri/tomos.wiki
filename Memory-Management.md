The memory manager must be aware of the size of the kernel in memory so that it can properly allocate memory around it. Two external variables, `kernel_start` and `kernel_end` are declared in **mm.h**, but they are initialized by the linker script, **linker.ld**.

Current implementation is a bit-mapped scheme where each bit in represents a single frame, 1 if it has been allocated and 0 if it is free. This is an efficient way of storing allocation flags.

# mm.h

Two external variables, `kernel_start` and `kernel_end` are initialized by the linker script.

    ENTRY (loader)

    SECTIONS{
    . = 0x00100000;
    kernel_start = 0x00100000;

    .text :{
        *(.text)
    }

    .rodata ALIGN (0x1000) : {
        *(.rodata)
    }

    .data ALIGN (0x1000) : {
        *(.data)
    }

    .bss : {
        sbss = .;
        *(COMMON)
        *(.bss)
        ebss = .;
    }

    kernel_end = .;
    }

## GRUB multiboot

For more information, see the [GRUB mutliboot specification](http://www.gnu.org/software/grub/manual/multiboot/multiboot.html).

The GRUB multiboot information structure (`multiboot_info_t`) is defined by `multiboot.h`. A void pointer to this structure is passed as the first parameter the kernel entry point. The kernel entry point is defined:

`void kernel(void *mbd, uint32_t magic, uint32_t other);`

