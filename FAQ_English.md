# Frequently Asked Questions (FAQ)

[Español](./FAQ)

This section answers the most common questions about the LV_ESP32 framework.

---

## General

### What is LV_ESP32?

LV_ESP32 is an educational framework that connects LabVIEW with Arduino and ESP32 boards over a serial port. It gives you virtual instrumentation — digital pins, PWM, ADC, DAC, servos, NeoPixels, I2C LCD and ESP-NOW wireless communication — without programming the board directly.

### What user level is it designed for?

- Engineering students learning virtual instrumentation
- People with basic LabVIEW knowledge
- Users who want to prototype quickly without writing C++

### Is it free?

Yes, under the MIT license: free to use, modify and distribute.

### What changed in this version?

The big change is how the firmware is uploaded:

- **esptool is gone.** It now uses **arduino-cli**, Arduino's official tool, embedded in the project.
- **Real multi-board support.** The same protocol runs on ESP32 and on Arduino AVR (UNO, Nano, Mega) thanks to a hardware abstraction layer (`lv_hal.h`).
- **ESP-NOW.** Wireless communication between boards, as new commands over the same USB port.
- **Everything from a graphical interface.** You never need to open a terminal or PowerShell.

**The communication protocol did not change.** VIs from previous versions keep working unmodified.

---

## Hardware

### Which boards are compatible?

**Tested with the current firmware:**

| Board | Notes |
|---|---|
| ESP32-WROVER | Everything works. Main board for the demos. |
| Arduino UNO R3 | No DAC. |

**Available in the catalog (configured, not yet verified on hardware):**

| Board | Notes |
|---|---|
| ESP32 Dev Module (WROOM) | Base board of the catalog. Worked fully with firmware v2. |
| Arduino Nano | No DAC. Old bootloader. |
| ESP32-S3 DevKit | No DAC. |
| Arduino Nano ESP32 | Official Arduino board. No DAC. NeoPixel on a different pin. |
| Arduino MEGA 2560 | No DAC. |
| "+ ESP-NOW" variants | ESP32 and Nano ESP32, with the radio enabled. |

**Not currently supported:** ESP32-C3 and ESP32-C6 (RISC-V architecture, not in the catalog), and STM32 (the code exists but has not been tested on hardware).

### What does "no DAC" mean?

That board has no real digital-to-analog converter. The DAC command answers an error (`XX`) instead of an invented value, and the rest of the functions work normally. Only the classic ESP32 (WROOM/WROVER) has a real DAC, on GPIO26.

### Are the pins the same on every board?

No, which is why the firmware resolves them itself:

| | ESP32 | Arduino UNO | Nano ESP32 |
|---|---|---|---|
| NeoPixel | GPIO25 | pin 6 | D2 |
| Test digital | GPIO4 | pin 4 | D4 |
| Analog | GPIO34 | A0 (=14) | A0 |
| PWM | GPIO13 | pin 9 | D9 |
| DAC | GPIO26 | none | none |

### Why does an Arduino UNO's ADC give the same values as an ESP32?

Because the firmware normalizes. The UNO's ADC is 10-bit (0–1023) and the ESP32's is 12-bit (0–4095); the firmware scales the UNO's so **every** board returns 0–4095. A panel calibrated for ESP32 shows the same connected to a UNO, without touching a single VI.

### What USB cable do I need?

A **data cable**, not charge-only. If you can transfer files between your phone and the PC with that cable, it works. Cheap charge-only cables only carry power and cannot program a board.

### Do I need to install drivers?

Usually not: Windows 10/11 installs them on its own. If the board does not appear in the port list:

