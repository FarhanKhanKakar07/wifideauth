⚠️ DISCLAIMER – READ BEFORE USING
This firmware is for educational and research purposes only.

Wi-Fi deauthentication attacks can disrupt wireless networks and are illegal in many jurisdictions when performed without explicit permission from the network owner.

By using this firmware, you agree that:

You are solely responsible for how you use this tool

You will only use it on networks you own or have written permission to test

The developers and contributors are not liable for any misuse or damage caused

Use at your own risk.

📌 Overview
HydraESP32-S3 is a portable Wi-Fi testing and auditing tool based on the ESP32-S3 N16R8 microcontroller. It allows security researchers and enthusiasts to:

Monitor Wi-Fi networks

Test network resilience against deauthentication attacks

Launch beacon flood and probe request attacks (for testing purposes)

Access a web-based control panel for easy operation

This project is a port of the original HydraESP firmware, optimized for the ESP32-S3 N16R8 variant.

🔧 Hardware Requirements
Component	Specification
Microcontroller	ESP32-S3 N16R8 (with 8MB PSRAM)
USB Cable	USB-C (data-capable)
Optional	SSD1306 OLED display (128x64, I2C)

You will need the following .bin files:

bootloader.bin

partition-table.bin

projecthydra-32.bin

storage.bin

🔌 Flashing Instructions (ESP32-S3 N16R8)
Method 1: Using esptool.py (Command Line) – Recommended
Step 1: Install Python and esptool
Open Command Prompt and run:

bash
python --version
python -m pip install esptool
Step 2: Navigate to firmware folder
bash
cd C:\path\to\your\firmware\folder
Step 3: Put ESP32-S3 in flash mode
Unplug the USB cable

Press and hold the BOOT button

Plug the USB cable back in (keep holding BOOT)

Wait 2 seconds, then release BOOT

Step 4: Flash all four files
bash
python -m esptool --chip esp32s3 --port COM3 --baud 115200 --before default-reset --after hard-reset write_flash 0x0000 bootloader.bin 0x8000 partition-table.bin 0x10000 projecthydra-32.bin 0x190000 storage.bin
Note: Replace COM3 with your actual COM port (e.g., COM5, COM7).

Step 5: Reset and boot
Press the RST button

Open Serial Monitor at 115200 baud to confirm boot

Method 2: Using Flash Download Tool (GUI)
Download ESP32 Flash Download Tool from Espressif

Select ESP32-S3 as the chip type

Add the four .bin files with these addresses:

File	Address
bootloader.bin	0x0000
partition-table.bin	0x8000
projecthydra-32.bin	0x10000
storage.bin	0x190000
Set:

SPI SPEED: 40MHz

SPI MODE: QIO

COM Port: Your port

BAUD: 115200

Click START and wait for FINISH

📡 Accessing the Web Interface
After flashing and resetting the board:

The ESP32-S3 will create a Wi-Fi access point named Hydra (or similar)

Connect your device to this network

Open a browser and navigate to:

text
http://192.168.4.1
You will see the Hydra control panel

🧪 Features
Wi-Fi deauthentication attack (targeted and broadcast)

Beacon flood (fake access point generation)

Probe request flood

Real-time network monitoring

Web-based UI accessible from any device

