# Hardware Configuration

[Español](./Configuración-de-Hardware)

This page takes your board from "fresh out of the box" to "ready to use from LabVIEW". Everything is done with graphical windows: **you do not need to open a terminal or PowerShell**.

There are two windows, one double-click each:

| What you want to do | File in `tools\` | When |
|---|---|---|
| Install dependencies and upload the firmware | `lv_gui.bat` | The first time, and whenever you change board |
| Check that the board responds | `lv_probe_gui.bat` | After uploading the firmware, or when something fails |

---

## Requirements

- LabVIEW 2025 Q1 or later and the LV_ESP32 package installed (see [Home](./Home-English)).
- A board from the [Compatible Hardware](./Compatible_hardware) list.
- A **data** USB cable (not charge-only).
- Internet **only** the first time, to download the tools.

You do not need Arduino IDE, Python or anything else: the package ships its own Python and downloads its own arduino-cli, all inside its folder. Nothing is installed in your Windows user profile.

---

## Step 1. Plug in the board

Connect the board over USB. Windows takes a few seconds to recognize it the first time.

If the board does not show up later in the port list, the USB-serial chip driver is probably missing. See [USB drivers](./Compatible_hardware).

---

## Step 2. Open the configuration window

In the package folder (the one containing `Config`, `firmware` and `tools`), double-click:

```
tools\lv_gui.bat
```

A window with two buttons appears: **Instalar dependencias** (Install dependencies) and **Cargar firmware** (Upload firmware). The interface text is in Spanish.

If Windows blocks the file, shows "Windows protected your PC", or the window closes on its own, see [.bat files do not run](./FAQ_English#bat-files-do-not-run).

---

## Step 3. Install dependencies (once)

1. Click **Instalar dependencias**.
2. Pick your **board** in the list.
3. Click **Instalar dependencias** again to start.

The window downloads and sets up, inside the project folder:

| What | Approximate size |
|---|---|
| arduino-cli (pinned version 1.3.1, hash-verified) | 35 MB |
| ESP32 board support (if you picked an ESP32) | ~1 GB |
| Arduino AVR board support (if you picked UNO, Nano or MEGA) | ~200 MB |
| Libraries: Adafruit NeoPixel, ESP32Servo or Servo, LiquidCrystal I2C | a few MB |

It takes **5 to 15 minutes** for ESP32 and much less for AVR. The progress bar and log update live. When it finishes it says the environment is ready for your board.

**Ver estado** (Check status) shows what is missing without downloading anything. Use it if you are not sure whether you already installed.

Each family is installed once: if you later want to use a UNO as well as an ESP32, repeat this step choosing the UNO. The ESP32 install is untouched.

---

## Step 4. Upload the firmware

1. In the main window click **Cargar firmware**.
2. Pick your **board**. If your board has an ESP-NOW variant, pick the one that says "+ ESP-NOW" only if you will use the radio (see [ESP-NOW](./ESP-NOW-English)).
3. Pick the **port**. If it does not show up, click **Actualizar** (Refresh).
4. Click **Cargar firmware**.

The program compiles and uploads the firmware. It takes from 30 seconds to a couple of minutes, depending on the board and whether it is the first compile. When it finishes, the window sends a PING to the board and confirms it answered.

**How do I know which port is mine?** On Windows it shows as `COM3`, `COM4`, etc. If there are several, unplug the board, click **Actualizar** and see which one disappears.

**Close beforehand** any program that may have the port open: Arduino IDE, serial monitors, and running LabVIEW VIs.

Uploading the firmware is safe to repeat. There is nothing to erase first.

---

## Step 5. Test the board

Double-click:

```
tools\lv_probe_gui.bat
```

This is a separate window that tells you in about 30 seconds whether **the problem is the firmware or the VI**.

1. Pick the **port** (use **Actualizar** if it does not appear).
2. Check the test pins: **digital**, **analog** and **PWM**. They default to ESP32 values (4, 34 and 13). With an Arduino UNO change them to its own (4, 14 and 9; analog A0 is pin 14). See the pin table in [Compatible Hardware](./Compatible_hardware).
3. **Segunda placa** (Second board) is optional and only used to test ESP-NOW between two boards.
4. Click **Probar** (Test).

The window sends every command of the [protocol](./LabVIEW-ESP32-Communication) and checks the replies. If everything went well, it says so at the end. It also asks you to look at physical things, because a program cannot verify those: that an LED at half power looks half-lit, that the NeoPixels go through red, green and blue, that the DAC measures about 2.6 V.

Result that is **not an error**:

- On an Arduino UNO, Nano, MEGA or ESP32-S3 the **DAC command answers `XX`** and the test counts it as correct: those boards have no DAC.

If **Probar** fails, the most useful thing is to copy the log and share it when asking for help (see the [FAQ](./FAQ_English)).

---

## Step 6. Use the board from LabVIEW

1. Open a package example (for instance `Digital I_O.vi`).
2. In the **VISA resource** control, pick your board's port.
3. Run the VI.

Always use the VISA resource dropdown, not a hand-typed COM name: Windows can change the number when you replug the USB.

The examples are explained in [Examples](./Examples) and each VI in [Available Functions](./Available_Functions).

---

## Optional: open the window from LabVIEW

If you prefer to stay in LabVIEW, you can launch the same window with your own VI that calls `System Exec.vi`:

- **command line**: the full path to `tools\lv_gui.bat` **in quotes** (the path usually has spaces).
- **wait until completion**: `FALSE`, so the VI does not sit waiting.
- **working directory**: leave it **unwired**. An empty string causes error 267.

For the test window, the same with `tools\lv_probe_gui.bat`.

---

## Optional: use the console

The graphical interface is just one face of the same functions; the console does the same and is handy for automating or diagnosing. From the package root folder:

```
Config\python\python.exe tools\lv_setup.py doctor --board esp32_wrover
Config\python\python.exe tools\lv_setup.py boards
Config\python\python.exe tools\lv_setup.py ports
Config\python\python.exe tools\lv_setup.py deps  --board esp32_wrover
Config\python\python.exe tools\lv_setup.py flash --board esp32_wrover --port COM5
Config\python\python.exe tools\lv_probe.py --port COM5
```

`boards` lists the valid names for `--board`. Students do not need any of this.

---

## Troubleshooting

Full causes and fixes are in the [FAQ](./FAQ_English). The most common:

| Symptom | What to do |
|---|---|
| The `.bat` does not open or closes immediately | [.bat files do not run](./FAQ_English#bat-files-do-not-run) |
| No port shows up | Data cable, another USB port, CH340 or CP2102 driver |
| "Upload failed" / "Failed to connect" | Close programs using the port, change cable, and on some ESP32 boards hold **BOOT** when the upload starts |
| "arduino-cli missing" or "core missing" | Run **Instalar dependencias** and let it finish |
| Uploads fine but the board does not respond | Replug the USB and run **Probar** |
| A VI takes several seconds to respond | Almost always the VISA Read **byte count**. See the [FAQ](./FAQ_English#a-vi-takes-several-seconds-to-respond) |

---

Next step: [Examples](./Examples).
