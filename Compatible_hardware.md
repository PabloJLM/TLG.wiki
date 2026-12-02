# Compatible hardware

[Español](./Hardware_compatible)

TLG uses **channels**: LabVIEW sends the channel number and each board maps it to a fixed physical pin. A channel out of range answers with an error (`XX`; for analog, `-2`). The full reference is also in `firmware\PINOUT.md` in the project.

## Boards and firmwares

| Board | Firmware (file in `firmware\bin`) | Flashing |
|---|---|---|
| ESP32 Wrover (Welcome Kit) | `esp32_wrover.bin` | USB, esptool |
| ESP32 Wrover with WiFi/FTP/SD | `esp32_wrover_online.bin` | USB, esptool |
| Arduino Nano ESP32 | `nano_esp32.bin` | USB, dfu-util |
| Arduino Nano ESP32 with WiFi/FTP/SD | `nano_esp32_online.bin` | USB, dfu-util |
| Nucleo F303K8 | `nucleo_f303k8.bin` | copy to the NODE_F303K8 drive |
| Arduino Uno | `uno.hex` | USB, avrdude |
| Arduino Nano (ATmega328P) | `nano.hex` | USB, avrdude |

All firmwares compile. The ESP32 Wrover, Nano ESP32, Uno and Nano are verified on hardware in their base variant. The Nucleo F303K8 and the ONLINE variants (WiFi, FTP and SD) are still pending.

## Capabilities per board

| Board | DI | DO | AI | AO (DAC) | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| ESP32 Wrover | 10 | 3 | 6 | 1 | 2 | 2 | 2 |
| Nano ESP32 | 10 | 3 | 6 | 0 | 3 | 2 | 2 |
| Uno | 7 | 2 | 4 | 0 | 3 | 2 | 2 |
| Nano | 7 | 2 | 6 | 0 | 3 | 2 | 2 |
| Nucleo F303K8 | 6 | 1 | 4 | 1 | 3 | 2 | 2 |

In the ONLINE variants some DI and DO channels disappear because their pins are used by the SD card. The other channel numbers do not change. Each board reports its counts with the identity command (`0xEF`), used by the `Board_Info_Ex` example.

## Pinout per board

The channel numbers are the ones LabVIEW sends. Marks used in the tables:

- `*`: that DI channel shares its pin with an analog input, so the pin can be read as digital or analog (the mode changes by itself on each read).
- `(base)`: only exists in the base variant. In the ONLINE variants those pins become the SD card and DI and DO end earlier; the other channel numbers do not change.
- `(ADC2)`: returns `-1` while WiFi is connected (ONLINE variants).
- `(default)`: NeoPixel strip pin at startup; it is changed with command `0A`.

### ESP32 Wrover (Welcome Kit)

<p align="center">
  <img alt="Pinout of ESP32 Wrover" src="./imgs/tlg_pinout_esp32_wrover.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | GPIO0 | GPIO2 | GPIO36 | GPIO26 (DAC1) | GPIO4 | GPIO13 | GPIO25 (default) |
| 1 | GPIO15 | GPIO19 (base) | GPIO39 |  | GPIO12 | GPIO14 | GPIO27 |
| 2 | GPIO36 * | GPIO23 (base) | GPIO34 |  |  |  |  |
| 3 | GPIO39 * |  | GPIO35 |  |  |  |  |
| 4 | GPIO34 * |  | GPIO32 |  |  |  |  |
| 5 | GPIO35 * |  | GPIO33 |  |  |  |  |
| 6 | GPIO32 * |  |  |  |  |  |  |
| 7 | GPIO33 * |  |  |  |  |  |  |
| 8 | GPIO5 (base) |  |  |  |  |  |  |
| 9 | GPIO18 (base) |  |  |  |  |  |  |

- I2C LCD: SDA = GPIO21, SCL = GPIO22.
- SD (ONLINE only): SCK = GPIO18, MISO = GPIO19, MOSI = GPIO23, CS = GPIO5.
- All analog inputs are ADC1: they work even with WiFi on.
- GPIO12 is a boot pin: the connected load must be low at power-up. GPIO0 to ground at power-up enables flash mode.
- Not available on this board: GPIO16 and 17 (PSRAM), GPIO6 to 11 (flash).


### Arduino Nano ESP32

<p align="center">
  <img alt="Pinout of Arduino Nano ESP32" src="./imgs/tlg_pinout_nano_esp32.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | D0 | D9 | A0 |  | D4 | D7 | D2 (default) |
| 1 | D1 | D12 (base) | A1 |  | D5 | D8 | D3 |
| 2 | A0 * | D13 (base) | A2 |  | D6 |  |  |
| 3 | A1 * |  | A3 |  |  |  |  |
| 4 | A2 * |  | A6 (ADC2) |  |  |  |  |
| 5 | A3 * |  | A7 (ADC2) |  |  |  |  |
| 6 | A6 * (ADC2) |  |  |  |  |  |  |
| 7 | A7 * (ADC2) |  |  |  |  |  |  |
| 8 | D10 (base) |  |  |  |  |  |  |
| 9 | D11 (base) |  |  |  |  |  |  |

