# Memory access types

Memory can be accessed in two ways: **physical** and **logical**. 

When accessing the memory physically, the MMU will simply fetch the byte in the requested position. In this case, the access is limited by the memory size. If the memory is accessed above the memory size, the MMU will fetch the byte `0x00` and the error `OUT_OF_BOUNDS` will the set in the MMU.

It is possible to access the memory indirectly (logically) via Virtual Memory. See [this page](https://github.com/andrenho/tinyvm/wiki/Virtual-memory) for details.

# Device memory (above `0xF000_0000`)

Memory positions above `0xF000_0000` will access the devices' memories. This means that the maximum addressable space for RAM is 3GB. See [Memory map](https://github.com/andrenho/tinyvm/wiki/Memory-map) for the details on which device will use each block of memory.

# The MMU

The MMU controls how the memory is accessed. The MMU area goes from `0xF000_0400` to `0xF000_04FF`. Of particular interest are the following positions:

| Position   | Name            | Description         | Type |Constant name     |
|------------|-----------------|---------------------|------|------------------|
|`F000_0400` |Device type      |`0x05` - MMU         |  R   |`MMU_DEVICE_TYPE` |
|`F000_0401` |MMU version      |`0x00`               |  R   |`MMU_VERSION`     |
|`F000_0402` |Interrupt number |Set the interrupt used by the MMU when an error ocurrs| W | `MMU_INTERRUPT` |
|`F000_0403` |Supervisor mode  |Active when `!= 0x00`| R/W  |`MMU_SUPERVISOR`  |
|`F000_0404` |Last error       |See error table below| R/W  |`MMU_ERROR `      |
|`F000_0408..F000_040B`|Physical memory size | Total physical memory size| R | `MMU_PHY_SIZE` |
|`F000_040C..F000_040F`|VMEM register | See [virtual memory](https://github.com/andrenho/tinyvm/wiki/Virtual-memory)| R/W |`MMU_VMEM`|
