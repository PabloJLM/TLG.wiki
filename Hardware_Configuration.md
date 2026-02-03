# Hardware Configuration

Once the package is installed and you have verified that the control and programming palettes appear in *LabVIEW*, you need to configure the ESP32.

---

## Steps to Configure Hardware

### 1. Connect the ESP32 Board
Connect the ESP32 board to your computer using a USB cable.

![Image: ESP32 USB Connection]
<!-- TEMPLATE: Insert image showing ESP32 connected via USB cable to computer -->

---

### 2. Open LabVIEW
Launch LabVIEW and wait for it to fully load.

![Image: LabVIEW startup window]
<!-- TEMPLATE: Insert image showing LabVIEW startup screen -->

---

### 3. Access the Tools Menu
In the top menu bar, click on **Tools**.

![Image: Tools menu in LabVIEW]
<!-- TEMPLATE: Insert image highlighting the Tools menu -->

---

### 4. Find LV_ESP32
Within the *Tools* menu, locate and select the **LV_ESP32** option.

![Image: LV_ESP32 option in Tools menu]
<!-- TEMPLATE: Insert image showing LV_ESP32 option in Tools menu -->

---

### 5. Open the Configuration Tool
The **LV_ESP32** configuration window will open.

![Image: LV_ESP32 configuration window]
<!-- TEMPLATE: Insert image of LV_ESP32 configuration window -->

---

### 6. Select the COM Port
In the configuration window, identify and select the COM port to which your ESP32 board is connected.

![Image: COM port selection]
<!-- TEMPLATE: Insert image showing COM port selection dropdown -->

---

### 7. Select the ESP32 Model
Choose the specific model of your ESP32 board from the dropdown list (e.g., ESP32 Dev Module, NodeMCU ESP32, etc.).

![Image: ESP32 model selection]
<!-- TEMPLATE: Insert image showing ESP32 board model selection -->

---

### 8. Upload the Firmware
Click the **Upload Firmware** button to flash the LV_ESP32 firmware onto the board.

![Image: Upload Firmware button]
<!-- TEMPLATE: Insert image showing Upload Firmware button -->

---

### 9. Wait for Upload Completion
Wait for the upload process to complete. You will see a progress bar or status messages.

![Image: Firmware upload process]
<!-- TEMPLATE: Insert image showing firmware upload progress bar -->

---

### 10. Verify the Configuration
Once the upload is complete, close the configuration window and open one of the included examples to verify that communication is working correctly.

![Image: Example running]
<!-- TEMPLATE: Insert image showing a basic example running successfully -->

---

## Troubleshooting

- **COM port not detected**: Verify that the USB-Serial drivers are installed correctly.
- **Firmware upload error**: Make sure no other program is using the serial port and that you have selected the correct ESP32 model.
- **Communication timeout**: Check the baud rate (should be 115200) and ensure the USB cable is in good condition.

---

## Next Steps

Once the hardware is configured, you can:
- Explore the [Examples](./Examples)
- Review the [Available Functions](./Available_Functions)
- Check the [LabVIEW ↔ ESP32 Communication](./LabVIEW-ESP32-Communication)