- **CH340**: for boards with a CH340G/CH340C chip — [download](https://sparks.gogo.co.nz/ch340.html)
- **CP2102**: for boards with a CP2102 chip — [download](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

### Can I use another ESP32 board (ESP32-CAM, M5Stack, TTGO…)?

Maybe, but it is not validated. If the board uses the same `esp32:esp32` support you already installed, you only need to add an entry to the board catalog (see [How do I add a new board?](#how-do-i-add-a-new-board)); the firmware and the VIs do not change. Boards with their own peripherals may share pins with firmware functions.

ESP32-C3 and ESP32-C6 boards use a different architecture (RISC-V) and are not in the catalog.

---

## Software

### What LabVIEW version do I need?

**Minimum:** LabVIEW 2025 Q1. **Recommended:** the latest.

LabVIEW Community Edition has not been thoroughly tested (limitations with VI Package Manager).

### Do I need to install Arduino IDE or Python?

**No.** The project ships its own portable Python and downloads its own arduino-cli. Nothing is installed in your Windows profile: everything stays inside the project folder.

If you already have an arduino-cli installed on the system, **the project deliberately does not use it** — that way the version stays pinned and the folder stays portable.

### Do I need Arduino or C++ knowledge?

No. Everything is handled from LabVIEW with graphical VIs.

### How do I upload the firmware?

Double-click `tools\lv_gui.bat` (you can also launch it from your own VI, see [Hardware Configuration](./Hardware_Configuration#optional-open-the-window-from-labview)). A window opens with two options:

1. **Instalar dependencias** (Install dependencies) — done once, needs internet. Downloads arduino-cli and your board's support.
2. **Cargar firmware** (Upload firmware) — you pick the board and port, and click the button.

There is a second, separate window, `tools\lv_probe_gui.bat` (**Probar tarjeta**, Test board), that sends every protocol command to the board and checks the replies. It tells you in 30 seconds whether a problem is in the firmware or in the VI.

### How long does the first installation take?

5 to 15 minutes. ESP32 support weighs about 1 GB. Arduino AVR is much faster. You only do it once.

### Can I modify the firmware?

Yes, it is open source. Keep in mind that modifying it can break compatibility with the VIs, and it is a good idea to keep a backup of the original.

### How do I update the firmware?

Repeat **Cargar firmware** (`tools\lv_gui.bat`). The new firmware overwrites the old one; there is nothing to erase first.

### What do I do when I change board?

1. If it is the first time you use that **family** (for example a UNO after only using ESP32), run **Instalar dependencias** choosing the new board.
2. Run **Cargar firmware** choosing the new board and port.
3. In LabVIEW, pick the new port in the VISA resource. The VIs are the same.
4. Check the **pins**: they differ on each board (see [Compatible Hardware](./Compatible_hardware)).

### How do I know which firmware my board has?

With the identity command `0xEF`, which exists in every variant. It answers something like `LV,ESP32,2.1.0,-`: variant, firmware version and MAC (if it has a radio). If it does not answer in that format, the board does not have this firmware or it needs to be uploaded again.

### Do I need internet to use it?

Only the first time, for **Instalar dependencias**. After that, uploading the firmware and using the VIs works offline.

---

## Package installation

### I can't find LV_ESP32 in VIPM

1. **Check your internet connection**: online installation needs it.
2. **Update VIPM** to the latest version.
3. **Local installation**: download the `.vip` from GitHub and install it with *File → Open Package File(s)*.
4. **Check your LabVIEW version**: it must be 2025 Q1 or later.

### The installation stops or fails

Common causes:

- An antivirus is blocking the installation
- Insufficient permissions: open VIPM **as administrator**
- LabVIEW open during installation: close it
- Low disk space

### I installed the package but the configuration window cannot find the sketch

The `Config`, `firmware` and `tools` folders must end up **together, in the same folder**. **Ver estado** (in **Instalar dependencias**) must say it found the sketch; if it says it is missing, the installation is incomplete: reinstall the package.

---

## .bat files do not run

`.bat` files **are native to Windows** — they run with `cmd.exe`, which ships with every version. If one does not run, the cause is one of these:

### 1. Windows blocked the file (the most common cause)

If you downloaded the project as a ZIP, Windows marks every extracted file as "from an external source" and blocks it from running.

**Fix:** right-click the `.zip` file **before extracting** → Properties → check **Unblock** → OK → extract again.

If you already extracted it: right-click each `.bat` → Properties → **Unblock**.

### 2. SmartScreen shows "Windows protected your PC"

Click **More info** → **Run anyway**. This is normal for unsigned scripts.

### 3. The project is in OneDrive and the files are "online-only"

If the folder is synced with OneDrive, some files may exist only as a placeholder and not on disk. They show a cloud icon.

**Fix:** right-click the project folder → **Always keep on this device**. Wait for the download to finish.

### 4. Antivirus blocked it

Some antivirus programs block `.bat` files that launch Python. Add the project folder to the exclusions.

### 5. The window opens and closes immediately

It means the `.bat` did run but failed inside. To see the error, open the `tools` folder, hold **Shift + right-click** on an empty spot → **Open PowerShell window here**, and type the file name. The message will stay on screen.

The most frequent cause here is a missing `Config\python` folder (the project was copied incompletely).

### 6. The path has spaces

If you call the `.bat` from LabVIEW, the path **must be in quotes**:

```
"C:\path\to\project\tools\lv_gui.bat"
```

---

## The firmware does not install

### "arduino-cli missing" or "core missing"

You have not run **Instalar dependencias**, or it failed halfway. Open it and let it finish. It needs internet.

### The download fails or stops halfway

Check your connection. If you are on an institutional network with a proxy or firewall, it may be blocking GitHub — try another network.

### "Upload failed" / "Failed to connect"

1. **Close everything that may have the port open**: Arduino IDE, serial monitors, and any LabVIEW VI that opened the connection.
2. **Try another cable** — a data one.
3. On some ESP32 boards you must **hold the BOOT button** as the upload starts.
4. **Try another USB port**, preferably one directly on the PC and not on an unpowered hub.

### "Access is denied" or "the port is busy"

Another program has the port. Close Arduino IDE, serial monitors and any running VIs.

### The firmware uploads but the board does not answer PING

Unplug and replug the USB and test again with **Probar tarjeta**. If it still does not respond, upload the firmware again.

### Compilation fails with "not installed" or "3rd party"

That board's support is missing. Open **Instalar dependencias** and select the correct board.

---

## Usage and functionality

### How does the protocol work?

A command byte, its parameters, and always a two-byte reply:

```
LabVIEW  ── VISA serial ──>  0x01 [pin][value]  ──>  board
LabVIEW  <──────────────     'A' 'A'            <──
```

`AA` means it went well; `XX` means an error or that the board cannot do it. The only exceptions are digital read (returns `A` plus the value) and analog read (returns the number as text).

It is open and only two bytes: any language that opens a serial port can speak it. This project's tests are written in Python. Full detail in [Communication](./LabVIEW-ESP32-Communication).

### What is ESP-NOW and how do I use it?

Direct communication between ESP32 boards with no router, no WiFi and no IPs to configure. It is enabled by uploading a firmware variant marked **"+ ESP-NOW"** in the board selector.

The commands are part of the same USB protocol: send to a MAC, receive without blocking, and set the channel. To transmit to all boards at once use the broadcast MAC `FF:FF:FF:FF:FF:FF`. Full guide in [ESP-NOW](./ESP-NOW-English).

**Watch out:** with the radio on, the ESP32's ADC2 pins (GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26, 27) cannot be read. The firmware returns `-1` instead of an invented number. Use ADC1 pins (GPIO 32 to 39) when working with ESP-NOW.

### What about WiFi/MQTT?

They are not in this version. Wireless communication is handled with ESP-NOW, which is simpler, needs no network infrastructure and is enough for the educational use case.

### Can I control several boards from a single VI?

Yes:

1. Open a separate connection for each board, each on its own COM port
2. Keep the references separate
3. Close each connection when you finish

### What is the maximum speed?

The baud rate is **115200**. In practice you reach **100 to 500 Hz** of reading rate, limited by the USB round trip and LabVIEW, not by the board.

For temperature, light, pressure or position it is plenty. For audio or vibration it is not — there you need to process locally on the board.

### Can I read several sensors at once?

Reads are **sequential**, not simultaneous: the board processes one command at a time. Use a loop in LabVIEW and keep in mind the total speed is shared among the sensors.

### Do NeoPixels work on any pin?

The pin is predefined per board (GPIO25 on ESP32, pin 6 on AVR) and can be changed at build time, without editing the code, with a flag in the board catalog.

The firmware supports up to **16 pixels** in a chain. If your strip has fewer, nothing happens: the extra indexes simply do not light.

---

## Common problems

### A VI takes several seconds to respond

Almost always it is the **VISA Read waiting for more bytes than the board is going to send**, until the session timeout expires.

Check the **byte count** terminal of the VISA Read: for almost every command it must be exactly **2**. If it says something else, the Read keeps waiting for bytes that never arrive.

If the delay also affects the Stop button of a While Loop, that is nearly conclusive proof: the blocked call prevents the loop from checking the stop condition.

**Elimination test:** run **Probar tarjeta**. If everything responds quickly there, the firmware is fine and the problem is in the VI.

### "Timeout error" when running a VI

1. **Wrong COM port** — check which one it is in the port list
2. **Firmware not uploaded** — upload it and verify with Probar tarjeta
3. **Charge-only USB cable** — try another
4. **Another program using the port** — close Arduino IDE and serial monitors
5. **Timeout too short** — 1000 ms minimum recommended

### The COM port changed number

Windows reassigns the number when you replug the USB, especially with CH340 and CP2102 chips.

Always use the **VISA resource dropdown** on the front panel, never a hand-typed COM. If the dropdown does not show the board, click **Refresh** inside the same dropdown.

### LabVIEW no longer sees the board after unplugging the USB while running

NI-VISA caches the resource list and the entry is left orphaned. In order:

1. **Refresh** inside the VISA resource dropdown in the VI
2. Unplug and replug the USB, wait 3 seconds, Refresh again
3. **Close LabVIEW completely and open it again** — this frees the stuck VISA session
4. In NI MAX: select *Devices and Interfaces* and press **F5**
5. Device Manager → *Ports (COM & LPT)* → right-click the port → **Disable device**, wait 2 seconds, **Enable device**

### Error 267 when opening the configuration interface from LabVIEW

It happens in `System Exec.vi` when the **working directory** terminal is wired to an **empty** string. Windows treats the empty string as an invalid directory, not as "unspecified".

**Fix:** leave that terminal **completely unwired**, or wire it to the project root folder (no quotes and no trailing slash).

### The Arduino UNO or Nano resets on its own or acts strangely

The UNO and Nano have only 2 KB of RAM. Check the **Cargar firmware** log for the line `Global variables use … bytes (…%) of dynamic memory`. If it goes above **75 %**, the board is tight and may reset. It usually happens when libraries or variables were added to the sketch.

### ADC values are noisy or unstable

1. Filter in LabVIEW (moving average)
2. A 0.1 µF capacitor between the ADC pin and GND
3. Avoid long wires: they act as antennas
4. Do not power sensors from the board's pins; use a stable supply
5. The ESP32 ADC is **not linear near zero** — calibrate it with two known points if you need accuracy

### The ADC always returns -1

You are reading an ADC2 pin with the ESP-NOW radio on. Switch to an ADC1 pin (GPIO 32 to 39).

### The servo moves erratically

1. **Insufficient power** — do not power the servo from the board; use an external 5 V supply with a common GND
2. **Angle out of range** — it must be between 0 and 210°
3. **Commands too close together** — add a small delay between positions

### The I2C LCD shows nothing

1. Check the I2C address (usually 0x27 or 0x3F)
2. Check SDA and SCL
3. Adjust the contrast potentiometer
4. Check that the backlight turns on

### The NeoPixel lights but always white

Some modules sold as WS2812B have a fourth white channel (SK6812-type) and expect 4 bytes per pixel instead of 3. The resulting offset makes everything look white regardless of the color sent.

Before touching anything, confirm how many LEDs are **actually soldered** on the strip: if you send color to 10 pixels and only 3 light up, probably only 3 chips are mounted — the chain is physically cut where one is missing, because each chip retransmits the signal to the next.

---

## Development and contributions

### How do I add a new board?

About five lines in the board catalog (`BOARDS` in `tools/lv_core.py`): name, FQBN, core, libraries and build flags. You do not need to touch the firmware or the VIs.

### How do I add a new function?

A new `case` in the firmware with a free command code, and the LabVIEW VI that calls it. The rest of the protocol is untouched.

### How do I report a bug?

1. **GitHub Issues**: [create an issue](../../issues)
2. **Email**: pablo.lopezmazariegos@galileo.edu

Include LabVIEW version, board model, steps to reproduce and screenshots if possible. If you can, attach the output of **Probar tarjeta**: it immediately tells you whether the problem is in the firmware or the VI.

### Can I contribute?

Yes. New functions, bug fixes, documentation, examples and translations are welcome. Write to pablo.lopezmazariegos@galileo.edu to coordinate.

---

## Support

### Where can I get help?

**Universidad Galileo students:** ask your instructor first. Email: pablo.lopezmazariegos@galileo.edu

**Other users:** email or GitHub Issues. Check this FAQ and the documentation first.

---

## Additional resources

### Where can I find more examples?

- [Examples section](./Examples)
- The package's `Examples` folder, with VIs ready to open

### Is there a user community?

For now the project is in an educational phase within Universidad Galileo. There are plans to open a broader community in the future.

### Are there video tutorials?

There are no official video tutorials yet; they are planned for future versions.

### Can I use it in commercial projects?

Yes, the MIT license allows it. Keep credit to the original authors. The project is provided "as is", without warranties.

---

**Did not find your answer?**  
Email: pablo.lopezmazariegos@galileo.edu
