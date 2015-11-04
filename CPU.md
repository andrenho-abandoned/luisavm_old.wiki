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

| Bit  | Flag | Meaning                          |
|------|------|----------------------------------|
|   0  |   Y  | Carry                            |
|   1  |   V  | Overflow                         |
|   2  |   Z  | Zero                             |
|   3  |   S  | Sign                             |
|   4  |  GZ  | Greater than zero                |
|   5  |  LZ  | Less than zero                   |

# Instructions

Instructions can be classified in one of 6 types: data movement, logic, math, floating point math, jumps and stack.

## Data movement

Moves data from one memory location / register to another. The commands are `movb`, `movw` and `movd` that will move respectively 8-bit, 16-bit and 32-bit values. When a value or register is in `[brackets]`, this means the value fetched from that memory location, and not the value itself.

![](http://i.imgur.com/G0niBib.png)

## Logic

Execute logic operations. The result is always stored in the register of the first operand. Commands are `or`, `xor`, `and`, `shl` (shift left), `shr` (shift right) and `not`.

![](http://i.imgur.com/K8CrbQd.png)

# Initialization

When initialized, the CPU will contain `0x0` on all registers, except for `PC`, that will contain `0xFFFF_F000`. This way, the CPU will start executing the BIOS code.

# Interrupts

