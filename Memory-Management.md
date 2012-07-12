The memory management module will define an initial area for kernel memory to later be used by the paging module.

The memory manager must be aware of the size of the kernel in memory so that it can properly allocate memory around it. Two external variables, `kernel_start` and `kernel_end` are declared in **mm.h**, but they are initialized by the linker script, **linker.ld**.

## mm.h

### GRUB multiboot header

    The layout of the Multiboot header must be as follows:

    Offset	Type	Field Name	Note 
    0	u32	magic	required
    4	u32	flags	required 
    8	u32	checksum	required 
    12	u32	header_addr	if flags[16] is set 
    16	u32	load_addr	if flags[16] is set 
    20	u32	load_end_addr	if flags[16] is set 
    24	u32	bss_end_addr	if flags[16] is set 
    28	u32	entry_addr	if flags[16] is set 
    32	u32	mode_type	if flags[2] is set 
    36	u32	width	if flags[2] is set 
    40	u32	height	if flags[2] is set 
    44	u32	depth	if flags[2] is set
