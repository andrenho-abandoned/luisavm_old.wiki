The TRF format is the format used by the executables and libraries in TinyOS. It is loosely based on the [ELF format](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format).

An detailed analysis can be found in a [[example TRF application]].

The file is composed by a header, a section list, and the sections.

### Header 

|||
|--------|-------------------------------------------------------------------------|
|`00..03`| `0x7F T R F`                                                            |
|`04`    | TRF version (`0x01`)                                                    | 
|`05`    | CPU version (`0x01`)                                                    |
|`06`    | File type (`0` = object, `1` = executable, `2` = kernel, `3` = library) |
|`07`    | Reserved                                                                |
|`08..0B`| Entry point                                                             |
|`0C..0F`| Reserved                                                                |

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
|--------|----------------------------------------------------------------------|
|`00`    | Symbol type (`0` - global, `1` - local, `2` - extern, `3` - pending) |
|`01`    | Section (`0` - .text, `1` - .bss, `2` - .data, `3` - .rodata         |
|`02..03`| Unused                                                               |
|`04..07`| String index                                                         |
|`08..0B`| String length                                                        |

Each record in section `.relloc` is defined like this:

|||
|--------|-----------------------|
|`00..03`| Offset in `.text`     |
|`04..07`| Index in symbol table |
