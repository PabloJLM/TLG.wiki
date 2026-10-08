# Welcome to the **LV_ESP32** wiki

[Español](./Home) | English

<div align="center">
  <img width="800" alt="Universidad Galileo" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />
</div>

---

## What is LV_ESP32?

LV_ESP32 is an open-source educational framework that connects **LabVIEW** with **ESP32** and **Arduino** boards over USB. With it, a LabVIEW VI reads and writes digital pins, PWM, ADC, DAC, servos, NeoPixels and I2C LCD displays, without the student writing any board code.

The hard parts (firmware, compilation, protocol) come solved, so students can focus on learning virtual instrumentation.

## How it works

```
LabVIEW  ──  VISA serial (USB, 115200)  ──  board running the LV_ESP32 firmware
```

One firmware and one protocol for every board. The VIs are the same on an ESP32 as on an Arduino UNO; the firmware's hardware abstraction layer (`lv_hal.h`) absorbs the differences. Details in [LabVIEW ↔ Board Communication](./LabVIEW-ESP32-Communication).

## Supported boards

| Family | Boards |
|---|---|
| ESP32 | Dev Module (WROOM), WROVER, ESP32-S3, Arduino Nano ESP32 |
| Arduino AVR | UNO R3, Nano, MEGA 2560 |

The full list, with what has and has not been tested, is in [Compatible Hardware](./Compatible_hardware).

## Functions

**Basic:** digital input and output, PWM, analog read (ADC) and analog output (DAC, where the board has one).

**Special:** servo, I2C LCD display, NeoPixels (all at once or one by one), ADXL335 analog accelerometer, function generator and TDMS reports (generate and read).

## Installation

You need **LabVIEW 2025 Q1 or later** and **VI Package Manager (VIPM)**.

- [Download LabVIEW](https://www.ni.com/en/support/downloads/software-products/download.labview.html)
- [Download JKI VI Package Manager](https://www.ni.com/en/support/downloads/tools-network/download.jki-vi-package-manager.html)

### Online installation

1. Open VIPM and select your LabVIEW version.
2. Search for **LV_ESP32**, open the package and click **Install**.
3. Open one of the examples to check that the installation worked.

### Local installation

1. Download the `.vip` package from the GitHub repository.
2. In VIPM: **File → Open Package File(s)** and pick the downloaded file.
3. Click **Add To Library & Install**.
4. Open one of the examples to check that the installation worked.

## Two ways to get the project

| | Repository or `.vip` package | Portable ZIP |
|---|---|---|
| What it is | The project sources | A ready-made folder: `LV_ESP32_Portable_<date>.zip` |
| Size | Light | Heavy (the board support is bundled inside) |
| Internet | Once, for **Instalar dependencias** (~1 GB for ESP32) | **Not needed**: everything is inside |
| Best for | Developers, or anyone who wants the latest version | Classes and labs with limited networks |

The **portable ZIP** includes Python with PyQt5, arduino-cli, the support for the board families it was built with (ESP32 and/or Arduino AVR), the libraries and the firmware. You unzip it and use it, with nothing to install. If you use a board from a family that was not included, you need to run **Instalar dependencias** once, with internet.

Whoever prepares the ZIP runs `tools\make_bundle.py` on their own computer (with the dependencies already installed) and distributes it. If you downloaded a ZIP, **unblock it before extracting** (see [.bat files do not run](./FAQ_English#bat-files-do-not-run)).

## Getting started (5 minutes)

1. Plug the board in over USB (with a **data** cable, not a charge-only one).
2. In the package folder, double-click `tools\lv_gui.bat`.
3. Click **Install dependencies** (once only, needs internet; not needed with the portable ZIP).
4. Click **Upload firmware**, choose your board and port, and upload.
5. Open an example in LabVIEW, pick your board's VISA resource and run it.

Step-by-step with screenshots, and what to do if something fails, is in [Hardware Configuration](./Hardware_Configuration).

## Documentation

| Page | Contents |
|---|---|
| [Compatible Hardware](./Compatible_hardware) | Boards, pins and the limits of each one |
| [Hardware Configuration](./Hardware_Configuration) | Install dependencies, upload firmware and test the board |
| [LabVIEW ↔ Board Communication](./LabVIEW-ESP32-Communication) | The serial protocol, command by command |
| [Available Functions](./Available_Functions) | The package VIs and what each one does |
| [Examples](./Examples) | Basic and advanced examples |
| [Frequently Asked Questions (FAQ)](./FAQ_English) | Questions and troubleshooting |

## Authorship

- **Pablo José López Mazariegos** — design, development and main programming in LabVIEW and firmware. Tesla Lab, Universidad Galileo.
- **Eng. Amílcar Veliz** — contributor to the technical documentation and to the design of the LabVIEW diagrams.
- **Universidad Galileo** — academic support and resources for the development of this framework.

## License

Distributed under the **MIT License**: free to use, modify and distribute for educational, personal or commercial purposes, as long as credit to the original authors is kept.
