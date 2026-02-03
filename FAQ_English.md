# Frequently Asked Questions (FAQ)

This section answers the most common questions about the LV_ESP32 framework.

---

## General

### What is LV_ESP32?

LV_ESP32 is an educational framework designed to facilitate communication between LabVIEW and ESP32 boards. It allows executing virtual instrumentation functions such as digital pin control, PWM, ADC, DAC, and peripherals like servos, NeoPixels, and I2C LCD displays.

### What user level is it designed for?

LV_ESP32 is primarily designed for:
- Engineering students learning virtual instrumentation
- People with basic LabVIEW knowledge
- Users who want to rapidly prototype projects without directly programming the ESP32

### Is it free?

Yes, LV_ESP32 is distributed under the MIT license, which allows free use, modification, and distribution for educational and personal purposes.

---

## Hardware

### Which ESP32 boards are compatible?

**Highly recommended**:
- ESP32-WROOM (all variants)
- ESP32-WROVER (all variants)
- Any board using the `esp32:esp32:esp32` Arduino core

**Successfully tested**:
- Generic ESP32 Dev Module
- NodeMCU ESP32
- ESP32-S3 DevKitC-1

**Not recommended** (may have compatibility issues):
- ESP32-C3 (different RISC-V architecture)
- ESP32-S2 (pin limitations)
- Boards with cores different from the official Espressif core

### Why is it important to use ESP32-WROOM or WROVER?

These series use the standard `esp32:esp32:esp32` Arduino/Espressif core, which is what the LV_ESP32 firmware is designed to use. Other variants may have:
- Different CPU architectures
- Different pin distributions
- Incompatible libraries
- Issues with specific peripherals

### What USB cable do I need?

You need a **USB data cable**, not just a charging cable. Many inexpensive cables only have power connections and won't work for programming the ESP32.

**How to verify**:
- If you can transfer files between your phone and PC with the cable, it's a data cable
- Charging cables are generally thinner and cheaper

### Do I need to install additional drivers?

In most cases, **no**. Windows 10/11 automatically installs drivers. However, if your board isn't detected, you'll need to install:
- **CH340 Driver**: For boards with CH340G/CH340C chip
- **CP2102 Driver**: For boards with CP2102 chip

