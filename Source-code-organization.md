The source code is organized in the following directories:

| Directory      | Description                                  |
|----------------|----------------------------------------------|
| `/host`        | Host (PC) applications source                |
| `/host/emu`    | TinyVM emulator and debugger                 |
| `/host/tinyfs` | Application to create TinyFS disk images     |
| `/host/tas`    | TinyVM assembler                             |
| `/host/tlink`  | TinyVM linker                                |
| `/host/trflib` | Library for creating TRF files               |
|||
| `/guest`       | Guest (TinyVM) application sources           |
| `/guest/bios`  | TinyVM BIOS                                  |
| `/guest/tinyos`| TinyOS (Operating system for TinyVM)         |



### Development order

|  #  | Place | Package           | Status |
|-----|-------|-------------------|--------|
|  1  | host  | TinyFS            | Done   |
|  2  | host  | TRFlib            |
|  3  | host  | tas               |
|  4  | host  | tlink             |
|  5  | host  | TinyVM (emulator) |
|  6  | guest | BIOS              |
|  7  | guest | TinyOS            |
|  8  | guest | tdbg (debugger)   |
|  9  | guest | tvi (editor)      |
| 10  | guest | tas               |
| 11  | guest | tlink             |
