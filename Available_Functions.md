# Available Functions

This section shows the basic and advanced functions available in the LV_ESP32 Framework, oriented towards learning virtual instrumentation with LabVIEW and ESP32 boards.

---

## Basic Functions

### Open ESP
**Description**: Opens and configures the serial connection with the ESP32 board.

**Input Parameters**:
- COM Port (String)
- Baud rate (default: 115200)

**Output**:
- Connection reference (VISA Resource)
- Error status

**Usage**: This function must be called at the beginning of any application to establish communication with the ESP32.

**Instruction code**: N/A (LabVIEW function)

---

### Close ESP
**Description**: Safely closes the serial connection with the ESP32 board.

**Input Parameters**:
- Connection reference (VISA Resource)

**Output**:
- Error status

**Usage**: Should be called at the end of the application to properly release resources.

**Instruction code**: N/A (LabVIEW function)

---

### Digital Write
**Description**: Writes a logic state (HIGH/LOW) to a specific digital pin.

**Input Parameters**:
- Connection reference (VISA Resource)
- Pin number (U8)
- State to write (Boolean: TRUE = HIGH, FALSE = LOW)

**Output**:
- Error status

**Usage**: Control of LEDs, relays, or any digital output.

**Instruction code**: `0x01`

**Protocol**:
- Byte 0: `0x01`
- Byte 1: pin number
- Byte 2: value (0 = LOW, 1 = HIGH)
- Response: `'A'` (confirmation)

---

### Digital Read
**Description**: Reads the logic state (HIGH/LOW) of a specific digital pin.

**Input Parameters**:
- Connection reference (VISA Resource)
- Pin number (U8)

**Output**:
- Pin state (Boolean: TRUE = HIGH, FALSE = LOW)
- Error status

**Usage**: Ideal for reading buttons, switches, or digital signals.

**Instruction code**: `0x02`

**Protocol**:
- Byte 0: `0x02`
- Byte 1: pin number
- Byte 2: dummy byte (ignored)
- Response: `'0'` (LOW) or `'1'` (HIGH)

---

### Analog Read
**Description**: Reads the analog value from an ADC pin (0-4095, 12-bit resolution).

**Input Parameters**:
- Connection reference (VISA Resource)
- ADC pin number (U8)

**Output**:
- Read value (U16: 0-4095)
- Error status

**Usage**: Reading analog sensors, potentiometers, voltages.

**Instruction code**: `0x05`

**Protocol**:
- Byte 0: `0x05`
- Byte 1: pin number
- Response: 2 bytes (MSB first, LSB second)

---

### Analog Write (DAC)
**Description**: Generates an analog signal on the ESP32 DAC pins (pins 25 or 26).

**Input Parameters**:
- Connection reference (VISA Resource)
- Pin number (U8: only 25 or 26)
- Value to write (U8: 0-255)

**Output**:
- Error status

**Usage**: Generation of reference voltages or simple analog signals.

**Instruction code**: `0x06`

**Protocol**:
- Byte 0: `0x06`
- Byte 1: pin number (25 or 26)
- Byte 2: value (0-255)
- Response: `'A'` (success) or `'X'` (invalid pin)

---

### PWM Write
**Description**: Generates a hardware PWM signal (LEDC) with configurable duty cycle.

**Input Parameters**:
- Connection reference (VISA Resource)
- Pin number (U8)
- Duty cycle (U8: 0-255, where 255 = 100%)

**Output**:
- Error status

**Usage**: DC motor speed control, LED brightness.

**Instruction code**: `0x07`

**Protocol**:
- Byte 0: `0x07`
- Byte 1: pin number
- Byte 2: duty cycle (0-255)
- Response: `'A'`

**Technical note**: Uses LEDC with 1000 Hz frequency and 8-bit resolution on channel 0.

---

## Advanced Functions

### Servo
**Description**: Controls the angular position of a servomotor (0-210 degrees).

**Input Parameters**:
- Connection reference (VISA Resource)
- Control pin (U8)
- Angle (U8: 0-210)

**Output**:
- Error status (implicit, no serial response)

**Usage**: Robotics, positioning mechanisms, automation.

**Instruction code**: `0x08`

**Protocol**:
- Byte 0: `0x08`
- Byte 1: pin number
- Byte 2: angle (0-210 degrees)
- Response: none

**Technical note**: The servo is configured with a pulse range of 500-2400 µs to allow an extended range of 0-210 degrees. The angle is automatically limited to a maximum of 210 degrees.

