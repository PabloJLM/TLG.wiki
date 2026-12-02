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
| `05` | Analog input (AI) | `05 channel` | Text `0` to `4095` (`0` to `1023` on Uno and Nano) and newline |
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

The value is the ADC counts at their native resolution, unscaled: 0 to 4095 on ESP32, Nano ESP32 and Nucleo (12 bit) and 0 to 1023 on Uno and Nano (10 bit).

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

**Known limitation of the ONLINE version (firmware 3.0.0).** If `C4` is sent while WiFi has never been connected, the board first sends a system error line (`... ESP_ERR_WIFI_NOT_INIT`) and then the `AA`. A client that reads only 2 bytes gets `[ ` and loses sync. Send `C4` only when `C3` reports WiFi connecting or connected (state 1 or 2), or flush the buffer after sending it.

## DAC function generator commands

They make the board generate the wave by itself, so the frequency no longer depends on the serial speed. They work on the ESP32 Wrover. Other boards answer `XX`. The firmware updates the DAC at 20,000 samples per second (`LV_GEN_FS`) and requires at least 10 samples per period, so the maximum frequency is 2 kHz. These values come from the implementation and are not yet measured on hardware, command `D2` reports the real ones.

| Command | Function | Bytes sent | Response |
|---|---|---|---|
| `D0` | Start or change the wave | `D0 channel shape f3 f2 f1 f0 amp off duty` | `AA` or `XX` (use `CMD2.vi`) |
| `D1` | Stop, the DAC goes to 0 | `D1 channel` | `AA` or `XX` (use `CMD2.vi`) |
| `D2` | Status | `D2 channel` | Line `active,shape,mHz,fs,mHzMax` (use `CMDLinea.vi`) |

- `shape` is 0 sine, 1 triangle, 2 square and 3 sawtooth.
- `f3 f2 f1 f0` is the frequency in millihertz as a 32-bit integer, most significant byte first. For example, 1 Hz is 1000, that is `00 00 03 E8`.
- `amp` is the peak-to-peak amplitude and `off` the center of the wave, both in DAC counts from 0 to 255 (voltage = counts × Vref / 255). If the wave goes outside 0 to 255 it saturates.
- `duty` goes from 1 to 99 and only applies to the square wave.
- `D0` while the wave is active changes the parameters without resetting the phase.
- `XX` means channel without DAC, invalid shape or frequency out of range (below 1 mHz or above the maximum reported by `D2`).
- In `D2`, `mHz` is the real frequency achieved (the phase step is an integer, so it can differ slightly from the requested one), `fs` the samples per second and `mHzMax` the maximum accepted frequency. With an invalid channel it answers `-2`.
- While the generator is active, do not write to that same channel with command `06`, or they fight over the DAC. Stop first with `D1`.

## Frame examples

All bytes in hexadecimal. `F0` is a single byte, do not split it into `F` and `0`. The answer `AA` is the bytes `41 41` and `XX` is `58 58`. The digital read answers `A1` or `A0` in ASCII, that is `41 31` or `41 30`. The last column tells which internal VI to use to send it.

| What it does | Sent | Answer | Internal VI |
|---|---|---|---|
| Digital write, channel 0 high | `01 00 01` | `AA` | `CMD2` |
| Digital read, channel 2 | `02 02 00` | `A1` or `A0` | `CMD2` |
| NeoPixel, whole strip red | `03 FF 00 00` | `AA` | `CMD2` |
| NeoPixel, pixel 5 green | `04 05 00 FF 00` | `AA` | `CMD2` |
| Analog read, channel 0 | `05 00` | `2048` and newline | `CMDLinea` |
| Analog write (DAC), channel 0 half scale | `06 00 80` | `AA` | `CMD2` |
| PWM, channel 0 at 50 % | `07 00 80` | `AA` | `CMD2` |
| Servo, channel 0 at 90 degrees | `08 00 5A` | `AA` | `CMD2` |
| LCD at 0x27, column 0, row 1, text `Hola` | `09 27 00 01 04 48 6F 6C 61` | `AA` | `CMD2` |
| NeoPixel, switch to pin option 1 | `0A 01` | `AA` | `CMD2` |
| Identity | `EF` | `LV,...` line | `CMDLinea` |
| Ping | `F0` | `AA` | `CMD2` |
| Generator, sine, channel 0, 1 Hz, amp 200, off 128, duty 50 | `D0 00 00 00 00 03 E8 C8 80 32` | `AA` | `CMD2` |
| Generator, stop channel 0 | `D1 00` | `AA` | `CMD2` |
| Generator, status channel 0 | `D2 00` | status line | `CMDLinea` |
| WiFi, save SSID `lab` and password `12345678` | `C1 03 08 6C 61 62 31 32 33 34 35 36 37 38` | `AA` | `CMD2` |
| WiFi and FTP, status | `C3` | status line | `CMDLinea` |

On the LCD, `27` is the I2C address as is and `04` is the text length. On the generator, 1 Hz is 1000 mHz, that is `00 00 03 E8`. On `C1`, `03` and `08` are the lengths of the SSID and the password, followed by both full texts in ASCII.

The **TLG CLI** program (`scripts\Tester.bat`) builds these frames and shows the answer in hexadecimal, which helps to check a command before building the VI.

## Building a command in LabVIEW

1. Build a byte array (U8) with the command and its parameters.
2. Convert it to a string and send it with **VISA Write**.
3. Read the response with **VISA Read**: 2 bytes for normal commands, or up to the newline (termination character 10, 256 bytes, 1000 ms timeout) for analog, identity and status.

The internal VIs `Interno\CMD2.vi` (reads 2 bytes) and `Interno\CMDLinea.vi` (reads up to the newline) already do this. If you type the bytes by hand in numeric controls, remember that `F0` in hexadecimal is a single value: do not split it into `F` and `0`.

The VISA codes `0x3FFF0005` and `0x3FFF0006` are warnings, not errors: they mean the read ended at the termination character or at the maximum count.
