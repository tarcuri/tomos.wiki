The memory management module will define an initial area for kernel memory to later be used by the paging module.

The memory manager must be aware of the size of the kernel in memory so that it can properly allocate memory around it. Two external variables, `kernel_start` and `kernel_end` are declared in **mm.h**, but they are initialized by the linker script, **linker.ld**.

## mm.h

