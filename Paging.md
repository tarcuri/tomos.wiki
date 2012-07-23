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

##Page Table

