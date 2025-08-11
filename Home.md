# Welcome to the USB_Ware wiki!

## Overview
This project uses an ESP32 as a USB HID keyboard device to inject a Python script into a Windows machine for file encryption or decryption. The script auto-installs required Python libraries and runs silently via PowerShell.

## Features
- USB HID keyboard emulation
- Injects Python encryption/decryption script
- Auto-installs `cryptography` Python library if missing
- Supports encrypt (`"e"`) and decrypt (`"d"`) modes
- Saves encryption key with backup and hides it
- Progress bar shown during operation

## Hardware Requirements
- ESP32 board with USB HID support (e.g., ESP32-S2)
- USB cable for connection to target PC

## Software Requirements
- Arduino IDE with ESP32 HID boards support
- Python installed on the target Windows machine (or portable Python bundled)

## Usage
1. Set `MODE` variable in the Arduino code to `"e"` (encrypt) or `"d"` (decrypt).
2. Adjust `speed` variable for typing delay (higher = slower).
3. Upload the sketch to your ESP board.
4. Connect the ESP device to a Windows PC.
5. The Python script will be injected and executed, targeting the user's Desktop folder by default.

## Configuration
- Change the target folder inside the Python script code embedded in the Arduino sketch.
- Modify encryption password and salt values inside the embedded Python code.

## Limitations
- Requires Python installed on the target machine.
- Works only on Windows with PowerShell available.
- Delay and speed values might need tuning per system performance.

## Next Steps
- Add dynamic folder selection and password input.
- Support macOS and Linux targets.
- Add a remote control interface or a GUI.
- Add persistence or trigger options.

## License
Specify your license here, e.g., MIT License.

---

**Author:** dfyR433  
**Date:** 2025  