---

### LCD I2C
**Description**: Controls an I2C LCD display (typically 16x2).

**Input Parameters**:
- Connection reference (VISA Resource)
- I2C address (U8, typically 0x27 or 0x3F)
- Starting column (U8: 0-15)
- Starting row (U8: 0-1)
- Text to display (String)

**Output**:
- Error status

**Usage**: Real-time data visualization, user interfaces.

**Instruction code**: `0x09`

**Protocol**:
- Byte 0: `0x09`
- Byte 1: I2C address
- Byte 2: column (0-15)
- Byte 3: row (0-1)
- Following bytes: text terminated with `\n`
- Response: `'A'`

**Technical note**: The LCD is initialized and the backlight is turned on automatically. Column and row values are automatically limited to safe ranges.

---

### NP Control (NeoPixel Array)
**Description**: Controls all LEDs in a NeoPixel array simultaneously with the same color.

**Input Parameters**:
- Connection reference (VISA Resource)
- RGB color (Cluster: R, G, B - each U8)

**Output**:
- Error status

**Usage**: Ambient lighting, visual indicators, color effects.

**Instruction code**: `0x03`

**Protocol**:
- Byte 0: `0x03`
- Byte 1: Red value (0-255)
- Byte 2: Green value (0-255)
- Byte 3: Blue value (0-255)
- Response: `'A'`

**Technical note**: The NeoPixel pin is predefined as pin 25 and the number of LEDs is 3 (configurable in firmware).

---

### NPI Control (NeoPixel Individual)
**Description**: Controls an individual LED within a NeoPixel array.

**Input Parameters**:
- Connection reference (VISA Resource)
- LED index (U8: 0-2)
- RGB color (Cluster: R, G, B - each U8)

**Output**:
- Error status

**Usage**: LED animations, sequential indicators, custom patterns.

**Instruction code**: `0x04`

**Protocol**:
- Byte 0: `0x04`
- Byte 1: LED index (0-2)
- Byte 2: Red value (0-255)
- Byte 3: Green value (0-255)
- Byte 4: Blue value (0-255)
- Response: `'A'` (success) or `'X'` (index out of range)

**Technical note**: The index is validated against the total number of NeoPixels (3). If the index is invalid, it returns an error.

---

### Ping (Keep-Alive)
**Description**: Verifies that the connection with the ESP32 is active.

**Input Parameters**:
- Connection reference (VISA Resource)

**Output**:
- Connection status (Boolean)
- Error status

**Usage**: Connection monitoring, communication diagnostics.

**Instruction code**: `0xF0`

**Protocol**:
- Byte 0: `0xF0`
- Response: `'A'`

---

## LabVIEW Functions (Software Only)

The following functions are implemented entirely in LabVIEW and do not require specific firmware instructions:

### Accelerometer
**Description**: Reads the three axes (X, Y, Z) of an ADXL335 analog accelerometer using multiple Analog Read calls.

**Implementation**: Performs three sequential analog readings and processes the data.

---

### Function Generator
**Description**: Generates waveforms (sine, square, triangular, sawtooth) using DAC with calculations in LabVIEW.

**Implementation**: LabVIEW calculates wave points and sends them sequentially via DAC Write.

---

### Report Gen
**Description**: Generates a TDMS file with data acquired during the session.

**Implementation**: Native LabVIEW function for TDMS file handling.

---

### Report View
**Description**: Reads and displays data from an existing TDMS file.

**Implementation**: Native LabVIEW function for reading TDMS files.

---

## Instruction Code Summary

| Code | Function | Additional bytes |
|------|----------|------------------|
| `0x01` | Digital Write | pin, value |
| `0x02` | Digital Read | pin, dummy |
| `0x03` | NeoPixel All | R, G, B |
| `0x04` | NeoPixel Individual | index, R, G, B |
| `0x05` | Analog Read | pin |
| `0x06` | DAC Write | pin, value |
| `0x07` | PWM Write | pin, duty |
| `0x08` | Servo Control | pin, angle |
| `0x09` | LCD I2C Write | address, col, row, text |
| `0xF0` | Ping | none |

---

## Important Notes

- All functions return an **Error status** that should be checked to detect problems.
- Basic functions are fundamental blocks implemented in the ESP32 firmware.
- Advanced functions combine multiple operations or are implemented in LabVIEW.
- The firmware uses **GRB** color format for NeoPixels (handled automatically by the Adafruit library).
- See the [Examples](./Examples) for practical implementations of each function.
