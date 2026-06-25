# HydraESP32-S3 – Wi-Fi Deauthentication Tool (Educational Purpose Only)

---

## ⚠️ DISCLAIMER – READ BEFORE USING

> **This firmware is for educational and research purposes only.**
>
> Wi-Fi deauthentication attacks can disrupt wireless networks and are illegal in many jurisdictions when performed without explicit permission from the network owner.
>
> By using this firmware, you agree that:
> - You are **solely responsible** for how you use this tool
> - You will only use it on **networks you own** or have **written permission** to test
> - The developers and contributors are **not liable** for any misuse or damage caused
>
> **Use at your own risk.**

---

## 📌 Overview

**HydraESP32-S3** is a portable Wi-Fi testing and auditing tool based on the ESP32-S3 N16R8 microcontroller. It allows security researchers and enthusiasts to:

- Monitor Wi-Fi networks
- Test network resilience against deauthentication attacks
- Launch beacon flood and probe request attacks (for testing purposes)
- Access a web-based control panel for easy operation

This project is a port of the original HydraESP firmware, optimized for the **ESP32-S3 N16R8** variant.

---

## 🔧 Hardware Requirements

| Component | Specification |
| :--- | :--- |
| **Microcontroller** | ESP32-S3 N16R8 (with 8MB PSRAM) |
| **USB Cable** | USB-C (data-capable) |
| **Optional** | SSD1306 OLED display (128x64, I2C) |

---

You will need the following `.bin` files:
- `bootloader.bin`
- `partition-table.bin`
- `projecthydra-32.bin`
- `storage.bin`

---

## 🔌 Flashing Instructions (ESP32-S3 N16R8)

### Method 1: Using esptool.py (Command Line) – **Recommended**

#### Step 1: Install Python and esptool

Open Command Prompt and run:

```bash
python --version
python -m pip install esptool
```

#### Step 2: Navigate to firmware folder

```bash
cd C:\path\to\your\firmware\folder
```

#### Step 3: Put ESP32-S3 in flash mode

1. **Unplug** the USB cable
2. **Press and hold** the **BOOT** button
3. **Plug** the USB cable back in (keep holding BOOT)
4. **Wait 2 seconds**, then release BOOT

#### Step 4: Flash all four files

```bash
python -m esptool --chip esp32s3 --port COM3 --baud 115200 --before default-reset --after hard-reset write_flash 0x0000 bootloader.bin 0x8000 partition-table.bin 0x10000 projecthydra-32.bin 0x190000 storage.bin
```

> **Note:** Replace `COM3` with your actual COM port (e.g., COM5, COM7).

#### Step 5: Reset and boot

1. Press the **RST** button
2. Open Serial Monitor at **115200 baud** to confirm boot

---

### Method 2: Using Flash Download Tool (GUI)

1. Download **ESP32 Flash Download Tool** from Espressif
2. Select **ESP32-S3** as the chip type
3. Add the four `.bin` files with these addresses:

| File | Address |
| :--- | :--- |
| `bootloader.bin` | `0x0000` |
| `partition-table.bin` | `0x8000` |
| `projecthydra-32.bin` | `0x10000` |
| `storage.bin` | `0x190000` |

4. Set:
   - **SPI SPEED:** 40MHz
   - **SPI MODE:** QIO
   - **COM Port:** Your port
   - **BAUD:** 115200

5. Click **START** and wait for **FINISH**

---

## 📡 Accessing the Web Interface

After flashing and resetting the board:

1. The ESP32-S3 will create a Wi-Fi access point named **Hydra** (or similar)
2. Connect your device to this network
3. Open a browser and navigate to:

```
http://192.168.4.1
```

4. You will see the Hydra control panel

---

## 🧪 Features

- Wi-Fi deauthentication attack (targeted and broadcast)
- Beacon flood (fake access point generation)
- Probe request flood
- Real-time network monitoring
- Web-based UI accessible from any device

---

## 📂 Repository Structure

```
📁 ESP32-Deauther-s3-N16R8/
   ├── bootloader.bin
   ├── partition-table.bin
   ├── projecthydra-32.bin
   └── storage.bin


---

## 🛠️ Building from Source (Advanced)

If you prefer to compile the firmware yourself:

1. Install **PlatformIO** in VS Code
2. Clone the repository:
   ```bash
   https://github.com/FarhanKhanKakar07/wifideauth
   ```
3. Open the project in VS Code with PlatformIO
4. Build and flash using the PlatformIO toolbar

---

## ❓ Troubleshooting

| Issue | Solution |
| :--- | :--- |
| `invalid header: 0xffffffff` | Flash all 4 files, not just the main firmware |
| `waiting for download` | Press RST after flashing to exit download mode |
| `Failed to open serial port` | Close other programs using COM port (Arduino IDE, etc.) |
| `Bootloader for wrong chip` | Ensure you are using the `s3-N16R8` branch files |

---

## 📄 License

This project is for **educational purposes only**. The original HydraESP code is open-source; however, misuse of this tool is not endorsed.


> **Remember:** With great power comes great responsibility. Use this tool ethically and legally.
