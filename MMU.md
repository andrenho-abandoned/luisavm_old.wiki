Memory can be accessed in two ways: **physical** and **logical**. 

# Physical access

When accessing the memory physically, the MMU will simply fetch the byte in the requested position. In this case, the access is limited by the memory size. If the memory is accessed above the memory size, the MMU will fetch the byte `0x00` and the error `OUT_OF_BOUNDS` will the set in the MMU.

# Logical access

It is possible to activate the memory indirectly through **Virtual Memory**. In this case, the MMU will access the memory indirectly. When the CPU request a memory byte from the MMU, the MMU will lookup the position in a page table to search for the physical position. This has the following advantages:

* By creating several page tables, it is possible to make that several processes see the full memory as if were their own, easing the development and avoiding that processes access memory from other processes;
* It is possible to establish different permissions for different memory pages. A page, for example, might be only accessible by the kernel;
* It is possible to create pages outside of the memory, thus allowing more memory to be addressable than what is available in the device.

If virtual memory is active, then the access is done logically (see below). The virtual memory can be activated by setting the 17h bit of the VMEM, like this:

    movd    A, [VMEM]         ; fetch the VMEM register
    or      A, (1 << 16)      ; set the 16h bit
    movd    [VMEM], A         ; store the VMEM register

The first 16 bytes of the VMEM point to the memo
