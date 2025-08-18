# Welcome to the USB_Ware Wiki!

## Overview
USB_Ware uses an **ESP32 as a USB HID keyboard** to inject a Python script into a Windows machine for file encryption or decryption. The script auto-installs required Python libraries and runs silently via PowerShell.

---

## Features
- **USB HID keyboard emulation**  
- **Inject Python encryption/decryption script**  
- **Auto-install `cryptography` Python library** if missing  
- **Encrypt (`"e"`) and decrypt (`"d"`) modes**  
- **Save encryption key** with backup and hidden storage  
- **Progress bar** shown during operation  
- **Captive portal** for instructional landing pages (minimal, corporate, neon)  
- **Rickroll YouTube prank**  
- **Script execution** via embedded payloads or SPIFFS  
- **Barrel roll animation/demo**  
- **Automatic note typing**  
- **Android PIN brute-force demo**  
- **All-feature combinations** for script + brute-force experiments  

---

## Hardware Requirements
- ESP32 board with USB HID support (e.g., ESP32-S2)  
- USB cable to connect to the target PC  

---

## Software Requirements
- Arduino IDE with ESP32 HID boards support  
- Python installed on the target Windows machine (or portable Python bundled)  

---

## Full Code Configuration

```cpp
// ================= User Settings =================

// Select feature:
// Options: 
// "richroll"           -> Rickroll YouTube prank
// "captive_portal"     -> Launch captive portal with DNS redirection
// "script"             -> Execute embedded HID scripts
// "script_richroll"    -> Script + Rickroll
// "barrelroll"         -> Barrel roll animation/demo
// "note"               -> Type notes automatically
// "brute_force"        -> Android PIN brute-force demo
// "all_brute_force"    -> Run all brute-force features
// "all_script_brute"   -> Run all script + brute-force features
const char* feature = "richroll";

// Brute-force delay in milliseconds per attempt
int bruteDelay = 100;

// Captive portal Wi-Fi AP settings
String inputSSID = "Captive portal";  // SSID
String inputPASS = "12345678";       // Password (leave empty for open network)
String portalName = "super portal";  // Portal name

// Encryption/Decryption mode: "e" = encrypt, "d" = decrypt
const char* MODE = "e";

// Target folder inside user profile (Desktop, Documents, Downloads, etc.)
const char* TARGET_FOLDER_NAME = "Desktop";

// Typing delay multiplier (affects HID typing speed)
float Delay = 40.0;

// YouTube URL for Rickroll payload
const char* linkURL = "https://www.youtube.com/watch?v=dQw4w9WgXcQ";
````

---

## Configuration Notes

* Change the target folder inside the embedded Python script.
* Modify encryption password and salt values in the Python code.
* Adjust typing delays to match the target machine performance.

---

## Limitations

* Requires Python installed on the target machine.
* Works only on Windows with PowerShell available.
* Delay and speed values might need tuning per system performance.

---

## Next Steps / Future Improvements

* Add dynamic folder selection and password input.
* Support macOS and Linux targets.
* Add a remote control interface or GUI.
* Add persistence or trigger options for automated execution.

---

## License

MIT License — Free for **educational and research purposes only**.