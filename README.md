# MANSOOB — SmartPump Controller Firmware

**English** | [العربية](README.ar.md)

Firmware for a smart water pump controller running on **ESP32** and **ESP8266**. It reads the tank level, drives the pump relay, protects the pump from dry running, and can be controlled from a local web dashboard or over MQTT (EMQX Cloud).

---

## 🎬 Project Overview

A 40-second video showcasing the project, its main purpose, and key functionality.

[![Watch the project overview](https://img.youtube.com/vi/6I5V1RgiCKU/maxresdefault.jpg)](https://www.youtube.com/shorts/6I5V1RgiCKU)

---

## 🏗️ Directory Structure

```text
SmartPumpController-IO-Platform/
├── platformio.ini              # PlatformIO configuration (ESP32 DevKit and ESP8266 NodeMCU)
├── include/
│   ├── Pins.h                  # GPIO pin mapping for both platforms
│   ├── Config.h                # System constants, timers, and default thresholds
│   ├── Types.h                 # Data structures (SystemState, SensorReading, enums)
│   └── secrets.example.h       # Template for the untracked secrets.h
│
├── src/
│   ├── main.cpp                # Entry point
│   ├── core/                   # SystemController: startup sequence, main loop, module wiring
│   ├── sensors/                # WaterLevelSensor (tank level) and LiftSensor (water flow at the outlet)
│   ├── pump/                   # PumpController: relay driver and run state
│   ├── protection/             # ProtectionManager: emergency timeout, quiet hours, dry-run detection
│   ├── network/                # WiFiManager (STA/AP, captive portal), MQTTManager and MQTTConfig (MQTT over TLS)
│   ├── web/                    # WebServer: local dashboard and JSON status
│   ├── indicators/             # LEDController and Buzzer (non-blocking)
│   ├── storage/                # SettingsManager: settings and event log in EEPROM
│   └── ota/                    # OTAManager: signed over-the-air updates via Supabase (ESP32 only)
│
├── docs/                       # Technical documentation
├── lib/                        # Project-specific libraries
└── test/                       # Tests
```

---

## ✨ What's New

This version replaces the old header-only firmware and changes how sensing, updates, and cloud sync work:

| Area | Before | Now |
|---|---|---|
| **Architecture** | Logic inside `.h` files with shared globals | Independent modules (`.h` + `.cpp`) coordinated by `SystemController` |
| **Level sensing** (ESP32) | Single-polarity reading | Bipolar pulsed reading, with sensor pins isolated between measurements to reduce electrode corrosion |
| **Sensor faults** | An unreliable reading could not be told apart from a valid one | Unstable and physically impossible readings are detected and never start the pump automatically |
| **Broken wires** (ESP32) | Not detected | Optional loopback check for the common and stop electrode wires |
| **OTA updates** (ESP32) | Present in the code but not enabled | Background download, hash and signature verification, and automatic rollback |
| **Cloud sync** | Oversized status messages could be cut off | Size-checked, retained status messages with automatic retry, firmware version, and sensor health |
| **Credentials** | Stored in the source code | Kept in an untracked `secrets.h` |

---

## 🔧 How It Works

### Water level

Three electrodes in the tank are read every 2 seconds:

| Highest electrode in water | Reported level | Automatic mode |
|---|---|---|
| High (stop) | 100% | Pump stops |
| Low (refill) | 75% | No change |
| Warning | 40% | Pump starts |
| None | 10% | Pump starts and the warning buzzer sounds |

On ESP32, each measurement applies a short pulse in both directions. An electrode counts as wet or dry only if both readings agree; otherwise it is marked **unstable**. ESP8266 uses a single-polarity reading.

### Pump protection

| Protection | Behavior | Default |
|---|---|---|
| Overflow | Any sign of a full tank stops the pump, in automatic and manual mode | Always on |
| Uncertain readings | The pump does not start automatically on unstable or inconsistent readings | Always on |
| Dry run | Stops and locks if no water reaches the outlet sensor within the allowed time | On, 15 seconds |
| Maximum run time | Stops and locks when the limit is exceeded | On, 1 minute |
| Quiet hours | Pauses automatic pumping during the set hours | Off (22:00–06:00) |
| Wire check | Locks in automatic mode, warns in manual mode (ESP32 only) | Off |

After a lock, fix the cause and then reset the system from the dashboard, over MQTT, or with the BOOT button.

> ⚠️ Dry-run and maximum-run-time protection apply in **automatic mode only**. Do not leave the pump unattended in manual mode.

### BOOT button (ESP32)

- **Short press:** resets the system and clears a lock.
- **Hold for 5 seconds:** clears the saved Wi-Fi network and access point password, then restarts.

### Secure OTA updates (ESP32)

1. The device checks for an update 90 seconds after boot, every 6 hours, or when requested over MQTT. It waits if the pump is running or the system is locked.
2. The firmware downloads in the background while the pump is prevented from starting.
3. The SHA-256 hash and digital signature are verified before the update is accepted.
4. If the new firmware does not reach the cloud within 5 minutes of booting, the device returns to the previous version.

---

## ☁️ MQTT Interface

The connection uses TLS with a verified CA certificate. All topics start with `smartpump/<DEVICE_UID>/`.

| Topic | Direction | Payload |
|---|---|---|
| `status` | Device → cloud | JSON state, sent on change and every 10 seconds (retained) |
| `log` | Device → cloud | Event text |
| `lwt` | Device → cloud | `ONLINE` / `OFFLINE` (retained) |
| `cmd/pump` | Cloud → device | `ON` / `OFF` (`ON` switches to manual mode) |
| `cmd/mode` | Cloud → device | `AUTO` / `MANUAL` / `TOGGLE` |
| `cmd/timer` | Cloud → device | Minutes, or `CANCEL` |
| `cmd/reset` | Cloud → device | Any |
| `cmd/settings` | Cloud → device | JSON, e.g. `{"maxMinutes": 10, "liftSec": 20, "quietEnabled": true}` |
| `cmd/wifi` | Cloud → device | `{"ssid": "...", "password": "..."}` or `FORGET` |
| `cmd/ap` | Cloud → device | `{"password": "...", "hidden": false}` |
| `cmd/buzzer` | Cloud → device | `ON` / `OFF` |
| `cmd/status` | Cloud → device | Any (requests an immediate status message) |
| `cmd/ota` | Cloud → device | Any (requests an update check, ESP32 only) |

---

## 🔌 Pin Mapping

| Function | ESP32 | ESP8266 |
|---|---|---|
| Pump relay (active LOW) | GPIO 23 | D1 |
| Common electrode | GPIO 22 | D3 |
| High electrode (stop) | GPIO 19 | D2 |
| Low electrode (refill) | GPIO 18 | D5 |
| Warning electrode | GPIO 5 | D6 |
| Outlet (lift) sensor | GPIO 17 | D7 |
| Common wire loopback | GPIO 25 | Not supported |
| Stop wire loopback | GPIO 26 | Not supported |
| System / Wi-Fi LEDs | GPIO 2 / 4 | D4 / D0 |
| Tank LEDs: normal / low / critical | GPIO 32 / 33 / 14 | TX / RX / SD2 |
| Buzzer | GPIO 16 | D8 |

The definitions are in [Pins.h](include/Pins.h).

---

## 📚 Technical Documentation

These documents are mostly in Arabic:

- [Sensor technical audit](docs/SENSOR_TECHNICAL_AUDIT.md)
- [Bipolar sensing implementation](docs/SENSOR_PHASE_2_IMPLEMENTATION.md)
- [Unstable reading investigation](docs/PHASE2_BUG_INVESTIGATION.md)
- [Sensor wire check](docs/SENSOR_WIRE_LOOPBACK.md)
- [MQTT sync architecture guide (PDF)](docs/MQTT_SYNC_ARCHITECTURE_GUIDE.pdf)

---

## 🚀 Getting Started

### 1. Prerequisites

- [VS Code](https://code.visualstudio.com/) with the **PlatformIO IDE** extension, or PlatformIO Core from the command line:
  ```bash
  pip install -U platformio
  ```
- Git
- An **ESP32 DevKit** (or **ESP8266 NodeMCU**) board and a USB cable that supports data transfer
- A USB-to-serial driver (CP210x or CH340, depending on the board) if the board does not show up as a serial port

### 2. Clone the Repository

```bash
git clone https://github.com/Ahmadsalim20/SmartPumpController-IO-Platform.git
cd SmartPumpController-IO-Platform
```

### 3. Configure Secrets (Required)

MQTT credentials are not stored in the repository. Copy the template:

```bash
cp include/secrets.example.h include/secrets.h
```

Then set your values in `include/secrets.h`:

```cpp
#define SECRET_MQTT_USERNAME  "your-mqtt-username"
#define SECRET_MQTT_PASSWORD  "your-mqtt-password"
```

> ⚠️ `include/secrets.h` is listed in `.gitignore`; never commit it. If it is missing, the build stops with an error explaining what to do.
> The signing keys (`private.pem` / `public.pem`) must not be committed either. For CI, store the private key in GitHub Secrets.

### 4. Build and Flash

Use the PlatformIO buttons in the VS Code status bar (✔ Build, → Upload), or the command line:

```bash
# Build for ESP32
pio run -e esp32dev

# Build for ESP8266
pio run -e nodemcuv2

# Flash the ESP32 and open the serial monitor
pio run -e esp32dev --target upload --target monitor

# Open the serial monitor only
pio device monitor -b 115200
```

If the port is not detected automatically, specify it: `--upload-port COM5`.

### 5. First Boot

1. After flashing, the device creates a Wi-Fi access point named **`SmartPump-Setup`**. It has no password by default, so setting one from the setup page is recommended.
2. Connect to it from a phone or computer. If the setup page (captive portal) does not open automatically, go to `http://192.168.4.1`.
3. Enter your Wi-Fi name and password. The device connects to the internet and then to the MQTT broker.
4. The sensor wire check is disabled by default. Once the two spare loopback wires are connected (ESP32 only), set `SENSOR_WIRE_CHECK_ENABLED` to `true` in `include/Config.h` and flash again. See [SENSOR_WIRE_LOOPBACK.md](docs/SENSOR_WIRE_LOOPBACK.md).

### 6. Release an OTA Update

OTA updates are supported on **ESP32 only**. Before releasing, bump `CURRENT_FIRMWARE_VERSION` in `src/ota/OTAManager.cpp` to match the tag, because devices reject any version that is not newer than the one they are running. Pushing the tag makes GitHub Actions build the firmware, sign it, and upload it to Supabase:

```bash
git tag v1.1.30
git push origin v1.1.30
```

Required repository secrets, under **Settings → Secrets and variables → Actions**:

| Secret | Description |
|---|---|
| `MQTT_USERNAME` / `MQTT_PASSWORD` | MQTT credentials written to `secrets.h` during the build |
| `SAWN_PRIVATE_KEY` | Private key used to sign the firmware |
| `SUPABASE_URL` / `SUPABASE_SERVICE_KEY` | Used to upload the binary and register the release |
| `HARDWARE_MODEL_ID` | Hardware model ID in the database |
