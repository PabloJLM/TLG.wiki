# Available Functions

[Español](./Funciones-Disponibles)

The package VIs show up in the LabVIEW palettes, grouped in three folders. All of them return an **error** that you should wire or check.

| Palette | VIs |
|---|---|
| `Funciones_Basicas` | `Open_ESP`, `Close_ESP`, `Digital_Write`, `Digital_Read`, `analog_read`, `DAC`, `PWM_Write` |
| `Funciones_Especiales` | `Servo`, `LCD_I2C`, `NP_Control`, `NPI_Control`, `Acelerometro`, `Generador de funciones`, `report_gen`, `report_view` |
| `Funciones_AUX` | `3D_box`, `Signal_Gen` (support for the examples) |

Functions that talk to the board send a [protocol](./LabVIEW-ESP32-Communication) command. The rest are computed in LabVIEW only.

All VIs work the same on any board in the [catalog](./Compatible_hardware). When a board cannot do something (for example the DAC on a UNO), the command answers an error and the VI reports it on its error output.

---

## Basic functions

### Open_ESP

Opens the serial (VISA) connection to the board at 115200 baud. It must be called **at the start** of any application.

- **Input:** VISA resource (the board's port).
- **Output:** VISA session reference and error.
- **Command:** none (it is a LabVIEW function).

### Close_ESP

Closes the connection and frees the port. It must be called **at the end**: otherwise the port stays busy and you will not be able to upload firmware or open another VI.

- **Input:** VISA session reference.
- **Command:** none.

### Digital_Write

Sets a pin high or low. Use it for LEDs, relays or any digital output.

- **Input:** VISA session, pin, state (true = HIGH, false = LOW).
- **Command:** `0x01`. Reply `AA`.

### Digital_Read

Reads the level of a pin. Use it for buttons, switches or digital signals.

- **Input:** VISA session, pin.
- **Output:** state (true = HIGH).
- **Command:** `0x02`. Reply `A` + `'0'`/`'1'`.

### analog_read

Reads an analog pin. The value is **always 0 to 4095**, whatever the board.

- **Input:** VISA session, analog pin.
- **Output:** value read (0–4095). Returns `-1` if the pin cannot be read (ADC2 with the ESP-NOW radio on).
- **Command:** `0x05`. Reply: number as text.
- **Note:** the ESP32 ADC is not linear near 0 V and 3.3 V. For accurate measurements, calibrate with two known points.

### DAC

Real analog output (0–255, equal to 0–3.3 V). It only exists on **GPIO 26** of the classic ESP32 (WROOM/WROVER).

- **Input:** VISA session, pin, value (0–255).
- **Command:** `0x06`. Reply `AA`, or `XX` if the board has no DAC or the pin is not 26.

### PWM_Write

Generates an 8-bit PWM signal. Use it for LED brightness and motor speed.

- **Input:** VISA session, pin, duty (0–255; 255 = 100 %).
- **Command:** `0x07`. Reply `AA`.
- **Note:** on ESP32 it is hardware PWM at 1000 Hz. On Arduino AVR the pin must be a `~` pin.

---

## Special functions

### Servo

Positions a servo motor. The pulse goes from 500 to 2400 µs, and the angle is capped at 210°.

- **Input:** VISA session, pin, angle (0–210).
- **Command:** `0x08`. Reply `AA`.
- **Note:** power the servo from an external 5 V supply with a common GND, not from the board.

### LCD_I2C

Writes text on a 16×2 I2C LCD.

- **Input:** VISA session, I2C address (usually `0x27` or `0x3F`), column, row and text (16 characters maximum).
- **Command:** `0x09`. Reply `AA`.

### NP_Control

Sets the **same color** on every pixel of a NeoPixel strip (up to 16).

- **Input:** VISA session, RGB color.
- **Command:** `0x03`. Reply `AA`.
- **Note:** the data pin depends on the board (GPIO 25 on ESP32, pin 6 on UNO). See [Compatible Hardware](./Compatible_hardware).

### NPI_Control

Changes the color of **a single pixel**; the others are untouched.

- **Input:** VISA session, index (0–15), RGB color.
- **Command:** `0x04`. Reply `AA`, or `XX` if the index is 16 or higher.

### Acelerometro

Reads the three axes of an analog **ADXL335** accelerometer using three `analog_read` calls and processes the data. It is done entirely in LabVIEW.

### Generador de funciones (Function generator)

Generates waves (sine, square, triangle, sawtooth) by computing them in LabVIEW and sending them point by point to the **DAC**. That is why it needs a board with a DAC (classic ESP32) and its frequency is limited by USB speed, not by the board.

### report_gen and report_view

`report_gen` saves acquired data to a **TDMS** file; `report_view` reads and shows an existing TDMS. They are native LabVIEW functions and do not use the board.

---

## Commands without their own VI

The firmware has commands that do not have a VI in the package yet, but that can be used by sending the bytes directly (see [Communication](./LabVIEW-ESP32-Communication)):

| Command | Purpose |
|---|---|
| `0xF0` Ping | Check that the board responds |
| `0xEF` Identity | Find out which firmware and variant the board runs |
| `0xD1` / `0xD2` / `0xD3` | ESP-NOW: send, receive and set channel. See [ESP-NOW](./ESP-NOW-English) |

---

## Command summary

| Code | Function | VI |
|---|---|---|
| `0x01` | Digital write | `Digital_Write` |
| `0x02` | Digital read | `Digital_Read` |
| `0x03` | NeoPixel, all | `NP_Control` |
| `0x04` | NeoPixel, one | `NPI_Control` |
| `0x05` | Analog read | `analog_read` |
| `0x06` | DAC | `DAC` |
| `0x07` | PWM | `PWM_Write` |
| `0x08` | Servo | `Servo` |
| `0x09` | I2C LCD | `LCD_I2C` |
| `0xEF` | Identity | — |
| `0xF0` | Ping | — |
| `0xD1`–`0xD3` | ESP-NOW | — |

To see each function in a complete VI, check the [Examples](./Examples).
