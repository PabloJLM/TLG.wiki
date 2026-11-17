# Desktop tools

[Español](./Herramientas)

Besides the LabVIEW VIs, the project ships Python tools that talk to the board through the same serial protocol. They flash the firmware, test the board and let you use the board without LabVIEW.

The names **Hub** and **CamiLab** are provisional and may change.

| Tool | What it is for | Opened with |
|---|---|---|
| [Hub](./Hub_English) | Virtual instruments (multimeter, oscilloscope, generator, supply, Bode, digital inputs and outputs, and calibration) | `scripts\Hub.bat` |
| [CamiLab](./CamiLab_English) | Visual block editor with a front panel and a diagram, similar to LabVIEW | `scripts\CamiLab.bat` |
| Flasher | Flashes the firmware to the board | `scripts\Flasher.bat` |
| Probe | Tests the protocol against the board and tells which commands answer | `scripts\Probe.bat` |
| Tester | Window to send single commands and read the answer in hexadecimal | `scripts\Tester.bat` |

## How to open them

**Windows.** Double-click the `.bat` in the table. The project includes its own Python in `Config\python`. The first time, PyQt5 is installed inside the project, which needs internet and is about 60 MB.

**Linux and macOS.** Use `scripts/lv.sh` with the tool name.

```
scripts/lv.sh hub
scripts/lv.sh camilab
scripts/lv.sh flasher
scripts/lv.sh tester
scripts/lv.sh probe
```

The first time it creates an environment in `.venv` with PyQt5 and pyserial. It needs `python3` and `python3-venv`.

## Language and simulator

- Hub and CamiLab come in Spanish and English. The language is changed from the window itself.
- The Hub accepts `--port COM5` to connect directly, `--sim` to use the simulator, `--lang en` for the language and `--tool dmm` to open an instrument on connect.
- The **simulator** is a virtual board that answers the same protocol. It is useful to try the instruments and the CamiLab examples without a board. In the Hub it shows up in the port list as Simulator. A measurement made on the simulator proves nothing about the real board.

## Flasher

`Flasher.bat` opens a window with two buttons.

- **Flash firmware** is the one used in [Hardware Configuration](./Hardware_Configuration). Choose the board and the port, and it flashes the firmware with esptool, dfu-util or avrdude depending on the board. When it ends it sends a ping.
- **WiFi and FTP** only works with the ONLINE firmware. It stores the WiFi network on the board, connects it and turns on the FTP server so the SD card can be seen from the computer.

## Probe and Tester

- **Probe** runs a sequence of tests against the board. It checks the identity, rejects channels that do not exist, tests outputs, readings and NeoPixel, and marks each command as passed or failed.
- **Tester** sends one command at a time. There is one field per parameter, a history with the arrow keys and the answer in hexadecimal and text. With the ONLINE firmware it adds buttons for WiFi and FTP.

They help tell whether a problem comes from the board or from the LabVIEW VI.

## Status and limits

These tools are recent.

- They have only been verified with one real board, the **ESP32 Wrover**. The other boards have firmware and pins defined, but no hardware tests.
- The limits shown in the Hub come from the design and are not characterized. They are 100 to 500 analog readings per second in total, an oscilloscope useful up to about 20 to 30 Hz and a Bode up to about 20 Hz. The link is USB serial, there is no streaming.
- The hardware DAC generator only exists on the ESP32 Wrover, and its rate of 20 000 samples per second is declared and not measured.
- Communication is serial only. WiFi, FTP and SD exist as ONLINE firmware commands and are handled from the Flasher and the Tester. CamiLab has blocks for WiFi, FTP, diagnostics and ping. The Hub does not use them.
