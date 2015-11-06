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