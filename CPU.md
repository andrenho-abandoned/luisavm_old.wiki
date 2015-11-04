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

Instructions can be classified in one of 6 types: data movement, logic, integer math, floating point math, jumps and stack.

## Data movement

Moves data from one memory location / register to another. The commands are `movb`, `movw` and `movd` that will move respectively 8-bit, 16-bit and 32-bit values. When a value or register is in `[brackets]`, this means the value fetched from that memory location, and not the value itself.

![](http://i.imgur.com/G0niBib.png)

## Logic

Execute logic operations. The result is always stored in the register of the first operand. Commands are `or`, `xor`, `and`, `shl` (shift left), `shr` (shift right) and `not`.

![](http://i.imgur.com/K8CrbQd.png)

## Integer math

Does integer mathematical operations. The result is always stored in the register of the first operand. Commands are `add` (sum), `sub` (subtraction), `cmp` (subtraction, but only set the flags), `mul` (multiplication), `idiv` (integer division), `mod` (modulo), `inc` (increment) and `dec` (decrement).

![](http://i.imgur.com/atDvtqo.png)

`cmp` is usually used right before a branch to set the branch condition.

## Floating point math

Does integer mathematical operations. The result is always stored in the register of the first operand. Commands are `add` (sum), `sub` (subtraction), `cmp` (subtraction, but only set the flags), `mul` (multiplication) and `div` (division).

![](http://i.imgur.com/MU9qbsP.png)

## Jumps

Jumps or branches to a specific position based (or not) in a condition set by the flags. The commands are:

| Command | Meaning                   | Side effects |
|---------|---------------------------|--------------|
| bz      | Branch if zero            |
| bnz     | Branch if not zero        |
| bneg    | Branch if negative        |
| bpos    | Branch if positive        |
| bv      | Branch if overflow        |
| bnv     | Branch if not overflow    |
| by      | Branch if carry           |
| bny     | Branch if not carry       |
| jmp     | Unconditional jump (goto) |
| jsr     | Jump to subroutine        | Return position is pushed into stack |
| ret     | Return from subroutine    | Return position is popped from stack |
| sys     | Call kernel system call   | Return position is pushed into stack, supervisor mode is activated |
| iret    | Return from system call   | Return position is popped from stack, supervisor mode is revoked   |

![](http://i.imgur.com/0tOErWH.png)

## Stack

Do operation in stack. Both `push` and `pop` can have `b`, `w` and `d` suffixes to identify the size to be pushed/popped from stack. `push.a` and `pop.a` pushes/pops all registers into the stack, except for `A`.

![](http://i.imgur.com/P5mL1F1.png)

# Initialization

When initialized, the CPU will contain `0x0` on all registers, except for `PC`, that will contain `0xFFFF_F000`. This way, the CPU will start executing the BIOS code.

# Interrupts

When a interruption happens, the next instruction address is stored in the stack, the supervisor mode is activated, and PC is changed to the address in the interrupt index (see [[memory map]]).