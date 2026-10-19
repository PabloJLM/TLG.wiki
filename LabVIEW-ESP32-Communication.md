# LabVIEW and board communication

[Español](./Comunicación-LabVIEW-ESP32)

LabVIEW talks to the board through **serial VISA** at **115200 baud, 8 data bits, no parity, 1 stop bit**. Each command is a sequence of bytes; the board answers with 2 bytes in most cases.

## Overview

```
LabVIEW (VISA)   --  command (1 byte + parameters)  -->   board
LabVIEW (VISA)   <--  response                       --   board
```

Every VI does the same: **Flush, Write, Read**.

## Responses

| Response | Meaning |
|---|---|
| `AA` | Write succeeded |
| `A0` or `A1` | Digital read (low or high level) |
| `XX` | Error: channel out of range, or the board does not have that function |
| Text ending in a newline | Analog read, identity and ONLINE status (read up to the `\n`) |

## Channels

LabVIEW sends the **channel number**, not the pin. The firmware maps the channel to the pin according to the board. The tables are in [Compatible hardware](./Compatible_hardware) and in `firmware\PINOUT.md`.

## Commands

Bytes are shown in hexadecimal.

| Command | Function | Bytes sent | Response |
|---|---|---|---|
| `01` | Digital output (DO) | `01 channel value` | `AA` or `XX` |
| `02` | Digital input (DI) | `02 channel 00` | `A0`, `A1` or `XX` |
| `03` | NeoPixel, all | `03 R G B` | `AA` |
| `04` | NeoPixel, one | `04 index R G B` | `AA` or `XX` |
| `05` | Analog input (AI) | `05 channel` | Text `0` to `4095` and newline |
| `06` | Analog output (DAC) | `06 channel value` | `AA` or `XX` (value 0 to 255) |
| `07` | PWM | `07 channel duty` | `AA` or `XX` (duty 0 to 255, 1 kHz) |
| `08` | Servo | `08 channel angle` | `AA` or `XX` (angle 0 to 180) |
| `09` | I2C LCD | `09 address column row length text...` | `AA` |
| `0A` | Choose the NeoPixel strip pin | `0A option` | `AA` or `XX` |
| `EF` | Identity | `EF` | Text line |
| `F0` | Ping | `F0` | `AA` |

### Analog input

The response is a number as text followed by a newline (for example `2048`). Special values:

- `-1`: reading not available right now (ADC2 pins with WiFi connected).
- `-2`: invalid channel.

All boards return the 0 to 4095 range; on boards with a 10-bit ADC the firmware scales the value.

### I2C LCD

`09 address column row length text`. The display is 16x2: column goes up to 15, row up to 1 and the text up to 16 characters (larger values are clamped). The I2C address is usually 0x27 or 0x3F.

### NeoPixel

- `03` sets the same color on all pixels of the strip (up to 16).
- `04` changes only the pixel given by the index.
- `0A` chooses which pin the strip is connected to: option 0 is the board default pin and the following ones are the alternative pins of the NeoPixel table.

### Identity

`EF` returns a line with this format:

```
LV,variant,version,mac,board,nDI,nDO,nAI,nAO,nPWM,nSERVO,nNEO
```

The `mac` field only has a value in the ONLINE variants; in the others it is `-`. The final numbers are the channel counts of each type. This lets a VI adapt to the connected board.

## ONLINE variant commands

They exist only in the ONLINE firmwares (ESP32 and Nano ESP32). Credentials are stored in the board flash memory.

| Command | Function | Bytes sent | Response |
|---|---|---|---|
| `C1` | Save WiFi | `C1 ssidLength passLength SSID password` | `AA` or `XX` |
| `C2` | Connect to WiFi (non-blocking) | `C2` | `AA` or `XX` |
| `C3` | Status | `C3` | `wifi,ip,rssi,ftp,sdMB` and newline |
| `C4` | Disconnect | `C4` | `AA` |
| `C5` | Save FTP user and password | `C5 userLength passLength user password` | `AA` or `XX` |
| `C6` | Turn FTP on or off | `C6 on` | `AA` or `XX` |

WiFi status: 0 off, 1 connecting, 2 connected, 3 failed. FTP status: 0 off, 1 active, 2 SD error. After `C2`, poll `C3` until WiFi reports 2. The radio starts off, so ADC2 works until it is connected.

The FTP server exposes the SD card; the client is the computer (Windows Explorer, FileZilla, etc.).

## Building a command in LabVIEW

1. Build a byte array (U8) with the command and its parameters.
2. Convert it to a string and send it with **VISA Write**.
3. Read the response with **VISA Read**: 2 bytes for normal commands, or up to the newline (termination character 10, 256 bytes, 1000 ms timeout) for analog, identity and status.

The internal VIs `Interno\CMD2.vi` (reads 2 bytes) and `Interno\CMDLinea.vi` (reads up to the newline) already do this. If you type the bytes by hand in numeric controls, remember that `F0` in hexadecimal is a single value: do not split it into `F` and `0`.

The VISA codes `0x3FFF0005` and `0x3FFF0006` are warnings, not errors: they mean the read ended at the termination character or at the maximum count.
