# SmartPump Controller — Modular Architecture Firmware

**English** | [العربية](README.ar.md)

Firmware for a smart water pump controller running on **ESP32** and **ESP8266**. It reads the tank level, drives the pump relay, protects the pump from dry running, and can be controlled from a local web dashboard or over MQTT (EMQX Cloud).

The original header-only code has been restructured into a modular, object-oriented design that follows SOLID principles and separation of concerns.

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

## 🌟 Design Highlights

1. **Separation of interface and implementation:** each module has its own header (`.h`) and implementation (`.cpp`) file.
2. **Encapsulation:** scattered globals are replaced by dedicated classes, and system state lives in a central `SystemState` object passed by reference.
3. **Maintainability and testability:** logic such as `ProtectionManager` and `LiftSensor` is isolated in its own module, which makes it easier to test separately.
4. **Dual-target support:** differences between ESP32 and ESP8266 (web libraries, TLS, LED polarity) are handled in the code. OTA updates and the sensor wire check are available on ESP32 only.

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
