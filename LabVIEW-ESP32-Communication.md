# LabVIEW ↔ Board Communication (serial protocol)

[Español](./Comunicación-LabVIEW-ESP32)

LabVIEW talks to the board over **USB as a serial port (VISA)**, using a very simple binary protocol: one command byte, its parameters, and a short reply. It is **the same protocol for every board** (ESP32, Arduino UNO/Nano/MEGA…): the firmware hides the hardware differences.

It is open and minimal, so any language that can open a serial port can speak it. The project's tests (`tools/lv_probe.py`) are written in Python.

---

## Connection parameters

| Parameter | Value |
|---|---|
| Speed | **115200** baud |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |

---

## General rules

- The **first byte** is the command. Its parameters follow, in the fixed number given by the table.
- The reply is **exactly 2 bytes**, except in three cases listed below.
  - Writes: `'A'` `'A'` (ok) or `'X'` `'X'` (error).
  - Digital reads: `'A'` and then the value.
- **`XX` means error or "this board cannot do that"**: parameter out of range, unknown command, DAC on a board without DAC, or parameters that did not arrive in time.
- Parameters must arrive within **200 ms** of each other. Otherwise the firmware answers `XX` and discards the command.
- An unknown command answers `XX`.
- The package VIs always do the same sequence: **flush buffer → write N bytes → read 2 bytes**.

### The three replies that are not 2 bytes

| Command | Reply |
|---|---|
| `0x05` analog read | ASCII text, variable length, ending in a line break |
| `0xEF` identity | A line of text |
| `0xD2` ESP-NOW receive | A line of text |

---

## Command table

| Code | Function | Parameters | Reply |
|---|---|---|---|
| `0x01` | Digital write | `pin`, `value` (0/1) | `AA` |
| `0x02` | Digital read | `pin`, `dummy` | `A` + `'0'` or `'1'` |
| `0x03` | NeoPixel, all | `R`, `G`, `B` | `AA` |
| `0x04` | NeoPixel, one | `index`, `R`, `G`, `B` | `AA` or `XX` |
| `0x05` | Analog read (ADC) | `pin` | `"0".."4095"` + line break |
| `0x06` | DAC | `pin`, `value` (0–255) | `AA` or `XX` |
| `0x07` | PWM | `pin`, `duty` (0–255) | `AA` |
| `0x08` | Servo | `pin`, `angle` (0–210) | `AA` |
| `0x09` | I2C LCD | `address`, `col`, `row`, `length`, `text…` | `AA` |
| `0xEF` | Identity | none | `LV,<variant>,<version>,<mac>` |
| `0xF0` | Ping | none | `AA` |
| `0xD1` | ESP-NOW send | `mac`(6), `length`, `data…` | `AA` or `XX` |
| `0xD2` | ESP-NOW receive | none | `<mac>,<data>` or `-` |
| `0xD3` | ESP-NOW channel | `channel` (1–13) | `AA` or `XX` |

Commands `0xD1`, `0xD2` and `0xD3` only exist in the "+ ESP-NOW" firmware variants. On the others they answer `XX`.

---

## Each command in detail

### 0x01 · Digital write

Sets the pin as an output and assigns a level.

```
send:  01 [pin] [value]        value: 0 = LOW, anything else = HIGH
reply: 'A' 'A'
```

### 0x02 · Digital read

Sets the pin as an input and reads its level. The third byte (`dummy`) is ignored but **must be sent**: the command always carries two parameters.

```
send:  02 [pin] [dummy]
reply: 'A' '0'     (LOW)
       'A' '1'     (HIGH)
```

The characters are ASCII (`0x30` and `0x31`), not the numbers 0 and 1.

### 0x03 · NeoPixel, all

Same RGB color for every pixel (up to 16).

```
send:  03 [R] [G] [B]
reply: 'A' 'A'
```

### 0x04 · NeoPixel, one

Changes only the given pixel. The others keep their color.

```
send:  04 [index] [R] [G] [B]
reply: 'A' 'A'    if index < 16
       'X' 'X'    if the index is out of range
```

Color order is GRB (WS2812B); the firmware already converts, you send RGB. The data pin depends on the board (see [Compatible Hardware](./Compatible_hardware)).

### 0x05 · Analog read

Always returns a value from **0 to 4095**, whatever the board. On an Arduino UNO the ADC is 10-bit and the firmware scales the value.

```
send:  05 [pin]
reply: "2048" + line break          (ASCII text, variable length)
       "-1"   + line break          the pin cannot be read right now
```

It answers `-1` in the ESP-NOW variants when the pin belongs to ADC2 and the radio is on.

It is the only read whose reply has no fixed length. That is why the analog read VI reads up to the line break instead of counting 2 bytes.

