# Frequently Asked Questions (FAQ)

[Español](./FAQ)

## General

### What is TLG

An educational framework that connects LabVIEW to ESP32, Arduino and Nucleo boards over a serial port. It lets you use digital pins, PWM, analog inputs, DAC, servos, NeoPixels and I2C LCD without programming the board.

### Who is it for

Engineering students learning virtual instrumentation, and people with basic LabVIEW knowledge who want to prototype without writing C++.

### Is it free

Yes, under the MIT license.

### What changed in this version

- LabVIEW sends **channel numbers** and the firmware maps them to each board pin. The same VI works on every board.
- The firmwares come **precompiled** in `firmware\bin`. There is no need to install Arduino IDE, PlatformIO or arduino-cli.
- The firmware is flashed with a window program (`scripts\Flasher.bat`) that uses the esptool, dfu-util and avrdude included in the project.
- There is an ONLINE variant with WiFi, FTP and SD card for ESP32.
- There is a hardware function generator on the DAC of the ESP32 Wrover.
- There are desktop tools in Python, the TLG Instrument Manager and MiLOVIP, and a program to test the board without LabVIEW (TLG CLI). See [Desktop tools](./Tools).

VIs from earlier versions that sent the pin number are not compatible with the new protocol.

## Hardware

### Which boards are compatible

ESP32 Wrover, Arduino Nano ESP32, Nucleo F303K8, Arduino Uno and Arduino Nano. See [Compatible hardware](./Compatible_hardware). The ESP32 Wrover, Nano ESP32, Uno and Nano are verified on hardware (base variant). The Nucleo F303K8 and the ONLINE variants compile and are pending verification.

### Are the pins the same on every board

No, but you do not need to worry: LabVIEW uses the channel number and each board maps it to its own pin. Check the table for your board to know where to connect.

### Why does an analog reading on an Uno go up to 1023 and on an ESP32 up to 4095

Because the firmware returns the ADC counts unscaled. The Uno and the Nano have a 10-bit ADC (0 to 1023) and the ESP32, Nano ESP32 and Nucleo a 12-bit one (0 to 4095). To get volts, divide by the maximum of your board and multiply by Vref.

### What does it mean that a board has no DAC

It has no real digital-to-analog converter. The analog output command answers `XX` and the other functions work normally.

### Which USB cable do I need

A **data** cable. Charge-only cables cannot program the board.

### Do I need to install drivers

