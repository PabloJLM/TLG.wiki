# LabVIEW ↔ ESP32 Communication (Serial USB Protocol)

The ESP32 communicates with LabVIEW via **USB (Serial)** using a **command-based protocol**.  
Each instruction sent from LabVIEW corresponds to an operation on the ESP32, and the response indicates the result.  

---

## Connection Parameters

| Parameter        | Value       |
|------------------|-------------|
| Baud rate        | **115200**  |
| Data bits        | 8           |
| Parity           | None        |
| Stop bits        | 1           |
| Flow control     | None        |

---

## Protocol Format

- The **first byte** received defines the instruction.  
- Depending on the instruction, additional bytes (parameters) may follow.  
- For some functions, the ESP32 responds with:  
  - **'A'** → successful operation  
  - **'X'** → error  
  - A value or sequence of bytes (e.g., ADC reading).  

---

## Supported Instructions

| Code (hex) | Description | Parameters sent | ESP32 Response |
|------------|-------------|-----------------|----------------|
| `0x01` | Digital write | `pin`, `val (0/1)` | `'A'` |
| `0x02` | Digital read | `pin`, `dummy` | `'0'` or `'1'` |
| `0x03` | Set RGB color on all NeoPixels | `R`, `G`, `B` | `'A'` |
| `0x04` | Set RGB color on a specific NeoPixel | `index`, `R`, `G`, `B` | `'A'` or `'X'` |
| `0x05` | Analog read (ADC) | `pin` | 2 bytes (`MSB`, `LSB`) |
| `0x06` | Analog write DAC (pins 25 or 26) | `pin`, `val (0–255)` | `'A'` or `'X'` |
| `0x07` | Hardware PWM (LEDC) | `pin`, `duty (0–255)` | `'A'` |
| `0x08` | Servo control (0-210 degrees) | `pin`, `angle (0–210)` | none |
| `0x09` | LCD I2C write | `address`, `col`, `row`, `text\n` | `'A'` |
| `0xF0` | Ping / keep-alive | — | `'A'` |

---

## Instruction Details

### 0x01 - Digital Write
Configures a pin as output and sets its state.

**Bytes sent**:
1. `0x01` (instruction)
2. Pin number (0-39)
3. Value: `0` = LOW, `1` = HIGH

**Response**: `'A'`

---

### 0x02 - Digital Read
Configures a pin as input and reads its state.

**Bytes sent**:
1. `0x02` (instruction)
2. Pin number (0-39)
3. Dummy byte (ignored)

**Response**: `'0'` (LOW) or `'1'` (HIGH)

---

### 0x03 - NeoPixel All
Sets the same RGB color for all NeoPixel LEDs.

**Bytes sent**:
1. `0x03` (instruction)
2. Red (0-255)
3. Green (0-255)
4. Blue (0-255)

**Response**: `'A'`

**Note**: Pin and number of LEDs are predefined in firmware (pin 25, 3 LEDs).

---

### 0x04 - NeoPixel Individual
Sets the RGB color of a specific LED in the array.

**Bytes sent**:
1. `0x04` (instruction)
2. LED index (0-2)
3. Red (0-255)
4. Green (0-255)
5. Blue (0-255)

**Response**: 
- `'A'` if index is valid (0-2)
- `'X'` if index is out of range

---

### 0x05 - Analog Read
Reads an analog value from the ADC (12 bits).

**Bytes sent**:
1. `0x05` (instruction)
2. ADC pin number

**Response**: 2 bytes
- Byte 1: MSB (bits 11-8)
- Byte 2: LSB (bits 7-0)
- Combined value: 0-4095

---

### 0x06 - DAC Write
Writes an analog value to DAC pins (pins 25 or 26 only).

**Bytes sent**:
1. `0x06` (instruction)
2. Pin number (25 or 26)
3. Value (0-255)

**Response**: 
- `'A'` if pin is 25 or 26
- `'X'` if pin is invalid

---

### 0x07 - PWM Write
Generates a PWM signal with specified duty cycle.

**Bytes sent**:
1. `0x07` (instruction)
2. Pin number
3. Duty cycle (0-255)

**Response**: `'A'`

**Configuration**: 1000 Hz frequency, 8-bit resolution, LEDC channel 0.

---

### 0x08 - Servo Control
Controls the position of a servomotor.

**Bytes sent**:
1. `0x08` (instruction)
2. Pin number
3. Angle (0-210 degrees)

**Response**: none

**Note**: Angle is automatically limited to 210° maximum. Pulse range: 500-2400 µs.

---

### 0x09 - LCD I2C Write
Writes text to an I2C LCD display.

**Bytes sent**:
1. `0x09` (instruction)
2. I2C address (typically 0x27 or 0x3F)
3. Starting column (0-15)
4. Starting row (0-1)
5. Text (terminated with `\n`)

**Response**: `'A'`

**Note**: LCD is automatically initialized as 16x2. Column and row values are limited to safe ranges.

---

### 0xF0 - Ping
Verifies that the connection is active.

**Bytes sent**:
1. `0xF0` (instruction)

**Response**: `'A'`

---

## Communication Examples

### Example 1: Write pin 2 HIGH
```
LabVIEW sends:  0x01 0x02 0x01
ESP32 responds: 'A'
```

### Example 2: Read pin 4
```
LabVIEW sends:  0x02 0x04 0x00
ESP32 responds: '0' or '1'
```

### Example 3: Read ADC from pin 34
```
LabVIEW sends:  0x05 0x22 (34 in decimal)
ESP32 responds: 0x0F 0xA0 (example: 4000 in decimal)
```

### Example 4: Control servo on pin 18 to 90 degrees
```
LabVIEW sends:  0x08 0x12 0x5A (18, 90 in decimal)
ESP32 responds: (no response)
```

### Example 5: Turn all NeoPixels red
```
LabVIEW sends:  0x03 0xFF 0x00 0x00
ESP32 responds: 'A'
```

---

## Important Notes

- The protocol is **extensible**: new instructions can be added as needed.  
- Always use a **timeout in LabVIEW** to prevent blocking if no response is received.  
- Instructions that don't return a response (like servo) execute asynchronously.
- The ESP32 waits to receive all necessary bytes before executing the instruction.
- Out-of-range values are limited or generate errors depending on the function.

---

## Communication Flow Diagram

```
[LabVIEW] --> [Byte 0: Instruction] --> [ESP32]
          --> [Byte 1-N: Parameters] --> [ESP32]
          
[ESP32] --> [Process instruction]
        --> [Execute action]
        --> [Send response (if applicable)] --> [LabVIEW]
```

---

## Error Handling

- **No response**: Check serial connection, adequate timeout (recommended: 1000 ms).
- **Response 'X'**: Parameter out of range (e.g., invalid DAC pin, invalid NeoPixel index).
- **Incorrect values**: Verify the order and number of bytes sent.
