# MANSOOB – Smart Water Level and Pump Controller

**MANSOOB (مَنْسوب)** is a smart controller that monitors the water level in a home tank, runs the pump automatically, and protects it from damage. It can be controlled from a local web dashboard or remotely over MQTT.

> Source code is private. Walkthrough available on request.

## Project overview

A 40-second video showing the project, its purpose and its main features.

[![Watch the project overview](https://img.youtube.com/vi/6I5V1RgiCKU/maxresdefault.jpg)](https://www.youtube.com/shorts/6I5V1RgiCKU)

## The problem

Many homes in Yemen fill a tank with an electric pump that someone has to switch on and off by hand. If nobody is watching, the tank can overflow, or the pump can keep running without water and get damaged.

## How it works

```mermaid
flowchart LR
    S[Level electrodes] --> E[ESP32 controller]
    F[Outlet water sensor] --> E
    E --> P[Pump relay]
    E --> L[LEDs and buzzer]
    E --- D[Local web dashboard]
    E <-->|MQTT over TLS| B[EMQX Cloud]
    B <--> W[Remote web interface]
```

Three electrodes in the tank are read every 2 seconds:

| Highest electrode in water | Reported level | Automatic mode |
|---|---|---|
| High (stop) | 100% | Pump stops |
| Low (refill) | 75% | No change |
| Warning | 40% | Pump starts |
| None | 10% | Pump starts and the warning buzzer sounds |

## Pump protection

| Protection | Behavior |
|---|---|
| Overflow | A full tank stops the pump in automatic and manual mode |
| Dry run | Stops and locks the pump if no water reaches the outlet in time (automatic mode) |
| Maximum run time | Stops and locks the pump when the limit is exceeded (automatic mode) |
| Uncertain readings | Unstable or impossible readings never start the pump automatically |
| Quiet hours | Optional pause for automatic pumping at night |

## Engineering highlights

- **Modular firmware:** separate modules for sensing, pump control, protection, networking, storage and updates, coordinated by one system controller.
- **Reliable sensing:** short pulses in both directions reduce electrode corrosion, and a reading counts only when both directions agree.
- **Secure updates:** over-the-air firmware is checked with a SHA-256 hash and a digital signature, and rolls back automatically if the new version cannot reach the cloud.
- **Secure connection:** MQTT over TLS with a verified certificate, and no credentials in the source code.
- **Automated releases:** GitHub Actions builds, signs and publishes each firmware version.

## Built with

ESP32 · ESP8266 · C++ · PlatformIO · MQTT (EMQX Cloud) · Supabase · GitHub Actions

## Contact

**Ahmed Qaid** · [LinkedIn](https://www.linkedin.com/in/ahmedhamood) · a.h.a.qaid@gmail.com

© 2026 Ahmed Qaid. All rights reserved.
