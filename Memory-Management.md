#Overview

Memory management is typically implemented in various forms at different levels of the operating system. At its core there is a physical memory manager, a virtual memory manager and a heap manager.

1. **physical memory manager** - the physical memory manager only controls 4KB-aligned page frames using physical addresses.
2. **virtual memory manager** - the virtual memory manager uses the frames allocated by the physical memory manager and maps them into the virtual address space. This also uses a separate module to manage the page directory.
3. **heap memory manager** - the heap memory manager allocates virtual memory in chunks.

#Physical Memory Manager

The physical memory manager only deals with 4-KB aligned page frames. It has a simple allocation mechanism designed for use by the virtual memory managers.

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

Once the kernel enables interrupts and the basic console system for IO, the memory management module is initialized. The first step in initialization is to process the GRUB multiboot structure passed to the kernel, and then to the memory manager via `mm_init(void *mbd, int print)`.

`mm_grub_multiboot` iterates through a list of memory maps defined by GRUB in `memory_map_t`. For each memory map we check the type field. If it is `0x01` it is identified as conventional RAM, else it is RESERVED. The main purpose of thise now is to establish a memory ceiling, as declared in *mm.h*: `unsigned int _memory_ceiling`.

After the memory maps are printed out `mm_init` finishes by defining kernel size variables and memory limits. An empty bitmap is defined and it returns with 0 frames allocated.

The other three functions currently defined are `mm_get_free_frame`, `mm_alloc_frame`, and `mm_free_frame`.

