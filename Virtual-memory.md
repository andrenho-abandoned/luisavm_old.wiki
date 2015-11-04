It is possible to activate the memory indirectly through **Virtual Memory**. In this case, the MMU will access the memory indirectly. When the CPU request a memory byte from the MMU, the MMU will lookup the position in a page table to search for the physical position. This has the following advantages:

* By creating several page tables, it is possible to make that several processes see the full memory as if were their own, easing the development and avoiding that processes access memory from other processes;
* It is possible to establish different permissions for different memory pages. A page, for example, might be only accessible by the kernel;
* It is possible to create pages outside of the memory, thus allowing more memory to be addressable than what is available in the device.

# Memory address translation

The image below illustrates how the logical access works. The VMEM register contains the **Page directory** address. The page directory points to multiple page tables, and the page table points to a page in memory. 

![](http://i.imgur.com/FdSk1Cj.png)

The way the access works is exemplified below.

![](http://i.imgur.com/t2sgY11.png)

The VMEM register can be changed every time the OS changes the active process. This way, each process can have its own memory.

# Page details

Each page contains `0x1000` bytes (4 kB, or 4096 bytes). Since each index is 4 bytes long, there are 1024 indexes in each page.

![](http://i.imgur.com/mfFQ8e2.png)

# Activating the Virtual Memory

If virtual memory is active, then the access is done logically (see below). The virtual memory can be activated by setting the 17h bit of the VMEM, like this:

    movd    [MMU_VMEM], (1 << 16) | 0xFAB

This will activate the Virtual Memory, and will set the memory page to `0xFAB`.
