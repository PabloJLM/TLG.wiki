# CamiLab, visual block editor

[Español](./CamiLab)

The name **CamiLab** is provisional. It is a visual editor in Python, with the LabVIEW idea, to build instruments that talk to the board without writing code. It is opened with `scripts\CamiLab.bat` (see [Desktop tools](./Tools)).

## What an instrument is

Each instrument has two views, switched with the **Panel and Diagram** button.

- **Front panel.** What the user of the instrument sees. It has controls (knobs, sliders, switches) and indicators (numbers, LEDs, gauges, bars and charts) in a grid that can be rearranged. There are also controls and indicators for numeric, boolean and text arrays. The numeric control and display choose their representation in the properties, Double, Integer (I32) or Byte (U8). Integer rounds and byte clamps from 0 to 255.
- **Block diagram.** The logic. Blocks are dragged from the palette and wired terminal to terminal. When the mouse is over a block or a terminal, the contextual help explains what it does.

An instrument is saved in a `.cami` file. It is run with **Run** and stopped with **Abort**. The **Protocol monitor** shows the commands sent in hexadecimal and the board answers, which helps to understand what each block sends.

## Blocks

The palette has 77 items grouped by category.

| Category | Contents |
|---|---|
| **LV_ESP32** | Open and Close port, digital write and read, analog read, analog write (DAC), DAC generator and stop, PWM, servo, NeoPixel (whole strip or one pixel), NeoPixel pin, DAC generator status and LCD |
| **Diagnostics** | Ping, with response time, and board identity |
| **WiFi and FTP** | Save WiFi, connect, disconnect, status, save FTP user and turn on the FTP with the SD. ONLINE firmware only |
| **Numeric** | Constant, add, subtract, multiply, divide, absolute value, square root, round, random, scale (m·x + b) and map range |
| **Comparison** | Greater, less, greater or equal, less or equal, equal, not equal, in range and select |
| **Boolean** | Constant, AND, OR, XOR and NOT |
| **Arrays** | Size, index, mean, maximum, minimum and append |
| **Time** | Wait (ms) and elapsed time |
| **Text** | Constant, number to text and concatenate |
| **File** | Write CSV |
| **Structures** | While Loop, For Loop and Case, with shift registers and tunnels |

The board blocks are connected with the **session** wire, which comes out of Open port. That wire also sets the order in which commands run. Wires change color depending on the data type.

The Open port block accepts a serial port, the **SIM** option to use the simulated board, or the port defined in the project.

## Examples

Under **File, Examples** there are 9 instruments ready to open and run. Each one includes a note with the connections it needs.

| Example | What it shows |
|---|---|
| Read voltage (AI) | Read an analog input and show the voltage |
| Turn on an LED (DO) | A digital output controlled from the panel |
| Threshold alarm | Compare a reading with a limit and warn |
| LM35 thermometer (scale) | Convert voltage to temperature with the scale block |
| Filter with shift register | An exponential filter that keeps the previous value in a shift register |
| DAC sweep and curve (For) | A For Loop that sweeps the output and plots the curve |
| CSV data logger | Save readings to a file |
| Manual and automatic (Case) | A Case structure that switches mode |
| NeoPixel color | Pick a color on the panel and send it to the strip |

The 9 were tested on the simulator. To use them with a real board, choose the port in the Open port block.

## Projects

A project is a `.camp` file that groups several instruments. It stores the name, the board and the port, a list of `.cami` instruments and notes. The **Test connection** button reads the board and shows its Vref and the pins of each channel.

## Options

- **Theme** light, dark or custom, in the View menu.
- **Language** Spanish or English, in the Tools menu.
- **Associate .cami and .camp files** makes CamiLab open when one of those files is opened.
- The **Tools** menu opens the Hub and the Flasher.

## Limits

- CamiLab runs the diagram on the computer and sends one serial command per board block. The speed depends on the serial port, like in the Hub, and it is not suitable for fast signals.
- The WiFi and FTP blocks have only been tested against the simulator, which imitates the ONLINE firmware with made-up values. The WiFi password stays written in the instrument file.
- It has only been verified with the ESP32 Wrover. See [Desktop tools](./Tools).
