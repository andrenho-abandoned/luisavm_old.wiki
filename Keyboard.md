When keys are pressed in the keyboard, they are stored in a queue. 

The keyboard controller contain the following fields:

| Position             | Name            | Description                          | Type |Constant name      |
|----------------------|-----------------|--------------------------------------|------|-------------------|
|`F000_0300`           | Device type     | `0x04` - Keyboard controller         |  R   | `KBD_DEVICE_TYPE` |
|`F000_0301`           | Device version  | `0x00`                               |  R   | `KBD_VERSION`     |
|`F000_0302`           | Interrupt number | Set the interrupt when the a key is pressed/released | R/W | `KBD_INTERRUPT` |
|`F000_0303`           | Read last event | Read last event and remove key from queue | W | `KBD_READ` |
|`F000_0304..F000_0305`| Key             | Return value 1 (key pressed / released)   | R | `KBD_KEY`  |
|`F000_0306`           | Event           | Return value 2 (0x1 - pressed, 0x2 - released) | R | `KBD_EVENT` |
||||
|`F000_00D8..F000_00DB`|Device special RAM position | Fixed `0x0000_0000` | R ||
|`F000_00DC..F000_00DF`|Device special RAM size | Fixed `0x0000_0000` | R ||
|`F000_03E0..F000_03FF`|Device name | `TINY KEYBOARD CTRL v0` | R | `KBD_DEV_NAME` |