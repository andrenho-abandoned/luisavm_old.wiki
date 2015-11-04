TinyCPU is a 32-bit RISC CPU.

# Architecture

TinyCPU contains 16 registers, of 32-bit size each:

| Code           | Register | Purpose                       | Can be changed indirectly by the CPU? |
|----------------|----------|------------------------------------------------|------|
| `0x0` to `0xB` | A to L   | Generic 32-bit registers                       |  No  |
| `0xC`          | FP       | Frame pointer                                  |  No  |
| `0xD`          | SP       | Stack pointer                                  |  Yes |
| `0xE`          | PC       | Program counter - contains the current address |  Yes |
| `0xF`          | FL       | Flags (see below)                              |  Yes |

The flags (FL) are the following;

| Byte | Flag | Meaning                          |
|------|------|----------------------------------|
|   0  |   Y  | Carry                            |
|   1  |   V  | Overflow                         |
|   2  |   Z  | Zero                             |
|   3  |   S  | Sign                             |
|   4  |  GZ  | Greater than zero                |
|   5  |  LZ  | Less than zero                   |
