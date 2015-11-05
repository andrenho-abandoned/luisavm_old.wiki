Disk access is controlled via the disk controller. Of particular interest are the following positions:

| Position             | Name            | Description                          | Type |Constant name      |
|----------------------|-----------------|--------------------------------------|------|-------------------|
|`F000_0200`           | Device type     | `0x03` - Disk controller             |  R   | `DSK_DEVICE_TYPE` |
|`F000_0201`           | Device version  | `0x00`                               |  R   | `DSK_VERSION`     |
|`F000_0202`           | Interrupt number | Set the interrupt when the disk finishes reading / writing | R/W | `DSK_INTERRUPT` |
|`F000_0203`           | Disk count      | Number of disks avaliable (max 4)    |  R   | `DSK_COUNT`       |
|`F000_0204..F000_0207`| Disk position   | Parameter 2 (disk position)          |  R/W | `DSK_POS`         |
|`F000_0208..F000_020B`| Size            | Parameter 3 (size to be read or written) |R/W| `DSK_SZ`         |
|`F000_020C..F000_020F`| Memory origin/destination | Parameter 4 (memory origin or destination) |R/W| `DSK_MEM` |
|`F000_0210`           | Disk number     | Parameter 1 (disk number)            |  R/W | `DSK_NUMBER`      |
|`F000_0211`           | Execute         | Run command (`0x1` - read, `0x2` - write) |W| `DSK_RUN`         |
||||
|`F000_00D8..F000_00DB`|Device special RAM position | Fixed `0x0000_0000` | R ||
|`F000_00DC..F000_00DF`|Device special RAM size | Fixed `0x0000_0000` | R ||
|`F000_02E0..F000_02FF`|Device name | `TINY DISK CTRL v0` | R | `DSK_DEV_NAME` |

Example: read 512 bytes from the disk #0 position 0x1234 into memory position 0xABCD:

    movd   0, [DSK_NUMBER]
    movd   0x1234, [DSK_POS]
    movd   512, [DSK_SZ]
    movd   0xABCD, [DSK_MEM]
    movb   1, [DSK_RUN]

It is important to notice that, in the emulator, the disk images are auto-expandable. The disk will grow when a byte is written, but if a byte is read from a position higher than the size of the image, it will return `0x00` but will not grow the image.