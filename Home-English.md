# Welcome to the **LV_ESP32** wiki

<p align="right">
Read this wiki in: [Español](./Home) | [English](./Home-English)
</p>

<div align="center">
  <img width="800" alt="Blanco_Logo-Galileo-sin-slogan" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />
</div>

---

## What is LV_ESP32?
**LV_ESP32** is an educational framework designed to establish communication between **LabVIEW** and an ESP32 board.  
It allows executing a variety of useful functions for *virtual instrumentation*, enabling interaction with digital pins, PWM, ADC, serial communication, and peripherals.

Its purpose is to facilitate learning embedded systems and instrumentation panels with ESP32 using the graphical interface of **LabVIEW**.

---

## Main Functions
- Digital inputs and outputs (Read/Write Digital).  
- PWM for controlling motors, servos, or LEDs.  
- Analog readings (ADC).  
- Analog outputs (DAC).

---

## Advanced Functions
- Control of NeoPixel arrays.  
- Control of individual NeoPixels.  
- TDMS report generation.  
- TDMS report reading.  
- Analog accelerometer reading (ADXL335).  
- Function generator.  
- MQTT subscription.  
- MQTT publishing.

---

## Installation
There are 2 methods: **Online Installation** and **Local Installation**.

### Online Installation
1. Install **LabVIEW** version 2025 Q1 or higher:  
   - [Download LabVIEW](https://www.ni.com/en/support/downloads/software-products/download.labview.html)
2. Install **VI Package Manager (VIPM)**:  
   - [JKI VI Package Manager](https://www.ni.com/en/support/downloads/tools-network/download.jki-vi-package-manager.html)
3. Open **VI Package Manager (VIPM)**.
4. Select the LabVIEW version where you want to install the package.
5. Search for **LV_ESP32** in the search bar.
6. Select the **LV_ESP32** package and double-click.
7. Click **Install**.
8. Restart your computer (optional).
9. Verify the installation by opening an example.

### Local Installation
1. Install **LabVIEW** version 2025 Q1 or higher:  
   - [Download LabVIEW](https://www.ni.com/en/support/downloads/software-products/download.labview.html)
2. Install **VI Package Manager (VIPM)**:  
   - [JKI VI Package Manager](https://www.ni.com/en/support/downloads/tools-network/download.jki-vi-package-manager.html)
3. Download the package from the GitHub repository.
4. Open **VI Package Manager (VIPM)**.
5. Click **File** → **Open Package File(s)**.
6. Select the package you downloaded previously.
7. Click **Add To Library & Install**.
8. Restart your computer (optional).
9. Verify the installation by opening an example.

---

## Documentation
Available sections:  
- [Compatible Hardware](./Hardware_compatible)  
- [Hardware Configuration](./Configuración-de-Hardware)  
- [LabVIEW ↔ ESP32 Communication](./Comunicación-LabVIEW-ESP32)  
- [Available Functions](./Funciones-Disponibles)  
- [Examples](./Ejemplos)  
- [Frequently Asked Questions (FAQ)](./FAQ)  

---

## Authorship
- **Pablo Jose Lopez Mazariegos**  
  Responsible for the design, development, and primary programming in LabVIEW and ESP32.  

- **Eng. Amílcar Veliz**  
  Contributor to technical documentation and the design of LabVIEW diagrams.  

- **Universidad Galileo**  
  Institution that provided academic support and resources for the development of this framework.  

---

## License
This project is distributed under the **MIT License**, allowing its use, modification, and distribution for educational and personal purposes, provided that credit is maintained to the original authors.  

© 2025 Pablo Jose Lopez Mazariegos
