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
| `0x01` | Digital write | `pin`, `val (0/1)` | `'A'` (ok) |
| `0x02` | Digital read | `pin`, dummy | `'0'` or `'1'` |
| `0x03` | Set RGB color on all NeoPixels | `R`, `G`, `B` | `'A'` |
| `0x04` | Set RGB color on a specific NeoPixel | `index`, `R`, `G`, `B` | `'A'` or `'X'` |
| `0x05` | Analog read (ADC) | `pin` | 2 bytes (`MSB`, `LSB`) |
| `0x06` | Analog write DAC (pins 25 or 26) | `pin`, `val (0–255)` | `'A'` or `'X'` |
| `0x07` | Hardware PWM (LEDC) | `pin`, `duty (0–255)` | `'A'` |
| `0xF0` | Ping / keep-alive | — | `'A'` |
| `0xF1` | WiFi connection status | — | `'A'` if connected, `'X'` otherwise |
| `0xF2` | Cancel MQTT subscription | — | — |

---

## Communication Example

**LabVIEW sends (set pin 2 HIGH):**  
0x01 0x02 0x01
**ESP32 responds:**
'A'

---

## Notes

- The protocol is **extensible**: new instructions can be added as needed.  
- Commands `A<ip> <topic> <msg>` and `B<ip> <topic>` allow publishing/subscribing via MQTT, but are experimental.  
- Always use a **timeout in LabVIEW** to prevent blocking if no response is received.  