You can download them from:
- [CH340 Driver](https://sparks.gogo.co.nz/ch340.html)
- [CP2102 Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

---

## Software

### What version of LabVIEW do I need?

**Minimum version**: LabVIEW 2025 Q1

**Recommended**: The most recent available version

**Not compatible**:
- LabVIEW Community Edition (VI Package Manager limitations)
- Versions prior to 2025 Q1

### Can I use LabVIEW Community Edition?

Currently, it has **not been thoroughly tested** with Community Edition. It's recommended to use full LabVIEW or the student version provided by universities.

### Do I need Arduino or C++ knowledge?

**No**. One of the main goals of LV_ESP32 is that you can work with ESP32 without needing to program in C++. Everything is handled from LabVIEW using graphical VIs.

### Can I modify the ESP32 firmware?

Yes, the firmware is open source. However:
- ⚠️ Modifying it may break compatibility with LabVIEW VIs
- 📚 Knowledge of Arduino/ESP32 is recommended before modifying
- 🔄 Always keep a backup of the original firmware

---

## Installation

### I can't find LV_ESP32 in VIPM

**Solutions**:
1. **Verify internet connection**: VIPM needs online access for online installation
2. **Update VIPM**: Make sure you have the latest version
3. **Local installation**: Download the `.vip` file from GitHub and install manually
4. **Check LabVIEW version**: Must be 2025 Q1 or higher

### Installation stops or fails

**Common causes**:
- Antivirus blocking installation
- Insufficient permissions (run VIPM as administrator)
- LabVIEW open during installation (close it)
- Insufficient disk space

---

## Usage and Functionality

### Why doesn't WiFi/MQTT work?

In the current version (2.0.0.1, January 2026), WiFi and MQTT functions are **temporarily disabled** due to compiler issues. This is a known limitation and work is underway to resolve it.

### Can I control multiple ESP32s from a single VI?

Yes, but you must:
1. Open a separate connection for each ESP32 (each on its own COM port)
2. Maintain separate connection references
3. Properly close each connection when finished

### What is the maximum communication speed?

The baud rate is configured at **115200**. This is the standard speed and provides a good balance between reliability and speed.

For critical real-time applications:
- Consider there is inherent latency in USB and LabVIEW
- Maximum practical read frequency is ~100-500 Hz
- For faster applications, consider local processing on ESP32

### Can I read multiple sensors simultaneously?

Technically readings are **sequential**, not simultaneous. The ESP32 processes one command at a time. For multiple sensors:
- Use a loop in LabVIEW to read each sensor
- Speed will depend on the number of sensors and loop speed
- For precise synchronization, consider implementing batch readings in firmware

### Do NeoPixels work with any pin?

Theoretically yes, but:
- In the current firmware, the **pin is predefined as pin 25**
- The **number of LEDs is fixed at 3**
- To modify this, you must edit and recompile the firmware

---

## Common Problems

### "Timeout error" when running a VI

**Causes and solutions**:
1. **Incorrect COM port**: Check in Windows Device Manager
2. **Firmware not loaded**: Run the installation process again
3. **Defective USB cable**: Try another cable
4. **Another program using the port**: Close Arduino IDE, serial monitor, etc.
5. **Timeout too short**: Increase timeout in VI (minimum 1000 ms recommended)

### ADC values appear noisy or unstable

**Solutions**:
1. **Add filtering in LabVIEW**: Use moving average or filters
2. **Add a capacitor**: 0.1µF between ADC pin and GND
3. **Avoid long cables**: Long cables act as noise antennas
4. **Use stable voltage references**: Avoid powering sensors directly from ESP32 pins

### Servo moves erratically

**Common causes**:
1. **Insufficient power**: Servos should not be powered directly from ESP32
   - Use external 5V source with common GND
2. **Angles out of range**: Verify angle is between 0-210°
3. **Commands too fast**: Add delays between position changes

### I2C LCD display shows nothing

**Diagnostic steps**:
1. **Verify I2C address**: Use an I2C scanner (usually 0x27 or 0x3F)
2. **Check connections**: SDA and SCL must be correct
3. **Adjust contrast**: Many LCDs have a contrast potentiometer
4. **Check backlight**: Should turn on automatically

### How do I update the firmware?

Simply repeat the installation process:
1. Go to **Tools → Config → Firmware_V2**
2. Select COM port
3. Press **Upload Firmware**

The new firmware will overwrite the previous one.

---

## Development and Contributions

### Can I add my own functions?

Yes, but it requires:
1. Modifying ESP32 firmware (Arduino/C++)
2. Creating corresponding VIs in LabVIEW
3. Documenting the communication protocol

### How do I report a bug?

1. **GitHub Issues**: [Create an issue](../../issues)
2. **Email**: pablo.lopezmazariegos@galileo.edu
3. Include:
   - LabVIEW version
   - ESP32 model
   - Steps to reproduce the error
   - Screenshots if possible

### Can I contribute to the project?

Absolutely! Contributions are welcome:
- New functions
- Bug fixes
- Documentation improvements
- Additional examples
- Translations

Contact pablo.lopezmazariegos@galileo.edu to coordinate.

---

## Support

### Where can I get help?

**Universidad Galileo students**:
- Consult first with your instructor
- Email: pablo.lopezmazariegos@galileo.edu

**Other users**:
- Email: pablo.lopezmazariegos@galileo.edu
- GitHub Issues for specific bugs
- Check this FAQ and documentation first

### Is there a user community?

Currently the project is in educational phase within Universidad Galileo. Plans exist to create a broader community in the future.

---

## Additional Resources

### Where can I find more examples?

- [Examples Section](./Examples)
- Examples folder in VIPM installation
- **Tools → LV_ESP32 → Examples** in LabVIEW

### Are there video tutorials?

Currently there are no official video tutorials, but they are planned for future versions.

### Can I use this in commercial projects?

Yes, the MIT license allows it. However:
- Maintain credit to original authors
- Project is provided "as is" without warranties
- For critical commercial use, consider hiring professional support

---

**Didn't find your answer?**  
📧 Contact: pablo.lopezmazariegos@galileo.edu