- I2C LCD: A4 (SDA), A5 (SCL).
- SD (ONLINE only): SCK = D13, MISO = D12, MOSI = D11, CS = D10.
- No DAC: the analog output answers `XX`.


### Arduino Uno

<p align="center">
  <img alt="Pinout of Arduino Uno" src="./imgs/tlg_pinout_uno.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | D2 | D12 | A0 |  | D3 | D9 | D6 (default) |
| 1 | D4 | D13 | A1 |  | D5 | D10 | D8 |
| 2 | D7 |  | A2 |  | D11 |  |  |
| 3 | A0 * |  | A3 |  |  |  |  |
| 4 | A1 * |  |  |  |  |  |  |
| 5 | A2 * |  |  |  |  |  |  |
| 6 | A3 * |  |  |  |  |  |  |

- I2C LCD: A4 (SDA), A5 (SCL). D0 and D1 are the USB.
- The analog input is 10-bit and returns counts from 0 to 1023, unscaled.
- The servo uses Timer1, so D9 and D10 are servo-only and not offered as PWM.
- While the NeoPixel strip updates, interrupts are disabled and the servo may jitter for an instant.


### Arduino Nano (ATmega328P)

<p align="center">
  <img alt="Pinout of Arduino Nano" src="./imgs/tlg_pinout_nano.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | D2 | D12 | A0 |  | D3 | D9 | D6 (default) |
| 1 | D4 | D13 | A1 |  | D5 | D10 | D8 |
| 2 | D7 |  | A2 |  | D11 |  |  |
| 3 | A0 * |  | A3 |  |  |  |  |
| 4 | A1 * |  | A6 |  |  |  |  |
| 5 | A2 * |  | A7 |  |  |  |  |
| 6 | A3 * |  |  |  |  |  |  |

Same as the Uno, with two more analog inputs (A6 and A7). Those two pins are analog-only: they are not in the DI list.


### Nucleo F303K8

<p align="center">
  <img alt="Pinout of Nucleo F303K8" src="./imgs/tlg_pinout_nucleo_f303k8.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | PA10 (D0) | PB3 (D13, LED) | PA0 (A0) | PA4 (A3, DAC1) | PA8 (D9) | PB5 (D11) | PB0 (D3) (default) |
| 1 | PA9 (D1) |  | PA1 (A1) |  | PA11 (D10) | PB4 (D12) | PA12 (D2) |
| 2 | PA0 * |  | PA3 (A2) |  | PB1 (D6) |  |  |
| 3 | PA1 * |  | PA7 (A6) |  |  |  |  |
| 4 | PA3 * |  |  |  |  |  |  |
| 5 | PA7 * |  |  |  |  |  |  |

- I2C LCD: PB7 (SDA, D4), PB6 (SCL, D5).
- Reserved: PA2 and PA15 (ST-Link USB serial port, which is the protocol port), PA13 and PA14 (SWD), PA5 and PA6 (tied to PB7 and PB6 by board jumpers), PF0 and PF1 (ST-Link clock).


## Notes per board

- **Analog input:** returns the ADC counts at their native resolution, unscaled: 0 to 4095 on ESP32, Nano ESP32 and Nucleo (12 bit) and 0 to 1023 on Uno and Nano (10 bit). To convert to volts divide by the board maximum (4095 or 1023) and multiply by Vref.
- **Analog output (DAC):** only the classic ESP32 and the Nucleo F303K8 have a real DAC. On the other boards the command answers `XX`.
- **ADC2 and WiFi:** in the ONLINE variants, ADC2 pins return `-1` while WiFi is connected. On the ESP32 Wrover every analog input is ADC1, so they are not affected.
- **ESP32 boot pins:** GPIO0, 2, 12 and 15 affect boot. Do not connect loads that force them to a level at power-up (GPIO12 on PWM channel 1, for example).
- **I2C LCD:** ESP32 Wrover uses SDA = GPIO21 and SCL = GPIO22. Nano ESP32, Uno and Nano use A4 (SDA) and A5 (SCL). Nucleo F303K8 uses PB7 (SDA) and PB6 (SCL).
- **NeoPixel:** up to 16 pixels. The default pin is channel 0 of the NeoPixel table; it can be changed with command `0x0A`.
- **Uno and Nano:** only 2 KB of RAM, and the servo uses Timer1, so D9 and D10 are servo-only.
- **Nano ESP32:** the firmware is built with GPIO numbering, but the names D2, A0, etc. remain the board labels.

## Unsupported boards

Generic ESP32-C3, ESP32-C6, ESP32-S3, ESP32 WROOM and Arduino MEGA have no firmware prepared in this version.
