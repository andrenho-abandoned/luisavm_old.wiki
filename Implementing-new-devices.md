# Memory communication

The new device will use the memory to communicate with the other devices. The communication happens through a 256-bytes block of registers. If more memory is needed, the device can reserve a custom amount of device RAM (managed by the device itself).

The block of registers must use the following format:

|Position| Name            | Description         | Type |
|--------|-----------------|---------------------|------|
|`00`    |Device type      |See below            |  R   |
|`01`    |Device version   |Version of this device, starting in `0x00` |  R   |
|`02`    |Interrupt number |Interrupt number used by the device |  W  |
||||
|`D8..DB`|Device special RAM position | `0x0000_0000` if not used* | R |
|`DC..DF`|Device special RAM size | `0x0000_0000` if not used | R |
|`E0..FF`|Device name | A 32-byte descriptive name for the device |  R  |

* Don't set this register - it will be set by the machine.

# Implementation

The device should be implemented as a shared library, and must respond to the following functions:

    void*   device_init(uint32_t* ram_size);
    void    device_set8(uint8_t position, uint8_t data);
    uint8_t device_get8(uint8_t position);
    void    device_ram_set8(uint32_t position, uint8_t data);
    void    device_ram_get8(uint32_t position);

Notice that the addresses are always relative to the beginning of the registers or device RAM. So, if the address `0xA8` is requested, and the machine puts this device in the position `0xF000_AF00`, this means that the CPU requested the address `0xF000_AFA8`.