### 0x06 · DAC

Real analog output. Only on the classic ESP32 (WROOM/WROVER) and only on **GPIO 26**.

```
send:  06 [pin] [value]
reply: 'A' 'A'    classic ESP32, pin 26
       'X' 'X'    any other pin, or a board without DAC
```

### 0x07 · PWM

8-bit PWM signal. On ESP32 it is hardware at 1000 Hz with one channel per pin; on AVR it uses `analogWrite` and the pin must be a `~` pin.

```
send:  07 [pin] [duty]          duty: 0 = off, 255 = 100 %
reply: 'A' 'A'
```

### 0x08 · Servo

Positions a servo with a 500–2400 µs pulse. The angle is capped at 210°.

```
send:  08 [pin] [angle]
reply: 'A' 'A'
```

The firmware remembers the servo pin: if you change pin, it releases the previous one and attaches to the new one.

### 0x09 · I2C LCD

Writes text to a 16×2 display. The text is **length-prefixed** (it does not end in a line break).

```
send:  09 [address] [col] [row] [length] [text…]
reply: 'A' 'A'
```

- `address`: the I2C address, usually `0x27` or `0x3F`.
- `col` is capped to 0–15, `row` to 0–1 and `length` to a maximum of 16 characters.
- The display initializes itself the first time an address is used and the backlight turns on.

### 0xEF · Identity

Asks the board which firmware it runs. It exists in every variant.

```
send:  EF
reply: "LV,ESP32,2.1.0,-"                        ESP32 board without radio
       "LV,AVR,2.1.0,-"                          Arduino UNO/Nano/MEGA
       "LV,ESP32-ESPNOW,2.1.0,AA:BB:CC:DD:EE:FF" ESP32 with ESP-NOW
```

Fields are: `LV`, variant, firmware version and MAC (or `-` if the variant has no radio). It lets LabVIEW or the interface know what it is talking to.

### 0xF0 · Ping

```
send:  F0
reply: 'A' 'A'
```

---

## ESP-NOW commands

Only in the "+ ESP-NOW" variants. Usage details are in [ESP-NOW](./ESP-NOW-English); here is the wire format.

### 0xD1 · Send

```
send:  D1 [mac0..mac5] [length] [data…]       length ≤ 200
reply: 'A' 'A'    message handed to the radio
       'X' 'X'    length > 200, incomplete parameters or the send failed
```

To send to **all** boards at once, use the broadcast MAC `FF:FF:FF:FF:FF:FF`. There is no separate broadcast command. The first time you send to a MAC, the firmware registers it by itself.

### 0xD2 · Receive

Does not block: it always answers immediately.

```
send:  D2
reply: "AA:BB:CC:DD:EE:FF,hello" + line break    a message was queued
       "-" + line break                           nothing waiting
```

The queue holds up to 6 messages. Line breaks inside the data are replaced by spaces so the message stays a single line.

### 0xD3 · Radio channel

```
send:  D3 [channel]               channel: 1 to 13
reply: 'A' 'A' or 'X' 'X'
```

Two boards only see each other if they are on the **same channel**.

---

## Examples on the wire

| You want to… | LabVIEW sends | The board replies |
|---|---|---|
| Pin 2 HIGH | `01 02 01` | `AA` |
| Read pin 4 | `02 04 00` | `A1` (if HIGH) |
| Read the ADC on pin 34 | `05 22` | `2048` + line break |
| Servo on pin 18 to 90° | `08 12 5A` | `AA` |
| PWM on pin 13 at 50 % | `07 0D 80` | `AA` |
| All NeoPixels red | `03 FF 00 00` | `AA` |
| Write "Hola" on the LCD (0x27), column 0, row 0 | `09 27 00 00 04 48 6F 6C 61` | `AA` |
| Ask identity | `EF` | `LV,ESP32,2.1.0,-` |
| Ping | `F0` | `AA` |
| Send "hi" over ESP-NOW to everyone | `D1 FF FF FF FF FF FF 02 68 69` | `AA` |

You can see the protocol in action with the **Protocol Debug.vi** example (see [Examples](./Examples)).

---

## Notes for writing your own VIs

- Always use a VISA **timeout** (1000 ms minimum) so you do not hang when there is no reply.
- The **VISA Read** must ask for exactly the bytes the board will send: **2** for almost every command. If you ask for more, the VI waits until the timeout expires. This is the most common reason a VI takes several seconds. See the [FAQ](./FAQ_English#a-vi-takes-several-seconds-to-respond).
- **Flush** the buffer before each write.
- The board processes **one command at a time**. Reads are sequential, not simultaneous.
- To add your own command, add a `case` to `firmware.ino` with a free code and a VI that calls it. The rest of the protocol is untouched.
