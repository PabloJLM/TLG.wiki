# Quick start

[Español](./Inicio-Rapido)

This page takes you from the board in the box to your first reading. Steps 1 to 3 are the same for everyone; in step 4 you choose **with LabVIEW** or **without LabVIEW**.

## What you need

- A board from the [Compatible hardware](./Compatible_hardware) list. If in doubt, the **ESP32 Wrover** is the most tested one.
- A USB **data** cable (charge-only cables do not work).
- Windows with the project already installed or unzipped (see [Installation](./Home-English#installation)).
- For the LabVIEW route: LabVIEW 2025 Q1 or later and NI-VISA.

## Step 1. Connect the board

Connect the board over USB. It should appear as a COM port in Device Manager. If it does not, try another cable or install the driver for its chip ([CH340](https://sparks.gogo.co.nz/ch340.html) or [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)).

## Step 2. Flash the firmware

1. Double-click `scripts\Flasher.bat`. The first time it installs PyQt5 and needs internet.
2. Choose **Flash firmware**.
3. Choose your **board** and the **port**, and press **Flash firmware**.
4. When it finishes, the ping must answer `AA`.

Use the **base** variant unless you need WiFi, FTP or SD. Details and common problems in [Hardware Configuration](./Hardware_Configuration).

This is the flashing window:

<p align="center"><img alt="Flash firmware window" src="./imgs/herramientas/flasher_cargar.png" /></p>

## Step 3. Check which pin each channel uses

Open the table for your board in [Compatible hardware](./Compatible_hardware). For example, on the ESP32 Wrover digital output channel 0 is GPIO2 and analog input channel 0 is GPIO36.

## Step 4A. With LabVIEW

1. Open `Ejemplos\Basicos\Digital_Write_Ex.vi`.
2. In the **VISA resource** control choose the port of your board.
3. Set the channel to 0 and run the VI. Flip the switch and the output should change state (connect an LED with a resistor to see it).
4. Always finish with the **Stop** button, not the abort button, so the port is released.

Next: [Examples](./Examples) and [Available Functions](./Available_Functions).

## Step 4B. Without LabVIEW

1. Double-click `scripts\Hub.bat`.
2. Choose the port and press **Connect**. Wait about 2 seconds, because the board restarts.
3. Open the **DMM** instrument to measure an analog input, or **DigOut** to switch an output.

If you prefer to build your own instrument with blocks, open `scripts\MiLOVIP.bat` and load an example from **File, Examples**.

**No board:** choose **Simulator** in the port list. It is good for learning the interface, but what you measure there says nothing about the real board.

Next: [TLG Instrument Manager](./Hub_English) and [MiLOVIP](./MiLOVIP_English).

## If something does not work

| Symptom | What to do |
|---|---|
| The port does not appear | Another (data) cable, another USB port, or install the driver |
| Flashing fails | Close everything that uses the port. On some ESP32 boards, hold BOOT at the start |
| The `.bat` opens and closes | See [The .bat files do not run](./FAQ_English#the-bat-files-do-not-run) |
| The VI gives a timeout | Check the port, that the firmware is loaded and that nothing else uses the port |
| The board answers `XX` | Channel out of range, or a function that board lacks (for example, DAC on an Uno) |

More solutions in the [FAQ](./FAQ_English).
