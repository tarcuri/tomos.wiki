## Goals

1. Get basic system calls implemented 
2. Continue to create OS toolchain including newlib 
3. Flesh out the PCI and ATA drivers

## Module Status
### ATA driver
Currently the ATA driver can successfully read multiple sectors using the PIO data-in command protocol with interrupts. Next I need to implement a write command along with various other diagnostic commands before I can finalize an interface for it and integrate it more into the system.
### PCI driver
I believe most of the bus enumeration code is working well, although I have some issues with IDE controllers. I've yet to detect one with the Interrupt Line and Interrupt Pin fields set.
### Paging
Basic 32-bit paging is enabled, the first 4MB of memory are identity mapped. Still a lot of work to do here.
### Memory Management/Heap
Currently I have a simple bit-mapped page allocator and a kernel heap built on top of that. Once I decide on a design I'll re-evaluate and merge these into a single kernel memory management module.
### Console & Keyboard drivers
The Keyboard driver is quite simple, but works for now. The console driver could use some basic improvements. I also need a better IO interface, so I want to try and get some libc implementation ported over.

