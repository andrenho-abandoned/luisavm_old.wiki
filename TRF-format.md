The TRF format is the format used by the executables and libraries in TinyOS. It is loosely based on the [ELF format](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format).

The file is composed by a header, a section list, and the sections.

### Header 

|||
|--------|----------------------|
|`00..03`| `0x7F T R F`         |
|`04`    | TRF version (`0x01`) |
|`05`    | CPU version (`0x00`) |
|`06`    | File type (`0` = object, `1` = executable, `2` = kernel, `3` = library) |
|`07`    | Reserved             |
|`08..0B`| Entry point          |
|`0C..0F`| Reserved             |

### Section list

It is a list containing the location of each entry. The format of each one of the 16 records is:

|||
|--------|---------------------------------------|
|`00..03`| Section position (`0` = non-existent) |
|`04..07`| Section size                          |

The section index is:

|||
|---|-----------------------------------------|
|`0`| `.text` (executable code)               |
|`1`| `.bss` (statically allocated variables) |
|`2`| `.data` (global initialized variables)  |
|`3`| `.rodata` (global constants)            |
|`4`| `.comment`                              |
|`5`| `.strtab` (symbol names)                |
|`6`| `.symtab` (symbol table)                |
|`7`| `.reloc` (rellocatable symbols)         |
|`8`| `.debug` (debugging information)        |
|`9..F`| reserved                             |

Each record in section `.symtab` is defined like this:

|||
|--------|--------------------------------------------|
|`00`    | Symbol type (`0` - global, `1` - local, `2` - extern, `3` - pending) |
|`01`    | Symbol reference index (`FF` = undefined ) |
|`02..03`| String index                               |
|`04..07`| Size                                       |

Each record in section `.relloc` is defined like this:

|||
|--------|-----------------------|
|`00..03`| Offset in `.text`     |
|`04..07`| Index in symbol table |

# Example

The following imaginary application:

        .entry   main
        .section .text
    main:
        movd      [MMU_MCPY_ORIG], hello
        movd      [MMU_MCPY_DEST], [VD_TEXT]
        movw      [MMU_MCPY_SZ], 6
        movb      [MMU_CPY], 1

        .section .data
    hello:
        .ascii    "Hello!"

Will generate the following executable:

|Position|Data|Description|
|--------|----|-----------|
|`0000`|`7F 54 52 46`| Header              |
|`0004`|`01 00`      | TRF and CPU version |
|`0006`|`01`         | Executable          |
|`0007`|`00`         | Reserved            |
|`0008`|`00 00 00 00` | Entry point |
|`000C`|`00 00 00 00` | Reserved |
||
|`0010`|`00 00 00 00`| `.text` position    |
|`0014`|`00 00 00 00`| `.text` size        |
|`0018`|`00 00 00 00`| `.bss` position     |
|`001C`|`00 00 00 00`| `.bss` size         |
|`0020`|`00 00 00 00`| `.data` position    |
|`0024`|`00 00 00 00`| `.data` size        |
|`0028`|`00 00 00 00`| `.rodata` position  |
|`002C`|`00 00 00 00`| `.rodata` size      |
|`0030`|`00 00 00 00`| `.comment` position |
|`0034`|`00 00 00 00`| `.comment` size     |
|`0038`|`00 00 00 00`| `.strtab` position  |
|`003C`|`00 00 00 00`| `.strtab` size      |
|`0040`|`00 00 00 00`| `.symtab` position  |
|`0044`|`00 00 00 00`| `.symtab` size      |
|`0048`|`00 00 00 00`| `.reloc` position   |
|`004C`|`00 00 00 00`| `.reloc` size       |
|`0050`|`00 00 00 00`| `.debug` position   |
|`0054`|`00 00 00 00`| `.debug` size       |
|`0058`|`9..F`| |`00 00...`|reserved       |
||
|`0074`|`2A 10 00 00 F0 00 00 00 00`|`.text`: `movd [MMU_MCPY_ORIG], hello`|
|`007D`|`2C 14 00 00 F0 00 00 02 F0`|`.text`: `movd [MMU_MCPY_DEST], [VD_TEXT]`|
|`0085`|`2A 18 00 00 F0 06 00`      |`.text`: `movw [MMU_MCPY_SZ], 6`|
|`008C`|`22 1A 00 00 F0 01`         |`.text`: `movb [MMU_MCPY], 1`|