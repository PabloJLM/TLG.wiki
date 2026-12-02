# TLG Wiki

[Español](./Home) | English

<div align="center">
  <img width="800" alt="Universidad Galileo" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />
</div>

## What is TLG

TLG is an open-source educational framework to **use an ESP32, Arduino or Nucleo board as a data acquisition card** over USB. You do not program the board: you load a precompiled firmware and control it from the computer.

You can control it in two ways:

- **With LabVIEW**, using the VIs and examples of the project.
- **Without LabVIEW**, using two desktop programs written in Python: the **TLG Instrument Manager** (virtual instruments) and **MiLOVIP** (visual block editor).

The hard parts (firmware, protocol, flashing tools) come solved, so students can focus on learning virtual instrumentation.

```
Computer (LabVIEW, TLG Instrument Manager or MiLOVIP)  --  USB serial, 115200  --  board running the TLG firmware
```

## Where do I start

Pick the route that fits you.

| I am... | I want to... | Start here |
|---|---|---|
| **A student with LabVIEW** | Read sensors and drive actuators from a VI | [Quick start](./Quick_Start), then [Examples](./Examples) |
| **Someone without LabVIEW** | Measure and generate signals without programming | [Quick start](./Quick_Start) (no-LabVIEW route), then [TLG Instrument Manager](./Hub_English) or [MiLOVIP](./MiLOVIP_English) |
| **A teacher or instructor** | Prepare the lab and the boards | [Compatible hardware](./Compatible_hardware), [Hardware Configuration](./Hardware_Configuration) and [Examples](./Examples) |
| **A developer** | Send custom commands or talk to the board from another program | [Communication](./LabVIEW-ESP32-Communication) |
| **Having a problem** | Fix an error | [FAQ](./FAQ_English) |

## Key idea: channels, not pins

LabVIEW (or the TLG Instrument Manager, or MiLOVIP) sends the **channel number** (channel 0, channel 1, ...) and the firmware maps it to the **physical pin** of each board. That is why the same example works on any board: only the pin behind each channel changes. The table for each board is in [Compatible hardware](./Compatible_hardware).

## Supported boards

| Board | Firmware | DAC | Verified on hardware |
|---|---|---|---|
| ESP32 Wrover (Welcome Kit) | base and ONLINE | Yes | Yes (base) |
| Arduino Nano ESP32 | base and ONLINE | No | Yes (base) |
| Nucleo F303K8 | base | Yes | Pending |
| Arduino Uno | base | No | Yes |
| Arduino Nano | base | No | Yes |

"Pending" means the firmware compiles and the pins are defined, but it has not been tested on the real board yet. "(base)" means the ONLINE variant (WiFi, FTP and SD) has not been verified on hardware yet. The **ONLINE variant** adds WiFi, an FTP server and an SD card (ESP32 only).

## What you can do

| Feature | Detail |
|---|---|
| Digital inputs and outputs | Read buttons, light LEDs |
| Analog input | ADC counts at the native resolution: 0 to 4095 (ESP32, Nucleo) or 0 to 1023 (Uno, Nano) |
| Analog output (DAC) | ESP32 Wrover and Nucleo F303K8 only |
| Function generator | Sine, triangle, square and sawtooth in hardware. ESP32 Wrover only |
| PWM | 1 kHz, duty from 0 to 255 |
| Servo | 0 to 180 degrees |
| NeoPixel | The whole strip or one pixel, up to 16 |
| I2C LCD | 16x2 |
| Board identity | Model, version and channel counts |
| WiFi, FTP and SD | ONLINE firmware only |

## Desktop tools

Python programs opened with a double-click in the `scripts` folder. They do not need LabVIEW.

| Tool | What it does |
|---|---|
| [TLG Instrument Manager](./Hub_English) | Multimeter, oscilloscope, generator, supply, Bode, digital inputs and outputs, and calibration |
| [MiLOVIP](./MiLOVIP_English) | Visual block editor with a front panel and a diagram, similar to LabVIEW, with 21 examples |
| TLG Firmware Installer | Flashes the firmware to the board |
| TLG CLI | Sends single commands and shows the response |

The TLG Instrument Manager and MiLOVIP have a **simulator**: you can try them without a board. More details in [Desktop tools](./Tools).

## Installation

You need **LabVIEW 2025 Q1 or later**, **NI-VISA** and **VI Package Manager (VIPM)**. If you only use the desktop tools, you need none of that.

- [Download LabVIEW](https://www.ni.com/en/support/downloads/software-products/download.labview.html)
- [Download JKI VI Package Manager](https://www.ni.com/en/support/downloads/tools-network/download.jki-vi-package-manager.html)

### Online installation

1. Open VIPM and select your LabVIEW version.
2. Search for **TLG**, open the package and press **Install**.
3. Open one of the examples to check that it was installed.

### Local installation

1. Download the `.vip` package from the **Releases** section of the GitHub repository.
2. In VIPM: **File, Open Package File(s)** and choose the downloaded file.
3. Press **Add To Library & Install**.
4. Open one of the examples to check that it was installed.

### What the package includes

| Folder | Contents |
|---|---|
| `Basicas`, `Avanzadas` | VIs to use the board |
| `Interno` | Support VIs (do not modify) |
| `Ejemplos` | Ready-to-run examples |
| `firmware\bin` | Precompiled firmwares |
| `Config\flashtools` | esptool, dfu-util and avrdude |
| `Config\python` | The project's own Python |
| `scripts` | Launchers: `Flasher.bat`, `Hub.bat`, `MiLOVIP.bat`, `Tester.bat` |
| `docs` | Protocol and LTspice schematics |

You do not need to install Arduino IDE or PlatformIO, and nothing has to be compiled. The desktop tools need internet only the first time, to install PyQt5.

You can also download the repository as a ZIP; if you do, unblock it before extracting (see [The .bat files do not run](./FAQ_English#the-bat-files-do-not-run)).

## All pages

| Page | Contents |
|---|---|
| [Quick start](./Quick_Start) | From zero to the first reading in 5 steps |
| [Compatible hardware](./Compatible_hardware) | Boards, channels, pins and limitations |
| [Hardware Configuration](./Hardware_Configuration) | Flashing the firmware and testing the board |
| [Available Functions](./Available_Functions) | The project VIs and what each one does |
| [Examples](./Examples) | Basic and advanced examples |
| [Desktop tools](./Tools) | TLG Instrument Manager, MiLOVIP, TLG Firmware Installer and TLG CLI |
| [TLG Instrument Manager](./Hub_English) | Virtual instruments and calibration |
| [MiLOVIP](./MiLOVIP_English) | Visual block editor |
| [Customization](./Personalization) | Language, colors, calibration and your own blocks with JSON |
| [LabVIEW and board communication](./LabVIEW-ESP32-Communication) | The serial protocol, command by command |
| [FAQ](./FAQ_English) | Questions and troubleshooting |

## Authors

- **Pablo Jose Lopez Mazariegos**: design, development and main LabVIEW and firmware programming. Tesla Lab, Universidad Galileo.
- **Ing. Amilcar Veliz**: collaboration on technical documentation and LabVIEW diagram design.
- **Universidad Galileo**: academic support and resources for this framework.

## License

Distributed under the **MIT** license: free to use, modify and distribute for educational, personal or commercial purposes, keeping credit to the original authors.