Usually not. If the board does not appear as a COM port, install the [CH340](https://sparks.gogo.co.nz/ch340.html) or [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) driver according to the chip on your board.

### Can I use another ESP32 board

It may work, but it is not validated: the firmware needs a channel table for that board and must be rebuilt.

## Software

### What do I need to install

LabVIEW, NI-VISA and VIPM to install the package (or the unzipped project if you download a ZIP). You do not need to install Python: the project includes its own, and the desktop tools install PyQt5 the first time (needs internet).

### How do I flash the firmware

Open `scripts\Flasher.bat`, choose the board and the port, and press **Flash firmware**. See [Hardware Configuration](./Hardware_Configuration).

### How do I update the firmware

Repeat the flash. The new firmware overwrites the old one.

### What do I do when I change boards

1. Flash the firmware of the new board.
2. In LabVIEW choose the new port in the VISA resource.
3. Check which pin each channel maps to on that board.

The VIs are the same.

### How do I know which firmware my board has

With the identity command `EF` (example `Board_Info_Ex.vi`). It answers a line that starts with `LV,` and includes the variant, the version, the board and the channel count of each type. If it does not answer with that format, the board does not have this firmware.

### Do I need internet

Only the first time you open a desktop tool (TLG Firmware Installer, TLG Instrument Manager or MiLOVIP), to install PyQt5.

### Can I modify the firmware

Yes, it is open source, but you need to build it with PlatformIO (the repository `platformio.ini` project). Modifying it may break compatibility with the VIs.

### Can I use the board without LabVIEW

Yes. The TLG Instrument Manager offers virtual instruments and MiLOVIP a block editor, both in Python and using the same protocol. See [Desktop tools](./Tools).

### How do I try it without a board

The TLG Instrument Manager and MiLOVIP have a simulator, a virtual board that answers the same protocol. In the TLG Instrument Manager, choose Simulator in the port list. It is useful to learn the interface, not to measure.

### What are TLG Instrument Manager and MiLOVIP

They are two desktop tools. [TLG Instrument Manager](./Hub_English) gathers the virtual instruments and [MiLOVIP](./MiLOVIP_English) is the visual block editor.

## Package installation

### I cannot find TLG in VIPM

1. Check your internet connection: online installation needs it.
2. Update VIPM to the latest version.
3. Use the local installation: download the `.vip` from Releases and install it with File, Open Package File(s).
4. Check your LabVIEW version: it must be 2025 Q1 or later.

### The installation stops or fails

Common causes: an antivirus blocks the installation, insufficient permissions (open VIPM as administrator), LabVIEW open during installation (close it) or low disk space.

## The .bat files do not run

### Windows blocked the file

If you downloaded the project as a ZIP, Windows marks the files as coming from outside. Right-click the `.zip` before extracting, Properties, check **Unblock** and extract again.

### SmartScreen shows a warning

Press **More info** and then **Run anyway**.

### The project is in OneDrive

Some files may be cloud-only. Right-click the folder and choose **Always keep on this device**.

### The antivirus blocks it

Add the project folder to the exclusions.

### The window opens and closes immediately

The `.bat` ran but failed. Open PowerShell in the `tools` folder (Shift and right-click, **Open PowerShell window here**) and run the file from there to see the message. The most common cause is a missing `Config\python` folder because the project was copied incompletely.

### The path has spaces

If you call the `.bat` from LabVIEW, the path must be quoted.

## Flashing problems

### "Failed to connect" or the flash fails

1. Close everything that may have the port open (serial monitors, LabVIEW VIs).
2. Try another cable, a data one.
3. On some ESP32 boards you must hold the BOOT button when starting the flash.
4. Try another USB port, preferably one directly on the computer rather than an unpowered hub.

### "Access is denied" or the port is busy

Another program has the port. Close it.

### Nano ESP32 does not flash

Put the board in DFU mode (double-tap the RESET button) and repeat the flash.

### Nucleo F303K8

The flash copies the file to the `NODE_F303K8` drive. If the drive does not appear, reconnect the board.

### Arduino Nano does not flash

Nanos with the old bootloader use 57600 baud. The program already uses it for the Nano; if your board is a newer one, try the Uno option.

### The firmware flashes but the board does not answer the ping

Unplug and replug the USB and repeat. If it is still the same, flash the firmware again.

## Usage and functionality

### How does the protocol work

A command byte, its parameters, and almost always two response bytes (`AA` success, `XX` error). See [Communication](./LabVIEW-ESP32-Communication).

### Can I control several boards from one VI

Yes. Open a separate connection for each board, each on its own port, and close them when done.

### What is the maximum speed

115200 baud. In practice 100 to 500 readings per second are reached, limited by USB and LabVIEW. It is enough for temperature, light or position, but not for audio or vibration. The TLG Instrument Manager and MiLOVIP use the same link, so they have the same limit.

### Can I read several sensors at once

Readings are sequential. Use a loop in LabVIEW; the speed is shared among the sensors.

### Do NeoPixels work on any pin

Each board has two pin options for the strip, chosen with command `0A`. Up to 16 pixels are supported.

### What is the ONLINE variant

An ESP32 firmware that adds WiFi, an FTP server and an SD card. It is flashed like the normal firmware and uses commands `C1` to `C6`. In it, the SD pins are no longer available as DI and DO, and ADC2 pins return `-1` while WiFi is connected.

## Common problems

### A VI takes several seconds to respond

Almost always the VISA Read is waiting for more bytes than the board sends. For almost every command the byte count must be exactly 2; for analog, identity and status, use a read up to the newline (`CMDLinea.vi`).

### Timeout error

Check the COM port, that the firmware is flashed, that the cable is a data one and that no other program uses the port. Use a timeout of at least 1000 ms.

### The board answers XX to everything

The most common cause is a malformed byte. If you use numeric controls in hexadecimal, `F0` is a single value; do not split it into two boxes.

### Error 1073676294 in VISA Read

It is the warning `0x3FFF0006` (the maximum byte count was reached). It is not an error. The same goes for `0x3FFF0005` (the termination character was found).

### The COM port number changed

Windows may reassign it on reconnect. Always use the VISA resource selector and press **Refresh** if it does not appear.

### LabVIEW does not see the board after unplugging the USB

1. **Refresh** in the VISA resource selector.
2. Reconnect the USB, wait 3 seconds and Refresh again.
3. Close LabVIEW completely and open it again.
4. In NI MAX, select Devices and Interfaces and press F5.

### ADC values are noisy

Filter in LabVIEW (moving average), add a 0.1 uF capacitor between the pin and GND, use short wires and power sensors from a stable supply. The ESP32 ADC is not linear near zero.

### The servo moves erratically

Power the servo from an external 5 V supply with common ground, use angles from 0 to 180 and leave a small delay between commands.

### The I2C LCD shows nothing

Check the I2C address (0x27 or 0x3F), the SDA and SCL connections, the contrast potentiometer and the backlight.

### The NeoPixel always lights white

Some strips sold as WS2812B are actually four-channel (SK6812 type) and get out of sync with three bytes per pixel. Also confirm how many LEDs are really soldered: if the chain is broken at some point, the following ones do not light.

### The Arduino Uno or Nano resets by itself

They have only 2 KB of RAM. Avoid adding libraries or large variables to the firmware.

## Development and contributions

### How do I report a bug

On GitHub Issues or by email to pablo.lopezmazariegos@galileo.edu. Include the LabVIEW version, board, steps to reproduce and screenshots if possible.

### Can I contribute

Yes: features, fixes, documentation, examples and translations. Write to pablo.lopezmazariegos@galileo.edu to coordinate.

### Can I use it in commercial projects

Yes, the MIT license allows it. Keep credit to the authors. The project is provided as is, without warranty.

## Support

Universidad Galileo students: consult your instructor first. Other users: email or GitHub Issues, after checking this FAQ.

Contact: pablo.lopezmazariegos@galileo.edu
