# Memory access types

Memory can be accessed in two ways: **physical** and **logical**. 

When accessing the memory physically, the MMU will simply fetch the byte in the requested position. In this case, the access is limited by the memory size. If the memory is accessed above the memory size, the MMU will fetch the byte `0x00` and the error `OUT_OF_BOUNDS` will the set in the MMU.

It is possible to access the memory indirectly (logically) via Virtual Memory. See [this page](https://github.com/andrenho/tinyvm/wiki/Virtual-memory) for details.

# Device memory (abova `0xF000_0000`)

Memory positions above `0xF000_0000` will access the devices' memories. This means that the maximum addressable space for RAM is 3GB. See [Memory map](https://github.com/andrenho/tinyvm/wiki/Memory-map) for the details on which device will use each block of memory.