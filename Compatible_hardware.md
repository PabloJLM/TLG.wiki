# Compatible Hardware

[Español](./Hardware_compatible)

LV_ESP32 uses **one firmware** (`firmware/firmware.ino`) compiled with **arduino-cli** for each board. What differs between boards is isolated in `lv_hal.h`, so the VIs do not change when you change board.

---

## Board catalog

| Board | Status | Notes |
|---|---|---|
| ESP32 Dev Module (WROOM) | In catalog | Base board of the catalog. Worked fully, DAC included, with the previous firmware (v2). |
| ESP32 WROVER | Tested | Everything works, DAC included. Main board for the demos. |
| Arduino UNO R3 | Tested | No DAC. ADC scaled to 12 bits by the firmware. |
| Arduino Nano | In catalog | No DAC. Uses the old-bootloader setting (`atmega328old`). |
| ESP32-S3 Dev Module | In catalog | No DAC. |
| Arduino Nano ESP32 | In catalog | Official Arduino board (ESP32-S3). No DAC. NeoPixel on a different pin. |
| Arduino MEGA 2560 | In catalog | No DAC. |
| ESP32 / WROVER / Nano ESP32 **+ ESP-NOW** | In catalog | Same firmware with the radio enabled. See [ESP-NOW](./ESP-NOW-English). |

**Tested** means the current firmware was uploaded and **Test board** was run against real hardware. **In catalog** means the board is configured and should work, but it has not been verified on hardware yet; if you use one and it works (or fails), let us know.

### Not supported for now

- **ESP32-C3 and ESP32-C6**: RISC-V architecture, not in the catalog.
- **STM32**: the firmware has a path for STM32, but it has never been tested on hardware.
- **ESP32 boards with their own peripherals** (ESP32-CAM, M5Stack, TTGO…): if they use the `esp32:esp32` core they may work once added to the catalog (see the [FAQ](./FAQ_English)), but they are not validated.

---

## Default pins

The pins used by the examples and by **Test board** differ per board. The firmware resolves the internal ones; you only choose the pin in the VI.

| Function | ESP32 | Arduino UNO / Nano | Nano ESP32 |
|---|---|---|---|
| NeoPixel (data) | GPIO 25 | pin 6 | D2 (GPIO 5) |
| Test digital | GPIO 4 | pin 4 | D4 |
| Test analog | GPIO 34 | A0 (= 14) | A0 |
| Test PWM | GPIO 13 | pin 9 | D9 |
| DAC | GPIO 26 | none | none |

The NeoPixel pin can be changed at build time with the `-DLV_NEOPIXEL_PIN=<n>` flag in the board catalog, without touching the code.

---

## What changes per board

### ADC

The firmware **always returns 0–4095**. An ESP32 ADC is 12-bit; a UNO's is 10-bit (0–1023) and the firmware scales it. A panel calibrated for an ESP32 therefore shows the same on a UNO.

### DAC

Only the classic ESP32 (WROOM/WROVER) has a real DAC, and only on **GPIO 26** (25 is reserved for the NeoPixel). On every other board the command answers `XX` instead of inventing a value.

### PWM

8-bit resolution (0–255) on all boards. On ESP32 it is hardware PWM at 1000 Hz, with its own channel per pin (up to 8 different pins). On AVR it uses `analogWrite`, which **only works on the `~` pins** (3, 5, 6, 9, 10 and 11 on the UNO) and has a fixed frequency of about 490 Hz or 980 Hz depending on the pin.

### NeoPixel

Up to **16 pixels** in a chain. Color order is GRB (WS2812B). If your strip has fewer, the extra indexes light nothing.

### ESP-NOW and ADC2

With the radio on ("+ ESP-NOW" variants), the ESP32's ADC2 pins cannot be read: GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26 and 27. The firmware returns `-1` instead of an invalid value. Use ADC1 pins (GPIO 32 to 39).

### Memory on AVR

The UNO and Nano have 2 KB of RAM. The firmware fits, but adding your own libraries to the sketch can make it tight. Check the `Global variables use … bytes (…%)` line in the upload log: above ~75 % the board may reset on its own.

---

## USB drivers

Most boards are recognized automatically on Windows 10/11. If no port shows up, install the driver for your board's USB-serial chip:

- **CH340** (many cheap Nano and ESP32 clones): [download](https://sparks.gogo.co.nz/ch340.html)
- **CP2102** (many ESP32 DevKits): [download](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

And always use a **data** USB cable, not a charge-only one.

---

Next step: [Hardware Configuration](./Hardware_Configuration).
