# Project Tea — Automated ESP32 Tea Mixer Firmware

![Platform](https://img.shields.io/badge/Platform-ESP32-E7352C?logo=espressif&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%2B%2B%20(Arduino)-00599C?logo=cplusplus&logoColor=white)
![Connectivity](https://img.shields.io/badge/Connectivity-BLE%20GATT%20%2B%20JSON-0082FC?logo=bluetooth&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-FSM%20%2B%20Strategy%20%2B%20Manager%20Singletons-2EA44F)

Embedded C++ firmware for an **ESP32-based, four-liquid automated tea brewer and dispenser**. The system orchestrates four peristaltic/pump channels (`Tea`, `Condensed Milk`, `Evaporated Milk`, `Milk`), closes the loop with an HX711 load cell and DS18B20 temperature probe, renders live status on an I2C SSD1306 OLED, and exposes a JSON-over-BLE GATT interface for companion mobile control and telemetry.

---

## Key Features

- **Dual Dispensing Strategies (`Strategy` Pattern):**
  - **Closed-Loop Weight Mode (`WeightDispensingStrategy`):** Dispenses each ingredient sequentially using real-time HX711 gravimetric feedback with a `2.0 g` target tolerance and a 5-minute safety timeout.
  - **Primed Time Mode (`TimeDispensingStrategy`):** Verifies active fluid flow during a `PRIMING` phase (`≥ 1.0 g` detected within `30 s`), subtracts primed volume, and schedules relays longest-duration-first with **at most 2 relays active simultaneously** and a `500 ms` switching delay to limit power inrush.
- **Ratio-Preserving Recipe Scaling:** `scaleRecipeToTarget()` scales stored ingredient proportions to any configured target cup volume (`targetTotalMl`), allocating integer rounding remainders to the dominant ingredient so totals remain exact.
- **Cup-Presence Safety Interlock:** Blocks dispensing if no cup is detected (`weight < minCupWeight`), transitions into `WAITING_FOR_CUP` with a `1 s` settle delay once placed, and triggers `stopAll()` + `CUP_WARNING` immediately if the cup is removed mid-brew.
- **BLE GATT JSON API:** Custom BLE server (`TeaMixer`) with `512`-byte MTU supporting 10 incoming commands (remote brewing, recipe sync, mode/volume config, sensor queries, cleaning) and 15 real-time telemetry/error notifications.
- **Local Tactile & OLED Interface:** Three debounced push buttons (`OneButton`) with multi-button 3-second hold combos, custom `PROGMEM` bitmap icons, and dedicated screens for Idle, Preview, Progress, Calibration, Target ML, Cleaning, and Warnings.
- **Automated 2-Phase Line Flush (`CleaningMode`):** 60-second maintenance cycle flushing relays `0+1` for `30 s`, pausing `500 ms`, then flushing relays `2+3` for `30 s`—cancellable anytime via button or BLE.
- **Non-Volatile Persistence (ESP32 NVS):** Saves recipe presets, HX711 scale calibration factor, dispensing mode, `minCupWeight`, and `targetTotalMl` under the `"tea_settings"` namespace using ESP32 `Preferences`.

---

## Architecture & Engineering Highlights

- **Decoupled Manager Singletons:** Hardware-facing managers (`BluetoothManager`, `ButtonManager`, `SensorManager`, `RelayManager`, `DisplayManager`) own their respective buses/peripherals and are wired into `TeaManager` via dependency pointers in `begin()` and event callbacks (`attach*Callback()`), avoiding tight coupling and circular includes.
- **Deterministic Non-Blocking Control Loop:** `project_tea.ino` runs a cooperative `~20 ms` `loop()` polling `ButtonManager`, `SensorManager` (`500 ms` sampling interval), and `TeaManager` (`100 ms` dispensing evaluation interval) without blocking delays during brews or UI animations.
- **Clean Flat-Root C++ Organization:** One class per `.h`/`.cpp` pair in the root directory to satisfy Arduino IDE compilation rules while maintaining strict header/implementation separation and file-scoped constants in anonymous namespaces.

---

## System, State & Class Diagrams

### 1. System Block Diagram

```mermaid
flowchart LR
    subgraph Inputs["User and sensor inputs"]
        BTN["3 push-buttons<br/>GPIO 27 / 26 / 25"]
        APP["BLE mobile client<br/>JSON commands / notifications"]
        HX["HX711 load cell<br/>DT 14, CLK 13"]
        TEMP["DS18B20 temperature sensor<br/>1-Wire GPIO 4"]
    end

    subgraph ESP32["ESP32 firmware"]
        BM["ButtonManager<br/>clicks; 1+2 calib; 1+3 clean; 2+3 mL"]
        BLEM["BluetoothManager<br/>BLE GATT server"]
        SM["SensorManager<br/>0.5 s temperature + weight sampling"]
        TM["TeaManager<br/>state machine and safety controller"]
        NVS[("NVS: tea_settings<br/>recipes, scale factor, mode,<br/>cup threshold, target volume")]
        DS{"Dispensing mode"}
        WS["WeightDispensingStrategy<br/>sequential, load-cell feedback<br/>2 g tolerance; 5 min safety timeout"]
        TS["TimeDispensingStrategy<br/>priming + flow-rate timing;<br/>max 2 active; 500 ms changeover"]
        CM["CleaningMode<br/>0+1 for 30 s, then 2+3 for 30 s"]
        RM["RelayManager<br/>active-low relay control"]
        DM["DisplayManager"]
    end

    subgraph Outputs["Physical / user-facing outputs"]
        OLED["128x64 SSD1306 OLED<br/>I2C: SDA 21, SCL 22, 0x3C"]
        RELAYS["4 relay channels<br/>Tea: GPIO 18<br/>Condensed milk: GPIO 19<br/>Evaporated milk: GPIO 17<br/>Milk: GPIO 16"]
        PUMPS["Pumps / valves<br/>and liquid reservoirs"]
    end

    BTN --> BM --> TM
    APP <--> BLEM
    BLEM <--> TM
    HX --> SM
    TEMP --> SM
    SM --> TM
    SM <--> NVS
    BM <--> NVS
    TM <--> NVS

    TM -->|recipe scaled to target total mL| DS
    DS -->|weight mode| WS
    DS -->|time mode| TS
    WS --> RM
    TS --> RM
    TM --> CM --> RM
    RM --> RELAYS --> PUMPS
    TM --> DM --> OLED
    TM -->|progress, status, errors| BLEM
```

### 2. Firmware State Machine (`TeaManager`)

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> PREVIEW: first recipe-button press
    PREVIEW --> MAKING: same button again + cup present
    PREVIEW --> WAITING_FOR_CUP: confirm without cup
    WAITING_FOR_CUP --> MAKING: cup >= threshold for 1 s
    PREVIEW --> IDLE: 5 s timeout / other action
    WAITING_FOR_CUP --> IDLE: any button cancel
    MAKING --> FINISHED: strategy completes
    MAKING --> CUP_WARNING: cup removed mid-brew
    CUP_WARNING --> IDLE: dismiss / 5 s timeout
    FINISHED --> IDLE: cup removed (< 30% weight)
    IDLE --> CLEANING: buttons 1+3 held 3 s / BLE
    CLEANING --> IDLE: complete / cancel
    IDLE --> CALIBRATION: buttons 1+2 held 3 s
    CALIBRATION --> IDLE: buttons 1+2 held 3 s
    IDLE --> TARGET_ML: buttons 2+3 held 3 s
    TARGET_ML --> IDLE: button 3 save
```

### 3. Class & Design Pattern Architecture

```mermaid
classDiagram
    class TeaManager {
        -TeaState currentState
        -DispensingStrategy* activeStrategy
        -WeightDispensingStrategy weightStrategy
        -TimeDispensingStrategy timeStrategy
        -CleaningMode cleaningMode
        +begin(...)
        +update()
        +startMakingTea(recipe)
    }

    class DispensingStrategy {
        <<abstract>>
        #SensorManager* sensorMgr
        #RelayManager* relayMgr
        +begin(sensor, relay)
        +start(target)*
        +update(dispensed)* bool
        +stop()*
    }

    class WeightDispensingStrategy {
        +start(target)
        +update(dispensed) bool
        +stop()
    }

    class TimeDispensingStrategy {
        +start(target)
        +update(dispensed) bool
        +stop()
    }

    class CleaningMode {
        +begin(relay, display, ble)
        +start()
        +update() bool
        +cancel()
    }

    class RelayManager {
        +setRelay(index, on)
        +stopAll()
    }

    class SensorManager {
        +getTemperature() float
        +getWeight() float
        +zeroTare()
        +finishCalibrationWeight(grams) bool
    }

    class DisplayManager {
        +showIdleScreen(...)
        +showTeaProgressScreen(progress)
        +showCalibrationScreen(...)
    }

    class ButtonManager {
        +attachPressCallback(cb)
        +attachCleaningComboCallback(cb)
        +attachCalibrationComboCallback(cb)
        +attachTargetMlComboCallback(cb)
    }

    class BluetoothManager {
        +attachOnWriteCallback(cb)
        +attachOnConnectCallback(cb)
        +sendJSON(type, payload)
    }

    DispensingStrategy <|-- WeightDispensingStrategy
    DispensingStrategy <|-- TimeDispensingStrategy
    TeaManager *-- WeightDispensingStrategy
    TeaManager *-- TimeDispensingStrategy
    TeaManager *-- CleaningMode
    TeaManager --> DispensingStrategy : delegates
    TeaManager --> RelayManager
    TeaManager --> SensorManager
    TeaManager --> DisplayManager
    TeaManager --> ButtonManager
    TeaManager --> BluetoothManager
    DispensingStrategy --> RelayManager
    DispensingStrategy --> SensorManager
    CleaningMode --> RelayManager
    CleaningMode --> DisplayManager
    CleaningMode --> BluetoothManager
```

### Interactive Architecture Docs (`docs/` & `BLOCK_DIAGRAM.md`)

For deeper UML breakdowns (open locally in any browser—GitHub does not render `.html` files inline):

- [docs/1_class_diagram.html](docs/1_class_diagram.html) — Full class relationships & members
- [docs/2_state_machine_diagram.html](docs/2_state_machine_diagram.html) — Detailed `TeaState` transitions
- [docs/3_component_diagram.html](docs/3_component_diagram.html) — Layered component swimlanes
- [docs/4_sequence_diagram.html](docs/4_sequence_diagram.html) — End-to-end brew & telemetry sequence
- [docs/5_activity_diagram.html](docs/5_activity_diagram.html) — Dispensing decision flow
- [docs/6_deployment_diagram.html](docs/6_deployment_diagram.html) — ESP32 & peripheral deployment topology
- [BLOCK_DIAGRAM.md](BLOCK_DIAGRAM.md) — Standalone Mermaid reference & control-loop summary

---

## Technology Stack & Hardware Pinout

### Firmware & Libraries

| Layer | Technology / Library | Purpose |
| --- | --- | --- |
| **MCU & Core** | ESP32 (`arduino-esp32`), C++ | Main runtime, GPIO, I2C, 1-Wire, NVS |
| **BLE Stack** | `ESP32 BLE Arduino` (`BLEDevice`, `BLEServer`, `BLE2902`) | GATT server (`TeaMixer`, 512-byte MTU) |
| **Serialization** | `ArduinoJson` | Command parsing & telemetry serialization |
| **Persistence** | ESP32 `Preferences` (NVS) | Stored recipes, scale factor, mode, target mL |
| **Display** | `Adafruit SSD1306` + `Adafruit GFX Library` | 128x64 I2C OLED rendering & custom bitmaps |
| **Sensors** | `HX711`, `OneWire`, `DallasTemperature` | Gravimetric load cell + waterproof temp probe |
| **Input** | `OneButton` | Active-low hardware debouncing & click hooks |

### ESP32 GPIO Pinout

| Peripheral | Component | ESP32 GPIO | Notes |
| --- | --- | --- | --- |
| **Display** | SSD1306 OLED (128x64, I2C) | `GPIO 21` (SDA), `GPIO 22` (SCL) | I2C address `0x3C` |
| **Buttons** | Tactile Push Buttons (x3) | `GPIO 27` (Btn 1), `GPIO 26` (Btn 2), `GPIO 25` (Btn 3) | Active-low input |
| **Scale** | HX711 Load Cell Amplifier | `GPIO 14` (DT / DOUT), `GPIO 13` (SCK / CLK) | Calibrated via NVS |
| **Temperature** | DS18B20 1-Wire Probe | `GPIO 4` | Requires `4.7kΩ` pull-up to `3.3V` |
| **Relay Ch 0** | Pump — Tea | `GPIO 18` | Active-low (`LOW` = ON) |
| **Relay Ch 1** | Pump — Condensed Milk | `GPIO 19` | Active-low (`LOW` = ON) |
| **Relay Ch 2** | Pump — Evaporated Milk | `GPIO 17` | Active-low (`LOW` = ON) |
| **Relay Ch 3** | Pump — Milk | `GPIO 16` | Active-low (`LOW` = ON) |

> **Power Isolation Note:** Power the 4-channel relay board and liquid pumps from a dedicated `5V`/`12V` supply sharing only a common ground (`GND`) with the ESP32 to avoid voltage brownouts during pump inductive inrush.

---

## Setup & Flash to ESP32 (Arduino IDE)

1. **Install Arduino IDE & ESP32 Board Core**
   - Install [Arduino IDE](https://www.arduino.cc/en/software) (2.x recommended).
   - Open **Tools > Board > Boards Manager**, search for **`esp32`** (by Espressif Systems), and install it.
2. **Install Required Libraries**
   - Open **Sketch > Include Library > Manage Libraries...** and install:
     - `Adafruit SSD1306`
     - `Adafruit GFX Library`
     - `OneButton` (by Matthias Hertel)
     - `HX711` (by Bogdan Necula)
     - `OneWire`
     - `DallasTemperature`
     - `ArduinoJson`
   - *(Note: `BLEDevice` and `Preferences` are bundled with the ESP32 Arduino core.)*
3. **Open the Firmware Project**
   - Clone this repository and open [`project_tea.ino`](project_tea.ino) in Arduino IDE (keep all `.h` and `.cpp` files in the same root folder).
4. **Configure Board & Optional Debug Logging**
   - Select **Tools > Board > ESP32 Arduino > ESP32 Dev Module** (or your target ESP32 board) and choose the USB Serial port under **Tools > Port**.
   - In [`Config.h`](Config.h), `DEBUG_MODE` is `1` by default for `115200` baud Serial diagnostics (`[ClassName]` prefixed logs). Set `#define DEBUG_MODE 0` to strip debug logs at compile time.
5. **Compile & Upload**
   - Click **Upload** (`Ctrl+U` / `Cmd+U`). If your ESP32 board does not auto-reset, hold the **BOOT** button while "Connecting..." appears.
   - Open **Serial Monitor** at `115200` baud and verify `[TeaManager]` / `Tea Mixer Ready` output.

---

## Operation & BLE Protocol Reference

<details>
<summary><strong>Physical Button Controls & Combos</strong></summary>

| Action | Input | Behavior |
| --- | --- | --- |
| **Preview / Brew** | Press `Btn 1`, `Btn 2`, or `Btn 3` | First press previews the preset (`5 s` timeout); pressing the same button again brews (or waits for a cup). |
| **Calibration Mode** | Hold `Btn 1 + Btn 2` (`3 s`) | Enters/exits calibration. Inside calibration: **`Btn 1`** toggles empty-cup threshold capture, **`Btn 2`** toggles `Weight` ↔ `Time` mode, **`Btn 3`** tares the scale. |
| **Line Cleaning** | Hold `Btn 1 + Btn 3` (`3 s` while idle) | Runs 60 s two-phase flush (`0+1` for 30 s → `2+3` for 30 s). Any button press cancels immediately. |
| **Target Volume (mL)** | Hold `Btn 2 + Btn 3` (`3 s` while idle) | Adjusts baseline target cup size (`50–250 mL` via buttons): **`Btn 1`** (`+10 mL`), **`Btn 2`** (`-10 mL`), **`Btn 3`** saves to NVS and notifies BLE. |
| **Dismiss / Cancel** | Any button (`CUP_WARNING` / `WAITING_FOR_CUP`) | Dismisses warning or cancels pending brew. |

</details>

<details>
<summary><strong>BLE GATT Endpoints & JSON Message Types</strong></summary>

- **Device Name:** `TeaMixer`
- **Service UUID:** `3b0947a7-1654-4b40-8f26-8a21169e054b`
- **Characteristic UUID (`WRITE | NOTIFY`):** `ede453c3-a6f3-42b4-9077-77dc68fd2f73`

**Incoming Commands (`Config.h` — `BleCommand`):**
- `MAKE_TEA`, `GET_BUTTONS_INFO`, `SET_BUTTON_INFO`, `GET_DEVICE_INFO`, `GET_TEMPERATURE`, `GET_WEIGHT`, `SET_DISPENSING_MODE`, `SET_TARGET_TOTAL_ML` (`50–250` validated on command, clamped `100–1000` in setter), `START_CLEANING`, `CANCEL_CLEANING`

**Outgoing Notifications (`Config.h` — `BleResponse`):**
- `BUTTONS_INFO`, `DEVICE_INFO`, `TEMPERATURE`, `WEIGHT`
- `TEA_START`, `TEA_PROGRESS`, `TEA_FINISH`, `CUP_REMOVED`, `CUP_WARNING`
- `CLEANING_START`, `CLEANING_PROGRESS`, `CLEANING_FINISHED`, `CLEANING_CANCELLED`
- `ERROR`

</details>

---

## Project Structure

```text
project_tea/
├── project_tea.ino                  # Firmware entrypoint (setup, callbacks, 20 ms loop)
├── Config.h                         # Debug macros, hardware counts, BLE command/response constants
├── Models.h                         # TeaState, DispensingPhase, TeaRecipe, scaleRecipeToTarget(), ButtonInfo
├── TeaManager.h / .cpp              # Top-level FSM, cup safety, NVS persistence, BLE telemetry
├── DispensingStrategy.h / .cpp      # Abstract strategy base class
├── WeightDispensingStrategy.h / .cpp# Closed-loop HX711 gravimetric dispensing
├── TimeDispensingStrategy.h / .cpp  # Priming + max-2-channel flow-rate dispensing
├── CleaningMode.h / .cpp            # Two-phase 60 s pump flush controller
├── BluetoothManager.h / .cpp        # BLE GATT server (512 MTU) & JSON dispatch
├── ButtonManager.h / .cpp           # OneButton debouncing, 3 s multi-button combos, NVS presets
├── SensorManager.h / .cpp           # HX711 load cell + DS18B20 1-Wire polling & tare/calibration
├── RelayManager.h / .cpp            # Active-low 4-channel relay GPIO driver & emergency stopAll()
├── DisplayManager.h / .cpp          # 128x64 SSD1306 UI screens & PROGMEM animations
├── BLOCK_DIAGRAM.md                 # Mermaid block & state diagrams + control-loop notes
├── docs/                            # Interactive HTML UML & deployment diagrams (1..6)
└── README.md
```

---

## License

Copyright (c) 2026 Naing Htet Linn. All rights reserved.

This project and its source code are proprietary. Unauthorized copying, modification, distribution, or use of this software, in whole or in part, via any medium, is strictly prohibited without prior written permission from the author.
