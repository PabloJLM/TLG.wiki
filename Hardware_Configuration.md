# Hardware Configuration

[Español](./Configuración-de-Hardware)

This page explains how to flash the firmware to the board and check that it responds. You do not need Arduino IDE or PlatformIO, and nothing has to be compiled: the firmwares come precompiled in `firmware\bin`.

## What you need

- A board from the [Compatible hardware](./Compatible_hardware) list.
- A **data** USB cable (not charge-only).
- Windows, with the project unzipped (on Linux and macOS use `scripts/lv.sh`, see [Desktop tools](./Tools)).
- Internet only the first time the TLG Firmware Installer is opened (it installs PyQt5).

If the board does not show up as a COM port, install the driver for its chip: [CH340](https://sparks.gogo.co.nz/ch340.html) or [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).

## Flash the firmware

1. Connect the board over USB.
2. Double-click `scripts\Flasher.bat`. The first time it installs PyQt5 and may take a moment. In the first window choose **Flash firmware**.
3. In the flash window, choose the **board** and the **port**.
4. Press **Flash firmware**. The log shows the output of the flashing tool, just like a terminal.
5. When it finishes, the program sends a ping to the board. It must answer `AA`.

If you close the program before the flash ends, repeat from step 3.

This is the flashing window:

<p align="center"><img alt="Flash firmware window" src="./imgs/herramientas/flasher_cargar.png" /></p>

## Which tool each board uses

| Board | Tool | Notes |
|---|---|---|
| ESP32 Wrover (base and ONLINE) | esptool | A single file is written at address 0x0 |
| Nano ESP32 (base and ONLINE) | dfu-util | If it does not enter flash mode, put the board in DFU mode (double-tap the RESET button) |
| Nucleo F303K8 | File copy | The `.bin` is copied to the `NODE_F303K8` drive that appears when connected |
| Arduino Uno | avrdude | 115200 baud |
| Arduino Nano | avrdude | 57600 baud (old bootloader) |

The tools are in `Config\flashtools` (`esptool`, `dfu-util` and `avrdude`). The program uses them directly; there is nothing to install.

## Choosing the variant

- **Base:** input and output functions. Use it by default.
- **ONLINE:** adds WiFi, FTP and SD card (ESP32 only). It uses more memory and the SD pins are no longer available as DI and DO. See [Compatible hardware](./Compatible_hardware).

## Test the board

With the firmware loaded, you can check the communication in several ways:

1. **Ping from the TLG Firmware Installer:** when the flash ends, `AA` must appear.
2. **From LabVIEW:** open any example, choose the port in the VISA resource and run it. To check which firmware the board has, use the example `Ejemplos\Avanzados\Board_Info_Ex.vi`.
3. **Without LabVIEW:** `scripts\Tester.bat` sends single commands and shows the answer in hexadecimal.
4. **With the TLG Instrument Manager:** `scripts\Hub.bat` connects to the board and shows its identity and its Vref. See [Desktop tools](./Tools).

## If something fails

- **Port not found:** try another data cable or USB port, and check the driver.
- **Flash fails on an ESP32:** close any program that has the port open (serial monitor, LabVIEW VIs). On some boards you must hold the BOOT button when starting.
- **Nano ESP32 not detected:** enter DFU mode and flash again.
- **Board flashes but does not answer the ping:** unplug and replug the USB and repeat.

More solutions in the [FAQ](./FAQ_English).
