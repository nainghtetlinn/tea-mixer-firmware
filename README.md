# Project Tea — Automated ESP32 Tea Mixer

![Platform](https://img.shields.io/badge/Platform-ESP32-E7352C?logo=espressif&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%2B%2B%20(Arduino)-00599C?logo=cplusplus&logoColor=white)
![Connectivity](https://img.shields.io/badge/Connectivity-BLE%20GATT%20%2B%20JSON-0082FC?logo=bluetooth&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-FSM%20%2B%20Strategy%20Pattern-2EA44F)

ESP32 firmware in C++ for an **automated four-liquid tea mixer** (`Tea`, `Condensed Milk`, `Evaporated Milk`, `Milk`). It controls four pumps via relays, monitors cup weight and liquid temperature, shows status on an OLED screen, and connects to a mobile app over Bluetooth Low Energy (BLE).

---

## Features

- **Two Dispensing Modes:**
  - **Weight Mode:** Uses an HX711 load cell to pour each ingredient accurately (`±2 g` tolerance, `5 min` safety timeout).
  - **Time Mode:** Checks fluid flow first (priming), then runs up to **2 pumps at once** with a `500 ms` switch delay to prevent power spikes.
- **Automatic Recipe Scaling:** Scales ingredient ratios to match your chosen cup size (`targetTotalMl`).
- **Cup Safety Protection:** Won't pour without a cup, waits `1 s` for the cup to settle, and stops all pumps immediately if the cup is removed mid-brew.
- **BLE Mobile Control:** Custom `TeaMixer` BLE service using JSON commands for remote brewing, recipe editing, and live progress updates.
- **Physical Buttons & OLED Screen:** 3 push buttons and a `128x64` OLED screen for previews, brew progress, serving size, and calibration.
- **Self-Cleaning Cycle:** One-touch `60 s` two-stage flush (`30 s` on channels 1–2, then `30 s` on channels 3–4).
- **Saved Settings:** Stores recipes, scale calibration, dispensing mode, and cup settings in ESP32 flash memory (`Preferences` NVS).

---

## System Diagrams

### System Block Diagram

![System Block Diagram](docs/system-block-diagram.png)

### State Machine Diagram

![State Machine Diagram](docs/state-machine-diagram.png)

> More interactive HTML diagrams are available in [`docs/`](docs/) (open locally in a browser) and [`BLOCK_DIAGRAM.md`](BLOCK_DIAGRAM.md).

---

## Technology & Architecture

- **Clean Modular Design:** Separate manager classes handle BLE (`BluetoothManager`), buttons (`ButtonManager`), sensors (`SensorManager`), relays (`RelayManager`), and OLED UI (`DisplayManager`), coordinated by `TeaManager`.
- **Swappable Dispensing Logic:** Both `WeightDispensingStrategy` and `TimeDispensingStrategy` implement a shared `DispensingStrategy` interface.
- **Non-Blocking Loop:** `project_tea.ino` runs a `~20 ms` cooperative loop—reading sensors every `500 ms` and updating brewing every `100 ms` without freezing buttons or display updates.

### Libraries Used

| Purpose | Library |
| --- | --- |
| **BLE Server** | `ESP32 BLE Arduino` (built into ESP32 core) |
| **JSON Messaging** | `ArduinoJson` |
| **Saved Settings** | `Preferences` (built into ESP32 core) |
| **OLED Display** | `Adafruit SSD1306`, `Adafruit GFX Library` |
| **Load Cell & Temp** | `HX711`, `OneWire`, `DallasTemperature` |
| **Buttons** | `OneButton` |

---

## Hardware Pinout

| Part | Component | ESP32 GPIO | Notes |
| --- | --- | --- | --- |
| **Screen** | SSD1306 OLED (128x64, I2C) | `21` (SDA), `22` (SCL) | Address `0x3C` |
| **Buttons** | 3x Push Buttons | `27` (Btn 1), `26` (Btn 2), `25` (Btn 3) | Active-low |
| **Scale** | HX711 Load Cell Amp | `14` (DT), `13` (SCK) | Weight sensor |
| **Temp** | DS18B20 Probe | `4` | Needs `4.7kΩ` pull-up to `3.3V` |
| **Relay 0** | Tea Pump | `18` | Active-low (`LOW` = ON) |
| **Relay 1** | Condensed Milk Pump | `19` | Active-low (`LOW` = ON) |
| **Relay 2** | Evaporated Milk Pump | `17` | Active-low (`LOW` = ON) |
| **Relay 3** | Milk Pump | `16` | Active-low (`LOW` = ON) |

> **Power Tip:** Use a separate `5V`/`12V` power supply for the relays and pumps, sharing only `GND` with the ESP32 so pump startup doesn't reset the board.

---

## Setup & Flash to ESP32 (Arduino IDE)

1. **Install Arduino IDE & ESP32 Support**
   - Download [Arduino IDE](https://www.arduino.cc/en/software).
   - Open **Tools > Board > Boards Manager**, search **`esp32`** (by Espressif Systems), and install it.
2. **Install Libraries**
   - Go to **Sketch > Include Library > Manage Libraries...** and install:
     - `Adafruit SSD1306`
     - `Adafruit GFX Library`
     - `OneButton`
     - `HX711`
     - `OneWire`
     - `DallasTemperature`
     - `ArduinoJson`
3. **Open the Project**
   - Clone this repo and open [`project_tea.ino`](project_tea.ino) in Arduino IDE (keep all `.h` and `.cpp` files in the root folder).
4. **Select Board & Upload**
   - Choose **Tools > Board > ESP32 Arduino > ESP32 Dev Module** and select your USB port under **Tools > Port**.
   - Click **Upload** (hold **BOOT** on the ESP32 if it waits to connect).
   - Open **Serial Monitor** at `115200` baud to view startup logs (set `DEBUG_MODE 0` in [`Config.h`](Config.h) to disable logs).

---

## Quick Controls & BLE Reference

<details>
<summary><strong>Button Controls</strong></summary>

| Action | Buttons | What It Does |
| --- | --- | --- |
| **Brew Tea** | Press `Btn 1`, `2`, or `3` | First press previews recipe; press the same button again to brew. |
| **Calibration** | Hold `Btn 1 + Btn 2` (`3 s`) | `Btn 1`: set empty cup weight, `Btn 2`: switch Weight/Time mode, `Btn 3`: tare scale. |
| **Cleaning** | Hold `Btn 1 + Btn 3` (`3 s`) | Starts `60 s` pump flush. Press any button to cancel. |
| **Serving Size** | Hold `Btn 2 + Btn 3` (`3 s`) | `Btn 1`: `+10 mL`, `Btn 2`: `-10 mL`, `Btn 3`: save (`50–250 mL`). |

</details>

<details>
<summary><strong>BLE Protocol</strong></summary>

- **Device Name:** `TeaMixer`
- **Service UUID:** `3b0947a7-1654-4b40-8f26-8a21169e054b`
- **Characteristic UUID (`WRITE | NOTIFY`):** `ede453c3-a6f3-42b4-9077-77dc68fd2f73`
- **Commands:** `MAKE_TEA`, `GET_BUTTONS_INFO`, `SET_BUTTON_INFO`, `GET_DEVICE_INFO`, `GET_TEMPERATURE`, `GET_WEIGHT`, `SET_DISPENSING_MODE`, `SET_TARGET_TOTAL_ML`, `START_CLEANING`, `CANCEL_CLEANING`
- **Notifications:** `BUTTONS_INFO`, `DEVICE_INFO`, `TEMPERATURE`, `WEIGHT`, `TEA_START`, `TEA_PROGRESS`, `TEA_FINISH`, `CUP_REMOVED`, `CUP_WARNING`, `CLEANING_START`, `CLEANING_PROGRESS`, `CLEANING_FINISHED`, `CLEANING_CANCELLED`, `ERROR`

</details>

---

## Project Files

```text
project_tea/
├── project_tea.ino                    # Setup, callbacks, and 20 ms main loop
├── Config.h                           # Debug macro, hardware counts, BLE types
├── Models.h                           # States, recipes, and ratio scaling helper
├── TeaManager.h / .cpp                # Main state machine and safety controller
├── DispensingStrategy.h / .cpp        # Base dispensing interface
├── WeightDispensingStrategy.h / .cpp  # Load-cell dispensing logic
├── TimeDispensingStrategy.h / .cpp    # Priming + timed dispensing logic
├── CleaningMode.h / .cpp              # 60 s line flush controller
├── BluetoothManager.h / .cpp          # BLE GATT server & JSON handler
├── ButtonManager.h / .cpp             # Button clicks, combos, and saved presets
├── SensorManager.h / .cpp             # HX711 scale & DS18B20 temp sensor
├── RelayManager.h / .cpp              # 4-channel active-low relay driver
├── DisplayManager.h / .cpp            # SSD1306 OLED screens & icons
├── BLOCK_DIAGRAM.md                   # Control-loop notes & Mermaid diagrams
├── docs/                              # PNG diagrams & HTML UML views
└── README.md
```

---

## License

Copyright (c) 2026 Naing Htet Linn. All rights reserved.

This project and its source code are proprietary. Unauthorized copying, modification, distribution, or use of this software, in whole or in part, via any medium, is strictly prohibited without prior written permission from the author.
