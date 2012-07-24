#x86 Paging

The x86 MMU uses two tables, the paging directory and the paging table. Each can contain 1024 4-byte entries.

##Page Directory

The paging directory contains up 1024 page directory entries. A page directory entry is 32 bits long:

    12-31: page table 4-kb aligned address
    9-11 : available
    8    : G - ignored
    7    : S - page size (0 for 4kb)
    6    : O - ???
    5    : A - accessed
    4    : D - cache disabled
    3    : W - write through
    2    : U - user/supervisor
    1    : R - read/write
    0    : P - present

A page directory entry (PDE) is selected using using the physical address:

    32-39: all 0
    12-31: are from CR3
    2-11 : are bits 22-31 of the linear address
    0-1  : are 0

Therefore each PDE controls access to a 4MB region of linear address space.

##Page Table

A page table entry (PTE) is selected using the physical address:

    32-39: all 0
    12-31: are from the PDE
    2-11 : are bits 12-21 of the linear address
    0-1  : are 0

##Physical Address

A PTE maps a 4KB page, the final physical address is computed as follows:

    32-39: all 0
    12-31: are from the PTE
    0-11 : are from the original linear address

Therefore the first 12 bits of the original linear address calculate an offset into the selected page.

![x86 32-bit Paging](http://blogs.msdn.com/cfs-filesystemfile.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-46-66/7673.32bit_2D00_addr.png)


