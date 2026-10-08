# Examples

[Español](./Ejemplos)

Useful examples to get familiar with LV_ESP32. Each one gives the file, the goal and what the diagram does. The VIs are in the package's `Examples` folder.

## Before running an example

1. Upload the firmware to your board ([Hardware Configuration](./Hardware_Configuration)).
2. In the **VISA resource** control pick your board's port.
3. **Check the pins**: the examples ship with ESP32 pins. On an Arduino UNO use its own (see the table in [Compatible Hardware](./Compatible_hardware)).
4. End the VI with its **Stop** button, not the abort button: that way `Close_ESP` frees the port.

---

## Basic examples

### 1. Hello World (Blink)

**Goal:** Verify the installation and the communication with the board.

**What it does:** Turns an LED on and off on a digital pin, blinking every 2 s. Adjust the pin to your board (the diagram uses GPIO 12 of an ESP32).

<p align="center">
  <img alt="Hello World (Blink)" src="https://github.com/user-attachments/assets/752231d6-8f2e-4853-9304-a5266697f3d5" />
</p>

### 2. Digital Input Output

**File:** `Examples\Digital I_O.vi`

**Goal:** Read the state of a digital pin and control the output signal on another.

**What it does:** Does a **Digital_Read** and then a **Digital_Write** on the selected pins.

<p align="center">
  <img alt="Digital Input Output" src="https://github.com/user-attachments/assets/2b218999-683e-46a8-aa27-38072f045488" />
</p>

### 3. Analog Input Output

**File:** `Examples\Analog I_O.vi`

**Goal:** Use the **analog_read** and **DAC** functions.

**What it does:** Reads an analog pin, converts the 12-bit reading to 8 bits and writes it to the DAC. **Needs a board with a DAC** (classic ESP32, GPIO 26); on the others the DAC answers an error.

<p align="center">
  <img alt="Analog Input Output" src="https://github.com/user-attachments/assets/0d7948e9-1414-4607-a3da-2f586ab2de2c" />
</p>

### 4. Analog Input to PWM

**File:** `Examples\Analog to PWM.vi`

**Goal:** Use **analog_read** and **PWM_Write** together.

**What it does:** Reads an analog pin (for example a potentiometer), converts 12 bits to 8 bits and controls an LED's brightness with PWM. Works on any board.

<p align="center">
  <img alt="Analog Input to PWM" src="https://github.com/user-attachments/assets/4def1306-3ed2-44f4-b5bb-3decf0b47792" />
</p>

### 5. PWM Output

**File:** `Examples\PWM Output.vi`

**Goal:** Use **PWM_Write** and the conversions in LabVIEW.

**What it does:** Controls the PWM output of a pin and converts the duty cycle from percent to 8 bits.

<p align="center">
  <img alt="PWM Output" src="https://github.com/user-attachments/assets/7a5ac4b9-da01-4cbe-a0c8-42088a87cad5" />
</p>

## Advanced examples

### 1. Analog Logger

**File:** `Examples\Analog Logger.vi`

**Goal:** Read an analog signal and generate a TDMS report.

**What it does:** Reads the analog pin, does several conversions to fill three data channels and, when you press stop, **report_gen** generates the TDMS report.

<p align="center">
  <img alt="Analog Logger" src="https://github.com/user-attachments/assets/7e710a0a-d096-4b07-a67e-c810223110c7" />
</p>

### 2. LCD Control

**File:** `Examples\LCD Control.vi`

**Goal:** Control an LCD and understand I2C communication.

**What it does:** Takes a cluster with: the display's I2C address, column, row and the text to write.

<p align="center">
  <img alt="LCD Control" src="https://github.com/user-attachments/assets/813c22c4-7293-4ac2-aa54-f1733995d68a" />
</p>

### 3. NeoPixel Control

**File:** `Examples\Neopixel Control.vi`

**Goal:** Control a NeoPixel strip's lighting with a Color Box and understand the RGB color space.

**What it does:** Uses **NP_Control** to set the same color on every LED of the strip (up to 16) with a Color Box control. The data pin depends on the board.

<p align="center">
  <img alt="NeoPixel Control" src="https://github.com/user-attachments/assets/34d612cb-b638-40cb-a521-2b0436d954bc" />
</p>

### 4. NeoPixel Select

**File:** `Examples\Neopixel Select.vi`

**Goal:** Use NeoPixel indexes, the Color Box and the RGB color space.

**What it does:** Uses **NPI_Control** to change the color of a single LED by the given index, assigning a color to a specific LED dynamically.

<p align="center">
  <img alt="NeoPixel Select" src="https://github.com/user-attachments/assets/a567a7ac-69bc-4df8-a3b0-ebbf0fcc42f9" />
</p>

### 5. Accelerometer 3D

**File:** `Examples\Accelerometer 3D.vi`

**Goal:** Do several analog reads, use an ADXL335 analog accelerometer and learn to use 3D Picture in LabVIEW.

**What it does:** Reads the three axes one by one, passes the readings to a subVI that processes them and then to another that builds a 3D image.

<p align="center">
  <img alt="Accelerometer 3D" src="https://github.com/user-attachments/assets/e737013d-0394-4c7d-b871-43ab678d7ee3" />
</p>

### 6. Servo Control

**File:** `Examples\Servo Control.vi`

**Goal:** Control a servo motor and learn how pulse timing works.

**What it does:** Takes the pin and the angle (0° to 210°) to move the servo to and updates its position in real time.

<p align="center">
  <img alt="Servo Control" src="https://github.com/user-attachments/assets/e14db0b1-674d-4a26-a4a6-c357cd7ba699" />
</p>

## Developer section

### Sending and receiving bytes over serial

**File:** `Examples\Protocol Debug.vi`

This example shows how to build and send an instruction as bytes over the serial port and how to receive the reply. It is meant for advanced debugging or for developing new VIs that follow the protocol. All commands are in [Communication](./LabVIEW-ESP32-Communication).

Command layout: byte 0 = instruction, byte 1 = pin, byte 2 = value (0 for reads). The reply is 2 bytes.

**Not recommended for inexperienced users: incorrect use can cause errors or unexpected behavior.**

<p align="center">
  <img alt="Protocol Debug" src="https://github.com/user-attachments/assets/3843387c-2dee-4378-a94f-5b8924e31f7e" />
</p>

---

## Other included examples

- `DAC Output.vi`: direct analog output through the DAC (needs a board with a DAC).
- `TDMS Report.vi`: generates and saves a TDMS report.

---

See also: [Available Functions](./Available_Functions) · [FAQ](./FAQ_English)
