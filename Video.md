# Video controller

The video controller contains the following registers:

| Position             | Name            | Description                          | Type |Constant name     |
|----------------------|-----------------|--------------------------------------|------|------------------|
|`F000_0100`           | Device type     | `0x02` - Video                       |  R   | `VD_DEVICE_TYPE` |
|`F000_0101`           | Device version  | `0x00`                               |  R   | `VD_VERSION`     |
|`F000_0102`           | Interrupt number | Set the interrupt when the the screen is resized | R/W | `VD_INTERRUPT` |
|`F000_0103`           | Video mode      | Set video mode - see below           |  R/W | `VD_MODE`        |
||||
|`F000_00D8..F000_00DB`|Device special RAM position | Fixed `0xF001_0500` | R ||
|`F000_00DC..F000_00DF`|Device special RAM size | Fixed `0x0000_0000` | R ||
|`F000_01E0..F000_01FF`|Device name | `TINY VIDEO CTRL v0` | R | `VD_DEV_NAME` |

# Video modes

The following video modes are avaliable:

| Video mode | Description          |
|------------|----------------------|
|  0x0       | No video             |
|  0x1       | Text display         |
|  0x2       | Graphical display    |


# Text mode

If text mode is chosen, then the following registers are also avaliable:

| Position             | Name              | Description                          | Type |Constant name     |
|----------------------|-------------------|--------------------------------------|------|------------------|
|`F000_0104..F000_0105`| Number of lines   | Number of lines                      |  R   | `VD_NLINES`      |
|`F000_0106..F000_0107`| Number of columns | Number of columns                    |  R   | `VD_NCOLUMNS`    |

The VRAM data, in text mode, contains the following:

| Position             | Size  | Description                    | Constant name |
|----------------------|-------|--------------------------------|---------------|
|`F001_0500..F001_0900`| 1 kB  | Palete (256 colors in RGBA)    | `VD_PALETTE`  |
|`F002_0000..F002_FFFF`| 64 kB | Text characters (max 250*200)  | `VD_TEXT`     |
|`F003_0000..F003_FFFF`| 64 kB | Text foreground color          | `VD_TX_FG`    |
|`F004_0000..F004_FFFF`| 64 kB | Text background color          | `VD_TX_BG`    |
|`F005_0000..F005_FFFF`| 64 kB | Text style                     | `VD_TX_STYLE` |

# Graphics

TODO