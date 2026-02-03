# Hardware Configuration

Once you have installed the LV_ESP32 package and verified that the control and programming palettes appear in LabVIEW, it's time to configure your ESP32 board so it can communicate properly with the framework.

---

## Prerequisites

Before starting, make sure you have:
- ✅ LabVIEW 2025 Q1 or higher installed
- ✅ LV_ESP32 package installed via VIPM
- ✅ Compatible ESP32 board (recommended: ESP32-WROOM or ESP32-WROVER)
- ✅ USB data cable (not charge-only)
- ✅ USB-Serial drivers installed (usually installed automatically)

---

## Hardware Configuration Steps

### Step 1: Connect the ESP32 Board

Connect your ESP32 board to your computer using a USB cable. Make sure the cable is for **data and charging**, not just charging.

<p align="center">
  <img alt="ESP32 connected via USB" src="https://github.com/user-attachments/assets/af2238cd-bb8e-4fad-bbd9-dfdfa72c4a73" />
</p>

> 💡 **Tip**: If this is the first time connecting the board, Windows may take a few seconds to install drivers automatically.

---

### Step 2: Open LabVIEW

Launch LabVIEW and wait for the main interface to fully load.

<p align="center">
  <img width="833" height="553" alt="LabVIEW main screen" src="https://github.com/user-attachments/assets/8b67b05a-dc64-42c6-b086-9db374ef0510" />
</p>

---

### Step 3: Access the Tools Menu

In the LabVIEW top menu bar, click on **Tools**.

<p align="center">
  <img width="832" height="544" alt="Tools menu in LabVIEW" src="https://github.com/user-attachments/assets/e1841419-fc02-4c17-a30f-aacd21b41dc5" />
</p>

---

### Step 4: Navigate to LV_ESP32 Configuration

Within the **Tools** menu, locate and select:
1. **Config**
2. Then select **Firmware_V2**

This will open the firmware installation tool for your ESP32.

---

### Step 5: Firmware Installation Window

The main LV_ESP32 firmware configuration window will open.

<p align="center">
  <img width="1037" height="590" alt="Firmware installation window" src="https://github.com/user-attachments/assets/8b5fb8eb-8b54-4bad-9e92-016cb7ed6c82" />
</p>

---

### Step 6: Select the COM Port

In the COM port selector, identify and select the port to which your ESP32 board is connected.

<p align="center">
  <img width="469" height="246" alt="COM port selector" src="https://github.com/user-attachments/assets/759c3a4c-a512-4e80-b5b6-1c40d496541b" />
</p>

> ⚠️ **Important**: You must select the port **before** starting the firmware installation.

**How to identify the correct port?**
- On Windows, it usually appears as `COM3`, `COM4`, etc.
- If you're unsure, disconnect the ESP32, observe the available ports, reconnect it, and note which new port appears.

---

### Step 7: Start Installation

Once you've selected the correct port:
1. Press the **Upload Firmware** button (or use **Ctrl+R** to run the VI)

<p align="center">
  <img width="1041" height="600" alt="Upload firmware button" src="https://github.com/user-attachments/assets/af8d502a-16d4-4567-82a6-f4ad4a391d61" />
</p>

---

### Step 8: Installation Process

During installation, a **command prompt (CMD)** window will open.

> ✅ **This is completely normal and safe**. LabVIEW uses `System Exec.vi` to execute Windows commands necessary to flash the firmware onto the ESP32.

**Do not close this window**; it will close automatically when finished.

---

### Step 9: Monitor Progress

Wait for the upload process to complete. In the interface you'll see:
- 📊 A progress bar
- 💡 "Installing" indicator lit
- 📝 Real-time status messages

<p align="center">
  <img width="1029" height="584" alt="Installation progress" src="https://github.com/user-attachments/assets/817aa38d-8704-49d8-a4a6-5af92a279cb4" />
</p>

⏱️ **Estimated time**: 30-60 seconds depending on your computer.

---

### Step 10: Verify Installation

Once the firmware upload is complete, it's time to verify everything works correctly.

#### Open the Test Tool

1. Go to **Tools → Config → Test_Firmware**
2. Select the same COM port you used for installation
3. Press **Start**

<p align="center">
  <img width="823" height="546" alt="Test Firmware" src="https://github.com/user-attachments/assets/299527f4-4e97-4a48-b33f-049172e5b083" />
</p>

#### Expected Results

If the firmware was installed correctly:
- ✅ An indicator will light up
- ✅ A message with a summary of performed tests will appear

> 📝 **Note about WiFi**: In version 2.0.0.1 (January 2026), the WiFi function is **disabled** due to compiler issues. It is **normal** for the **"Online Mode"** indicator not to light up.

---

## Troubleshooting

### ❌ COM Port Not Detected

**Possible causes and solutions**:
- **Drivers not installed**: Download and install CH340 or CP2102 drivers depending on your board's chip
  - [CH340 Driver](https://sparks.gogo.co.nz/ch340.html)
  - [CP2102 Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
- **Defective cable**: Try another USB data cable
- **Damaged USB port**: Try connecting to another USB port on your computer

### ❌ Firmware Upload Error

**Solutions**:
1. **Close any program** that may be using the serial port (Arduino IDE, PuTTY, serial monitor, etc.)
2. **Disconnect and reconnect** the ESP32
3. **Press the BOOT button** on the board while uploading firmware (only if the problem persists)
4. Verify you selected the **correct port**

### ❌ Firmware Test Fails

**Diagnostic steps**:
1. **Disconnect** the ESP32 from USB
2. Wait 5 seconds
3. **Reconnect** the ESP32
4. **Run again** the `Test_Firmware` VI
5. If the problem persists:
   - **Universidad Galileo students**: Contact your instructor
   - **Other users**: Email pablo.lopezmazariegos@galileo.edu

### ❌ Communication Timeout

**Verify**:
- ✅ Baud rate configured at **115200** (default value)
- ✅ USB cable in good condition and fully inserted
- ✅ No nearby electromagnetic interference
- ✅ ESP32 has sufficient power (power LED should be on)

---

## Next Steps

Once you've successfully configured your hardware, we recommend:

1. 📚 **Explore examples**: [Go to Examples](./Examples)
2. 🔧 **Review functions**: [Available Functions](./Available_Functions)
3. 📡 **Understand the protocol**: [LabVIEW ↔ ESP32 Communication](./LabVIEW-ESP32-Communication)
4. ❓ **Check FAQs**: [Frequently Asked Questions (FAQ)](./FAQ)

---

## Need Additional Help?

- 📧 **Technical support**: pablo.lopezmazariegos@galileo.edu
- 🎓 **UG Students**: Consult with your instructor
- 🐛 **Report bugs**: [GitHub Issues](../../issues)
- 📖 **Complete documentation**: [View Wiki](../../wiki)

---

Congratulations! Your ESP32 is ready to start working with LabVIEW. 🎉
