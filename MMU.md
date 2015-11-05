# Memory access types

Memory can be accessed in two ways: **physical** and **logical**. 

When accessing the memory physically, the MMU will simply fetch the byte in the requested position. In this case, the access is limited by the memory size. If the memory is accessed above the memory size, the MMU will fetch the byte `0x00` and the error `OUT_OF_BOUNDS` will the set in the MMU.

It is possible to access the memory indirectly (logically) via [[Virtual Memory]].

# Device memory (above `0xF000_0000`)

Memory positions above `0xF000_0000` will access the devices' memories. This means that the maximum addressable space for RAM is 3GB. See [[Memory map]] for the details on which device will use each block of memory.

# The MMU

The MMU controls how the memory is accessed. The MMU area goes from `0xF000_0400` to `0xF000_04FF`. Of particular interest are the following positions:

| Position   | Name            | Description         | Type |Constant name     |
|------------|-----------------|---------------------|------|------------------|
|`F000_0000` |Device type      |`0x01` - MMU         |  R   |`MMU_DEVICE_TYPE` |
|`F000_0001` |MMU version      |`0x00`               |  R   |`MMU_VERSION`     |
|`F000_0002` |Interrupt number |Set the interrupt used by the MMU when an error ocurrs| W | `MMU_INTERRUPT` |
|`F000_0003` |Supervisor mode  |Active when `!= 0x00`| R/W  |`MMU_SUPERVISOR`  |
|`F000_0004` |Last error       |See error table below| R/W  |`MMU_ERROR `      |
||||
|`F000_0008..F000_040B`|Physical memory size | Total physical memory size| R | `MMU_PHY_SIZE` |
|`F000_000C..F000_040F`|VMEM register | See [[virtual memory]] | R/W |`MMU_VMEM`|
|`F000_0010..F000_0413`|Copy memory (origin) | Copy memory parameter (origin address) | R/W | `MMU_MCPY_ORIG` |
|`F000_0014..F000_0417`|Copy memory (destination) | Copy memory parameter (destination address) | R/W | `MMU_MCPY_DEST` |
|`F000_0018..F000_0419`|Copy memory (size) | Copy memory parameter (size) | R/W | `MMU_MCPY_SZ` |
|`F000_0019`|Copy memory (execute) | Run memory copy | W | `MMU_MCPY` |
||||
|`F000_00D8..F000_00DB`|Device special RAM position | Fixed `0x0000_0000` | R ||
|`F000_00DC..F000_00DF`|Device special RAM size | Fixed `0x41_8C00` | R ||
|`F000_00E0..F000_00FF`|Device name | `TINYMMU v0` | R | `MMU_DEV_NAME` |

# Errors

If an error happens during a MMU operation, the interrupt defined in `MMU_INTERRUPT` will be called, and MMU_ERROR will contain one of the following:

| MMU_ERROR value | Constant | Explanation         | Can happen in physical mode? | Can happend in virtual mode? |
|-----------------|----------|---------------------|------------------------------|------------------------------|
| `0x00` | `MMU_NO_ERRORS`     | No errors happened                      | Yes | Yes |
| `0x01` | `MMU_OUT_OF_BOUNDS` | Memory addressed above the memory size  | Yes | No  |
| `0x04` | `MMU_PAGE_FAULT`    | Memory position is not paged            | No  | Yes |
| `0x08` | `MMU_UNAUTH_WRITE`  | Tried to write read-only memory address | No  | Yes |
| `0x10` | `MMU_UNAUTH_EXEC`   | Tried to load non-executable memory address for execution | No | Yes |
| `0x20` | `MMU_UNAUTH_ACCESS` | Tried to access supervisor only memory address in used mode | No | Yes |

# Fast memory copy

The MMU can fast copy a block of memory (`memcpy`). It is called by filling the parameters MMU_MCPY_ORIG, MMU_MCPY_DEST and MMU_MCPY_SZ, and setting MMU_MCPY to 0x1. Example: copy 256 bytes from 0x1234 to 0xABCD:

    movd    0x1234, [MMU_MCPY_ORIG]
    movd    0xABCD, [MMU_MCPY_DEST]
    movd    256, [MMU_MCPY_SZ]
    movb    1, [MMU_CPY]