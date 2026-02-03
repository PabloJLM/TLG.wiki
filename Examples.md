# Examples

This section shows some useful examples to get familiar with using **LV_ESP32**.  
Each example includes code and a brief explanation of what it does.

---

## Basic Examples

### 1. Hello World (Blink)

Example to turn an LED on and off on GPIO 12 of an ESP32 board.

**Objective**: Verify installation and communication with the board.

**Code**: Blinks every 2s.

<p align="center">
  <img width="545" height="338" alt="Blink in LabVIEW" src="https://github.com/user-attachments/assets/752231d6-8f2e-4853-9304-a5266697f3d5" />
</p>

---

### 2. Digital Input Output

Example to use the digital input and output functions in LV_ESP32.

**Objective**: Allow reading the state of a digital pin and controlling the output signal on another digital pin.

**Code**: Performs a **Digital Read** and then a **Digital Write** on the selected pins.

<p align="center">
 <img width="739" height="362" alt="image" src="https://github.com/user-attachments/assets/2b218999-683e-46a8-aa27-38072f045488" />
</p>

---

### 3. Analog Input Output

Example to use the analog acquisition and generation functions in LV_ESP32.

**Objective**: Use Analog Read and DAC (Analog Write) functions.

**Code**: Performs an **Analog Read** on the selected pin, then converts the 12-bit reading to 8 bits for DAC output (Analog Write).

<p align="center">
 <img width="1044" height="281" alt="image" src="https://github.com/user-attachments/assets/0d7948e9-1414-4607-a3da-2f586ab2de2c" />
</p>

---

### 4. Analog Input to PWM

Example to use the analog acquisition function and PWM control in LV_ESP32.

**Objective**: Use Analog Read and PWM Write functions.

**Code**: Performs an **Analog Read** on the selected pin, then converts the 12-bit reading to 8 bits for PWM output.

<p align="center">
<img width="826" height="322" alt="image" src="https://github.com/user-attachments/assets/4def1306-3ed2-44f4-b5bb-3decf0b47792" />
</p>

---

### 5. PWM Output

Example to use the PWM control function according to duty cycle in LV_ESP32.

**Objective**: Use the PWM Write function and conversions in **LabVIEW**.

**Code**: Controls PWM output on the selected pin, converts the **Duty cycle** from percentage to 8 bits.

<p align="center">
 <img width="913" height="273" alt="image" src="https://github.com/user-attachments/assets/7a5ac4b9-da01-4cbe-a0c8-42088a87cad5" />
</p>

---

## Advanced Examples

### 1. Analog Logger

Example to acquire an analog signal and generate a report using a custom VI that saves data in TDMS format in LV_ESP32.

**Objective**: Use analog reading and TDMS report creation.

**Code**: Performs analog reading of the selected pin, performs different conversions to complete the 3 data channels. After iterating, press stop so the **Report Gen** VI generates the TDMS report.

<p align="center">
 <img width="1020" height="552" alt="image" src="https://github.com/user-attachments/assets/7e710a0a-d096-4b07-a67e-c810223110c7" />
</p>

---

### 2. LCD Control

Example to control an LCD display with **I2C** protocol.

**Objective**: Use the LCD display controller to understand the use of the I2C communication protocol.

**Code**: Expects a cluster containing:
* I2C address of the display
* Starting column
* Starting row
* Text to write

<p align="center">
 <img width="715" height="295" alt="image" src="https://github.com/user-attachments/assets/813c22c4-7293-4ac2-aa54-f1733995d68a" />
</p>

---

### 3. Neopixel Control

Example to control the illumination of three Neopixel LEDs using a Color Box in LV_ESP32.

**Objective**: Use the Color Box control in LabVIEW and understand the RGB color space.

**Code**: Using the NeoPixels VI, controls 3 LEDs located on pin 25, uses a color box type controller.

<p align="center">
<img width="471" height="207" alt="image" src="https://github.com/user-attachments/assets/34d612cb-b638-40cb-a521-2b0436d954bc" />
</p>

---

### 4. Neopixel Select

Example to control one of three Neopixel LEDs using a Color Box and LED selector in LV_ESP32.

**Objective**: Use NeoPixel indices, the Color Box control in LabVIEW, and understand the RGB color space.

**Code**: Using the Neopixel VI, controls the color of an LED according to the given index, allowing a specific LED to be dynamically assigned a color.

<p align="center">
 <img width="523" height="237" alt="image" src="https://github.com/user-attachments/assets/a567a7ac-69bc-4df8-a3b0-ebbf0fcc42f9" />
</p>

---

### 5. Accelerometer 3D

Example to acquire and visualize the signals from an ADXL335 analog accelerometer in LV_ESP32.

**Objective**: Perform multiple analog readings, learn to use an analog accelerometer, and learn the use of 3D picture in LabVIEW.

**Code**: Performs the 3 readings one by one from the 3 axes of the accelerometer, passes the readings to a sub VI that handles data processing, then passes the processed data to a sub VI that builds a 3D image.

<p align="center">
 <img width="873" height="439" alt="image" src="https://github.com/user-attachments/assets/e737013d-0394-4c7d-b871-43ab678d7ee3" />
</p>

---

### 6. Servo Control

Example to control the position of a servomotor in LV_ESP32, allowing a rotation angle between 0° and 180° to be assigned and its position updated in real time.

**Objective**: Control a servomotor, learn about the pulse times required in a servomotor.

**Code**: Receives the pin and the angle at which the servomotor is to be positioned.

<p align="center">
<img width="559" height="224" alt="image" src="https://github.com/user-attachments/assets/e14db0b1-674d-4a26-a4a6-c357cd7ba699" />
</p>

---

## Developer Section

**Example**: Sending and receiving data via Serial (3 bytes)

This example shows how to construct and send a 3-byte instruction in hexadecimal format via the serial port in LV_ESP32, and how to receive a response byte. It is designed for advanced debugging or to develop new VIs following a specific protocol.

**Protocol operation**:
* Byte 0 → instruction
* Byte 1 → pin to use
* Byte 2 → value to write (leave at 0 for reads)

**Note: This example demonstrates how the protocol works and is not recommended for inexperienced users, as incorrect use could generate errors or unexpected behaviors.**

<p align="center">
<img width="1161" height="574" alt="image" src="https://github.com/user-attachments/assets/3843387c-2dee-4378-a94f-5b8924e31f7e" />
</p>
