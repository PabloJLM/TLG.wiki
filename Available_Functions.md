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

---

### Close ESP
**Description**: Safely closes the serial connection with the ESP32 board.

**Input Parameters**:
- Connection reference (VISA Resource)

**Output**:
- Error status

**Usage**: Should be called at the end of the application to properly release resources.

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

---

### PWM Write
**Description**: Generates a hardware PWM signal (LEDC) with configurable duty cycle.

**Input Parameters**:
- Connection reference (VISA Resource)
- Pin number (U8)
- Duty cycle (U8: 0-255, where 255 = 100%)

**Output**:
- Error status

**Usage**: DC motor speed control, LED brightness, servomotor control.

---

## Advanced Functions

### Accelerometer
**Description**: Reads the three axes (X, Y, Z) of an ADXL335 analog accelerometer.

**Input Parameters**:
- Connection reference (VISA Resource)
- Pin X (U8)
- Pin Y (U8)
- Pin Z (U8)

**Output**:
- Value X (I16)
- Value Y (I16)
- Value Z (I16)
- Error status

**Usage**: Orientation detection, tilt sensing, motion detection.

---

### Function Generator
**Description**: Generates waveforms (sine, square, triangular, sawtooth) using DAC.

**Input Parameters**:
- Connection reference (VISA Resource)
- DAC pin (U8: 25 or 26)
- Wave type (Enum)
- Frequency (Double)
- Amplitude (Double)

**Output**:
- Error status

**Usage**: Test signal generation, oscillators, basic audio synthesis.

---

### LCD I2C
**Description**: Controls an I2C LCD display (16x2 or 20x4).

**Input Parameters**:
- Connection reference (VISA Resource)
- I2C address (U8, typically 0x27 or 0x3F)
- Starting column (U8)
- Starting row (U8)
- Text to display (String)

**Output**:
- Error status

**Usage**: Real-time data visualization, user interfaces.

---

### NP Control (NeoPixel Array)
**Description**: Controls all LEDs in a NeoPixel array simultaneously.

**Input Parameters**:
- Connection reference (VISA Resource)
- Data pin (U8)
- Number of LEDs (U8)
- RGB color (Cluster: R, G, B - each U8)

**Output**:
- Error status

**Usage**: Ambient lighting, visual indicators, color effects.

---

### NPI Control (NeoPixel Individual)
**Description**: Controls an individual LED within a NeoPixel array.

**Input Parameters**:
- Connection reference (VISA Resource)
- Data pin (U8)
- LED index (U8)
- RGB color (Cluster: R, G, B - each U8)

**Output**:
- Error status

**Usage**: LED animations, sequential indicators, custom patterns.

---

### Report Gen
**Description**: Generates a TDMS file with data acquired during the session.

**Input Parameters**:
- File path (String)
- Data to save (Array of Double)
- Channel names (Array of String)
- Additional properties (Cluster)

**Output**:
- Error status

**Usage**: Experimental data logging, post-analysis.

---

### Report View
**Description**: Reads and displays data from an existing TDMS file.

**Input Parameters**:
- File path (String)
- Channel to read (String)

**Output**:
- Read data (Array of Double)
- Channel properties (Cluster)
- Error status

**Usage**: Historical data analysis, experiment comparison.

---

### Servo
**Description**: Controls the angular position of a servomotor (0-180 degrees).

**Input Parameters**:
- Connection reference (VISA Resource)
- Control pin (U8)
- Angle (U8: 0-180)

**Output**:
- Error status

**Usage**: Robotics, positioning mechanisms, automation.

---

## Important Notes

- All functions return an **Error status** that should be checked to detect problems.
- Basic functions are fundamental blocks; advanced functions combine multiple operations.
- See the [Examples](./Examples) for practical implementations of each function.
