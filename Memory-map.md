This memory map contains shows the addressable memory in TinyVM. Addresses below `0xF000_0000` will access the RAM memory, and those above will access the memory of the devices.

| Block                                     | Size      | Beginning   |
|-------------------------------------------|-----------|-------------|
| RAM memory (virtual or not)               |      3 GB | `0000_0000` |
|                                           |           |             |
| [[System controller]]                     | 256 bytes | `F000_0000` |
| [[Video]] controller                      | 256 bytes | `F000_0100` |
| [[Disk controller]]                       | 256 bytes | `F000_0200` |
| [[Keyboard]] controller                   | 256 bytes | `F000_0300` |
| [[MMU controller|MMU]]                    | 256 bytes | `F000_0400` |
| [[Other controllers|Implementing new devices]] | 1 MB | `F000_0500` | 
|                                           |           |             |
| [[Video]] RAM                             |      4 MB | `F001_0500` |
| Other devices RAM                         |    251 MB | `F042_9100` |
| Interrupt table                           |      1 kB | `FFFF_E800` |
| System call table                         |      1 kB | `FFFF_EC00` |
| BIOS code                                 |      4 kB | `FFFF_F000` |