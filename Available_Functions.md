# Available Functions

[Español](./Funciones-Disponibles)

The project VIs are organized in folders.

## Basicas

VIs used by the examples. All of them take the VISA resource and the channel number.

| VI | What it does |
|---|---|
| `Open.vi` | Opens the serial port at 115200 baud and leaves the board ready |
| `Close.vi` | Closes the port (always use it at the end) |
| `Digital_Write.vi` | Writes a digital value to a DO channel |
| `Digital_Read.vi` | Reads a DI channel and returns the state |
| `Analog_Read.vi` | Reads an AI channel and returns a value from 0 to 4095 |
| `Analog_Write.vi` | Writes a value from 0 to 255 to the DAC (boards with DAC only) |
| `PWM_Write.vi` | Writes a duty cycle from 0 to 255 at 1 kHz to a PWM channel |

## Avanzadas

| VI | What it does |
|---|---|
| `Neopixel_All.vi` | Sets one color on the whole NeoPixel strip |
| `Neopixel_Sel.vi` | Sets a color on a single pixel of the strip |

## Interno

Support VIs used by the others. Students should not modify them.

| VI | What it does |
|---|---|
| `CMD2.vi` | Sends a command and reads the 2-byte response |
| `CMDLinea.vi` | Sends a command and reads the response up to the newline |
| `Probador.vi` | Tests the communication with the board |
| `Shell_exec.vi` | Runs a Windows program from LabVIEW (for example, to open the flasher) |

## Firmware functions

The firmware offers more functions than the basic VIs. They are used by sending the corresponding command (see [Communication](./LabVIEW-ESP32-Communication)) and the advanced examples show them:

| Function | Command | Example |
|---|---|---|
| Servo (0 to 180 degrees) | `08` | `Servo_Control_Ex.vi` |
| NeoPixel, all or one | `03`, `04`, `0A` | `Neopixel_Control_Ex.vi` |
| 16x2 I2C LCD | `09` | `LCD_I2C_Ex.vi` |
| Board identity | `EF` | `Board_Info_Ex.vi` |
| Function generator on the DAC (ESP32 Wrover only) | `D0`, `D1`, `D2` | `Function_Generator_Ex.vi` |
| WiFi, FTP and SD (ONLINE) | `C1` to `C6` | no VI, handled from the Flasher and the Tester |

Any command can be sent with `CMD2.vi` and `CMDLinea.vi`. There are byte examples in [Communication](./LabVIEW-ESP32-Communication#frame-examples).

## Conventions

- Channels start at 0.
- An `XX` response means channel out of range or function not available on the board.
- Always end the program with the **Stop** button, not the abort button, so `Close.vi` releases the port.
