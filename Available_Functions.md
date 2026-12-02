# Available Functions

[Español](./Funciones-Disponibles)

The project VIs are organized in four folders. All of them talk to the board through the [serial protocol](./LabVIEW-ESP32-Communication); this page only explains what each one does.

| Folder | What it is for |
|---|---|
| `Basicas` | Opening and closing the connection, and basic inputs and outputs |
| `Avanzadas` | Servo, NeoPixel, LCD, function generator and identity |
| `Interno` | Support VIs used by the others |
| `Ejemplos` | Complete programs that use the VIs above (see [Examples](./Examples)) |

## Basicas

All of them take the VISA resource and, where it applies, the channel number.

| VI | What it does | Command |
|---|---|---|
| `Open.vi` | Opens the serial port at 115200 baud and leaves the board ready | |
| `Close.vi` | Closes the port. Always use it at the end | |
| `Ping.vi` | Checks that the board answers | `F0` |
| `Digital_Write.vi` | Writes a digital value to a DO channel | `01` |
| `Digital_Read.vi` | Reads a DI channel and returns the state | `02` |
| `Analog_Read.vi` | Reads an AI channel and returns the ADC counts (0 to 4095, or 0 to 1023 on Uno and Nano) | `05` |
| `Analog_Write.vi` | Writes a value from 0 to 255 to the DAC (boards with DAC only) | `06` |
| `PWM_Write.vi` | Writes a duty cycle from 0 to 255 at 1 kHz to a PWM channel | `07` |

## Avanzadas

| VI | What it does | Command |
|---|---|---|
| `Servo.vi` | Moves a servo to an angle from 0 to 180 degrees | `08` |
| `Neopixel_All.vi` | Sets one color on the whole NeoPixel strip | `03` |
| `Neopixel_Indv.vi` | Sets a color on a single pixel of the strip | `04` |
| `Neopixel_Pin.vi` | Chooses which pin the strip is connected to | `0A` |
| `LCD.vi` | Writes text on a 16x2 I2C LCD | `09` |
| `ID.vi` | Asks for the board identity and its channel counts | `EF` |
| `Gen_start.vi` | Starts or changes the function generator wave (ESP32 Wrover only) | `D0` |
| `Gen_stop.vi` | Stops the generator and leaves the DAC at 0 | `D1` |
| `Gen_status.vi` | Reads the generator state | `D2` |

## Interno

Support VIs used by the others. Students should not modify them, but they are useful to send any command that has no VI.

| VI | What it does |
|---|---|
| `CMD2.vi` | Sends a command and reads the 2-byte response |
| `CMDLinea.vi` | Sends a command and reads the response up to the newline |
| `Shell_exec.vi` | Runs a Windows program from LabVIEW (for example, to open the TLG Firmware Installer) |

## What has no VI

WiFi, FTP and SD (commands `C1` to `C6`, ONLINE firmware only) have no VI. They are handled from the TLG Firmware Installer, the TLG CLI or the MiLOVIP blocks. If you need them in LabVIEW, use `CMD2.vi` or `CMDLinea.vi` with the bytes in [Communication](./LabVIEW-ESP32-Communication#frame-examples).

## Which internal VI to use for your own command

| The response is... | Use |
|---|---|
| `AA`, `XX`, `A0` or `A1` (2 bytes) | `CMD2.vi` |
| A number or text ending in a newline (analog, identity, state) | `CMDLinea.vi` |

With the wrong VI the response is cut short or the VI waits until the timeout.

## Conventions

- Channels start at 0.
- An `XX` response means channel out of range or function not available on the board.
- Always end the program with the **Stop** button, not the abort button, so `Close.vi` releases the port.
