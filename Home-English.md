# LV_ESP32 Wiki

[Español](./Home) | English

<div align="center">
  <img width="800" alt="Universidad Galileo" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />
</div>

## What is LV_ESP32

LV_ESP32 is an open-source educational framework that connects **LabVIEW** to **ESP32**, **Arduino** and **Nucleo** boards over USB. A LabVIEW VI reads and writes digital and analog inputs and outputs, PWM, servos, NeoPixels and I2C LCD displays, and the student never has to program the board.

The hard parts (firmware, protocol, flashing tools) come solved, so students can focus on learning virtual instrumentation.

The project also ships desktop tools in Python that use the same board and the same protocol, with no LabVIEW needed. They are the **Hub** (virtual instruments) and **CamiLab** (visual block editor), both provisional names, plus the flasher and the board tests. See [Desktop tools](./Tools).

## How it works

```
LabVIEW  --  serial VISA (USB, 115200)  --  board running the LV_ESP32 firmware
```

There is a single protocol for all boards. LabVIEW sends the **channel number** (channel 0, channel 1, ...) and the firmware maps it to the physical pin of each board. That is why the same example works on any board: you only change the board. Details in [LabVIEW and board communication](./LabVIEW-ESP32-Communication).

## Supported boards

| Board | Firmware variants |
|---|---|
| ESP32 Wrover (Welcome Kit) | base and ONLINE |
| Arduino Nano ESP32 | base and ONLINE |
| Nucleo F303K8 | base |
| Arduino Uno | base |
| Arduino Nano | base |

The **ONLINE variant** adds WiFi, an FTP server and an SD card (ESP32 only). The channel and pin table of each board is in [Compatible hardware](./Compatible_hardware).

## Features

- Digital input and output
- Analog input (always 0 to 4095, on every board)
- Analog output (real DAC, where the board has one)
- Hardware function generator on the DAC (ESP32 Wrover only)
- PWM at 1 kHz
- Servo from 0 to 180 degrees
- NeoPixels (all at once or one by one)
- 16x2 I2C LCD display
- Board identification and channel counts
- ONLINE only: WiFi, FTP and SD card

## Desktop tools

Python programs opened with a double-click in `scripts`. The names Hub and CamiLab are provisional.

| Tool | What it does |
|---|---|
| [Hub](./Hub_English) | Multimeter, oscilloscope, generator, supply, Bode, digital inputs and outputs, and calibration |
| [CamiLab](./CamiLab_English) | Visual block editor with a front panel and a diagram, with 9 examples |
| Flasher, Probe and Tester | Flash the firmware and test the board |

The Hub and CamiLab have a simulator, so they can be tried without a board. They have only been verified with the ESP32 Wrover. More details in [Desktop tools](./Tools).

## Installation

You need **LabVIEW 2025 Q1 or later**, **NI-VISA** and **VI Package Manager (VIPM)**.

- [Download LabVIEW](https://www.ni.com/en/support/downloads/software-products/download.labview.html)
- [Download JKI VI Package Manager](https://www.ni.com/en/support/downloads/tools-network/download.jki-vi-package-manager.html)

### Online installation

1. Open VIPM and select your LabVIEW version.
2. Search for **LV_ESP32**, open the package and press **Install**.
3. Open one of the examples to check that it was installed.

### Local installation

1. Download the `.vip` package from the **Releases** section of the GitHub repository.
2. In VIPM: **File, Open Package File(s)** and choose the downloaded file.
3. Press **Add To Library & Install**.
4. Open one of the examples to check that it was installed.

The package includes the **precompiled firmwares** (`firmware\bin`), the flashing tools (esptool, dfu-util and avrdude, in `Config\flashtools`), the **flasher with a window** (`scripts\Flasher.bat`), the desktop tools ([Hub and CamiLab](./Tools)) and the VIs (`Basicas`, `Avanzadas`, `Interno` and `Ejemplos`). You do not need to install Arduino IDE or PlatformIO, and nothing has to be compiled. The desktop tools need internet only the first time, to install PyQt5.

You can also download the repository as a ZIP; if you do, unblock it before extracting (see [The .bat files do not run](./FAQ_English#the-bat-files-do-not-run)).

## Quick start

1. Connect the board over USB with a **data** cable, not a charge-only one.
2. Double-click `scripts\Flasher.bat` and choose **Flash firmware**.
3. Choose the board and the port, and press **Flash firmware**.
4. Open an example in LabVIEW (for instance `Ejemplos\Basicos\Digital_Write_Ex.vi`), choose the VISA resource of your board and run it.

The full steps are in [Hardware Configuration](./Hardware_Configuration).

## Documentation

| Page | Contents |
|---|---|
| [Compatible hardware](./Compatible_hardware) | Boards, channels, pins and limitations |
| [Hardware Configuration](./Hardware_Configuration) | Flashing the firmware and testing the board |
| [LabVIEW and board communication](./LabVIEW-ESP32-Communication) | The serial protocol, command by command |
| [Desktop tools](./Tools) | Hub, CamiLab, Flasher, Probe and Tester, how to open them and their limits |
| [Hub](./Hub_English) | Virtual instruments and calibration |
| [CamiLab](./CamiLab_English) | Visual block editor and examples |
| [Available Functions](./Available_Functions) | The project VIs and what each one does |
| [Examples](./Examples) | Basic and advanced examples |
| [FAQ](./FAQ_English) | Questions and troubleshooting |

## Authors

- **Pablo Jose Lopez Mazariegos**: design, development and main LabVIEW and firmware programming. Tesla Lab, Universidad Galileo.
- **Ing. Amilcar Veliz**: collaboration on technical documentation and LabVIEW diagram design.
- **Universidad Galileo**: academic support and resources for this framework.

## License

Distributed under the **MIT** license: free to use, modify and distribute for educational, personal or commercial purposes, keeping credit to the original authors.
