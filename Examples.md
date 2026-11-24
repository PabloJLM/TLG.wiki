# Examples

[Español](./Ejemplos)

The examples are in the project `Ejemplos` folder, split into `Basicos` and `Avanzados`. All of them share the same panel layout: VISA resource, controls, indicators and Stop button.

## Before running an example

1. Flash the firmware to the board ([Hardware Configuration](./Hardware_Configuration)).
2. In the **VISA resource** control choose the port of your board.
3. Choose the **channel**. The examples use channel numbers, not pins: the same example works on any board, and only the pin each channel maps to changes (see [Compatible hardware](./Compatible_hardware)).
4. Close the VI with its **Stop** button, not the abort button, so the port is released.

## Basic examples

Folder `Ejemplos\Basicos`.

| File | Goal |
|---|---|
| `Digital_Write_Ex.vi` | Turn a digital output on and off (for example, an LED) |
| `Digital_Read_Ex.vi` | Read the state of a digital input (for example, a button) |
| `Digital_Input_Output_Ex.vi` | Read a digital input and mirror it on a digital output |
| `Analog_Read_Ex.vi` | Read an analog input (for example, a potentiometer) and show the 0 to 4095 value |
| `Analog_Write_Ex.vi` | Write a value from 0 to 255 to the analog output (boards with DAC only) |
| `Analog_Input_Output_Ex.vi` | Read an analog input and reproduce it on the analog output |
| `PWM_Write_Ex.vi` | Control the duty cycle of a PWM output (for example, LED brightness) |

## Advanced examples

Folder `Ejemplos\Avanzados`.

| File | Goal |
|---|---|
| `Servo_Control_Ex.vi` | Move a servo to an angle from 0 to 180 degrees |
| `Neopixel_Control_Ex.vi` | Control a NeoPixel strip with a color selector |
| `LCD_I2C_Ex.vi` | Write text on a 16x2 I2C LCD display |
| `Analog_to_PWM_Ex.vi` | Turn an analog reading into a PWM signal |
| `Analog_Logger_Ex.vi` | Record an analog signal over time |
| `Function_Generator_Ex.vi` | Generate a signal (sine, square, etc.) on a board output |
| `Accelerometer_3D_Ex.vi` | Read a three-axis analog accelerometer and show the orientation in 3D (in preparation, not in the package yet) |
| `Board_Info_Ex.vi` | Query the board identity and its channel counts |

Some advanced examples are still in preparation; their content and titles may change.

## Notes

- **Analog output (DAC):** only the classic ESP32 and the Nucleo F303K8 have one. On the other boards it answers `XX`.
- **Servo and NeoPixel:** check in [Compatible hardware](./Compatible_hardware) which pin the channel maps to on your board and how to power the servo or the strip (external supply with common ground).
- **LCD:** the I2C address is usually 0x27 or 0x3F.

## Writing your own examples

If you need to send a command that has no VI, use `Interno\CMD2.vi` (2-byte response) or `Interno\CMDLinea.vi` (response up to the newline) with the protocol bytes ([Communication](./LabVIEW-ESP32-Communication)).

## Examples without LabVIEW

[CamiLab](./CamiLab_English) ships 21 example instruments built with blocks, which run on the simulator and on the board. They mirror the LabVIEW examples (digital and analog I/O, PWM, servo, NeoPixel, LCD, function generator, board information) and add graphs: 2-channel oscilloscope, XY curves.

See also: [Available Functions](./Available_Functions) and [FAQ](./FAQ_English)
