# Source program format

### Statement 

    [label:] operator operand [;comment]
or

    [;comment]

### Labels

| | |
|--------------|--------------|
| Global label | `@my_label:` |
| Static label | `my_label:`  |
| Local label  | `.my_label:` |

### Operands

* Multiple operands are separated by comma: `A, 0x64`
* Numbers can be decimal (`77`), hexadecimal (`0x4D`) or binary (`0b100_1101`)
* Numbers can be negative
* Floating point numbers are separated by a point (`.`)
* Number or register between brackets refer to the value in this memory position, and not the value itself (`[0x312]`)

