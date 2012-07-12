The memory manager must be aware of the size of the kernel in memory so that it can properly allocate memory around it. Two external variables, `kernel_start` and `kernel_end` are declared in **mm.h**, but they are initialized by the linker script, **linker.ld**.

Current implementation is a bit-mapped scheme where each bit in represents a single frame, 1 if it has been allocated and 0 if it is free. This is an efficient way of storing allocation flags.

# mm.h

## GRUB multiboot

For more information, see the [GRUB mutliboot specification](http://www.gnu.org/software/grub/manual/multiboot/multiboot.html).

