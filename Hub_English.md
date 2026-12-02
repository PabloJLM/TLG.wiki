# TLG Instrument Manager

[Español](./Hub)

**TLG Instrument Manager** is a Python window that turns a board running the TLG firmware into a set of virtual instruments, with no LabVIEW needed. It is opened with `scripts\Hub.bat` (see [Desktop tools](./Tools)).

## Connect

1. Connect the board over USB.
2. In the TLG Instrument Manager window choose the **port** and press **Connect**. The board resets when the port opens and takes about 2 s.
3. The TLG Instrument Manager reads the board identity (command `EF`) and shows the board, the variant, the version and the Vref.
4. Open an instrument. Each instrument is enabled only if the board has what it needs. For example, the generator needs an analog output or a PWM, and the Bode needs one output and two analog inputs.

With no board, choose **Simulator** in the port list.

Several instruments can be open at once. Sampling is shared between them.

## Instruments

| Instrument | What it does |
|---|---|
| **DMM** | Single-probe multimeter on an analog input. It measures voltage as the average of N samples, resistance with a divider and a reference resistor, and continuity with a beep when the resistance drops below a threshold. The Null button subtracts the current reading |
| **Scope** | 2-channel oscilloscope with immediate or edge trigger, AC coupling and probe factor. It is meant for signals up to about 20 to 30 Hz |
| **FGEN** | Function generator on the DAC or a PWM with sine, triangle, square and sawtooth, and a frequency sweep mode. It can send the wave point by point from the PC, or let the board generate it by itself with the firmware generator, which only exists on the ESP32 Wrover |
| **PWM** | Up to three PWM outputs with a duty cycle from 0 to 100 %, in 8-bit steps. The frequency is set by the firmware and is not measured here |
| **VPS** | Variable supply with two fixed-voltage outputs, through the DAC or an 8-bit PWM. The PWM needs an RC filter |
| **Bode** | Frequency response of a circuit. At each frequency it generates a sine and compares input and output to get magnitude and phase. The limit is about 20 Hz, so large RC values are recommended |
| **DigIn** | Reads the digital inputs and shows them in binary, decimal and hexadecimal |
| **DigOut** | Writes the digital outputs with switches in Manual mode or with patterns, binary ramp, alternating 1010 and 0101, and walking a 1 |

## Screenshots

Screenshots of the TLG Instrument Manager connected to the simulator.

The main window, with the port, the board identity and the instruments.

<p align="center"><img alt="TLG Instrument Manager main window" src="./imgs/herramientas/hub_principal.png" /></p>

**DMM**, multimeter.

<p align="center"><img alt="DMM" src="./imgs/herramientas/hub_dmm.png" /></p>

**Scope**, 2-channel oscilloscope.

<p align="center"><img alt="Scope" src="./imgs/herramientas/hub_scope.png" /></p>

**FGEN**, function generator.

<p align="center"><img alt="FGEN" src="./imgs/herramientas/hub_fgen.png" /></p>

**VPS**, variable supply.

<p align="center"><img alt="VPS" src="./imgs/herramientas/hub_vps.png" /></p>

**PWM**, PWM outputs.

<p align="center"><img alt="PWM" src="./imgs/herramientas/hub_pwm.png" /></p>

**Bode**, frequency response.

<p align="center"><img alt="Bode" src="./imgs/herramientas/hub_bode.png" /></p>

**DigIn**, digital inputs.

<p align="center"><img alt="DigIn" src="./imgs/herramientas/hub_digin.png" /></p>

**DigOut**, digital outputs.

<p align="center"><img alt="DigOut" src="./imgs/herramientas/hub_digout.png" /></p>

## Calibration

The board returns ADC counts (0 to 4095, or 0 to 1023 on Uno and Nano), and the TLG Instrument Manager converts them to volts with the Vref of the board. There are three calibration windows to improve accuracy.

| Window | What it calibrates |
|---|---|
| **Cal** | The real Vref of the board, the real Rref of the ohmmeter, and the gain and offset of an AI channel with two points measured with a multimeter |
| **CalΩ** | The ohmmeter, with known resistors |
| **CalV** | The real factor of the input divider of a channel. Check the divider with a multimeter before using it, because a badly built divider can damage the board |

The calibration is stored per board in the `.cal_mod.json` file in the user folder. It only applies to TLG Instrument Manager readings and does not change the firmware.

The three calibration windows:

<p align="center"><img alt="cal" src="./imgs/herramientas/hub_cal.png" /></p>
<p align="center"><img alt="calohm" src="./imgs/herramientas/hub_calohm.png" /></p>
<p align="center"><img alt="caldiv" src="./imgs/herramientas/hub_caldiv.png" /></p>

## Inputs and conditioning schematics

Analog inputs accept 0 V to Vref, which is 3.3 V on ESP32 and Nucleo and 5 V on Uno and Nano. Never apply more voltage or negative voltages, use a divider or conditioning. In `docs\ltspice` there are LTspice schematics for 3.3 V and 5 V of a DC voltmeter, an ohmmeter, a PWM DAC with RC filter and a Bode analyzer.

## Limits

- Sampling goes over USB serial and reaches a few hundred samples per second, shared between the open instruments.
- The performance numbers are design estimates and are not characterized yet. They are not a specification.
- It has only been verified with the ESP32 Wrover. See [Desktop tools](./Tools).
