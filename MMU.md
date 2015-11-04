Memory can be accessed in two ways: **physical** and **logical**. 

# Physical access

When accessing the memory physically, the MMU will simply fetch the byte in the requested position. In this case, the access is limited by the memory size. If the memory is accessed above the memory size, the MMU will fetch the byte 0x00 and the error OUT_OF_BOUNDS will the set in the MMU.

# Logical access

If virtual memory is active, then the access is done logically (see below). The virtual memory can be activated by setting the 16h bit of the VMEM, like this:

    movd    A, [VMEM]         ; fetch the VMEM register
    or      A, (1 << 16)      ; set the 16h bit
    movd    [VMEM], A         ; store the VMEM register


