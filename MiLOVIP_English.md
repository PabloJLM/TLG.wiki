# MiLOVIP, visual block editor

[Español](./MiLOVIP)

**MiLOVIP** is a visual editor in Python, with the LabVIEW idea, to build instruments that talk to the board without writing code. It is opened with `scripts\MiLOVIP.bat` (see [Desktop tools](./Tools)).

## What an instrument is

Each instrument has two views, switched with the **Panel and Diagram** button.

- **Front panel.** What the user of the instrument sees. It has controls (knobs, sliders, switches) and indicators (numbers, LEDs, gauges, bars and charts) in a grid that can be rearranged. There are also controls and indicators for numeric, boolean and text arrays. The numeric control and display choose their representation in the properties, Double, Integer (I32) or Byte (U8). Integer rounds and byte clamps from 0 to 255.
- **Block diagram.** The logic. Blocks are dragged from the palette and wired terminal to terminal. When the mouse is over a block or a terminal, the contextual help explains what it does.

An instrument is saved in a `.cami` file. It is run with **Run** and stopped with **Abort**. The **Protocol monitor** shows the commands sent in hexadecimal and the board answers, which helps to understand what each block sends.

## Screenshots

The MiLOVIP start screen:

<p align="center"><img alt="MiLOVIP start screen" src="./imgs/herramientas/milovip_inicio.png" /></p>

Every instrument has two views. This is the **front panel** and the **block diagram** of a simple example (Turn on an LED):

<p align="center"><img alt="Front panel" src="./imgs/herramientas/milovip_led_panel.png" /></p>
<p align="center"><img alt="Block diagram" src="./imgs/herramientas/milovip_led_diagrama.png" /></p>

The **2-channel oscilloscope** example running on the simulator, with the Protocol monitor at the bottom:

<p align="center"><img alt="Oscilloscope running" src="./imgs/herramientas/milovip_osciloscopio_ejecutando.png" /></p>

The **Function generator (DAC)**, its panel and its diagram with a While Loop:

<p align="center"><img alt="Generator panel" src="./imgs/herramientas/milovip_generador_panel.png" /></p>
<p align="center"><img alt="Generator diagram" src="./imgs/herramientas/milovip_generador_diagrama.png" /></p>

An example with a **Case** structure (manual and automatic):

<p align="center"><img alt="Diagram with Case" src="./imgs/herramientas/milovip_case_diagrama.png" /></p>

## Blocks

The palette has 77 items grouped by category.

| Category | Contents |
|---|---|
| **TLG** | Open and Close port, digital write and read, analog read, analog write (DAC), DAC generator and stop, PWM, servo, NeoPixel (whole strip or one pixel), NeoPixel pin, DAC generator status and LCD |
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

Under **File, Examples** there are 21 instruments ready to open and run, grouped like the LabVIEW ones. Each one includes a note with the connections it needs.

| Group | Examples |
|---|---|
| Basic | Read voltage, Turn on an LED, Read a digital input, Digital input to digital output, Read analog (counts and voltage), Write analog (DAC), Analog input to analog output, PWM |
| Advanced | Servo control, NeoPixel color, NeoPixel single pixel, Text on I2C LCD, Analog to PWM, Function generator (DAC), Board information, CSV data logger |
| Graphs and structures | 2-channel oscilloscope, DAC sweep to curve, DAC vs ADC curve (XY), Manual and automatic (Case), State machine |

The hardware ones run on the simulator and on the real board (choose the port in the Open port block).

### Graphs

- **Time plot**: draws one value per loop iteration. With the *One trace per array element* option and the **Build array** block it draws several signals together, each in its own color.
- **Array graph**: draws an array (for example the one coming out of a For Loop). Given an array of arrays it draws one trace for each.
- **XY graph**: plots Y against X with two arrays of the same size.

New blocks: Sine, Cosine, Negative, Clamp and Build array.

## Projects

A project is a `.camp` file that groups several instruments. It stores the name, the board and the port, a list of `.cami` instruments and notes. The **Test connection** button reads the board and shows its Vref and the pins of each channel.

## Options

- **Theme** light, dark or custom, in the View menu.
- **Language** Spanish or English, in the Tools menu.
- **Associate .cami and .camp files** makes MiLOVIP open when one of those files is opened.
- The **Tools** menu opens the TLG Instrument Manager and the TLG Firmware Installer.

## Limits

- MiLOVIP runs the diagram on the computer and sends one serial command per board block. The speed depends on the serial port, like in the TLG Instrument Manager, and it is not suitable for fast signals.
- The WiFi and FTP blocks have only been tested against the simulator, which imitates the ONLINE firmware with made-up values. The WiFi password stays written in the instrument file.
- It has only been verified with the ESP32 Wrover. See [Desktop tools](./Tools).
