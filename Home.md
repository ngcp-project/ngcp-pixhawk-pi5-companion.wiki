# Home

Welcome to the **NGCP Pixhawk ↔ Raspberry Pi 5 Companion Link (MAVLink Telemetry Pipeline)** wiki.

This wiki documents the **validated, repeatable** procedures for:
1) Bringing up **MAVLink over UART (TELEM2)** between a Pixhawk/Cube flight controller and a Raspberry Pi 5 companion computer, and  
2) Building a **telemetry routing pipeline** that forwards that MAVLink stream to the **Ground Control Station (GCS)** for monitoring, logging, and future autonomy workflows.

---

## Why this exists

We validated a working end-to-end link:
- **ArduPilot** on Cube Orange(+) outputs **MAVLink2** on **TELEM2**
- Raspberry Pi 5 (Ubuntu) receives MAVLink over the **GPIO header UART**
- **MAVProxy** confirms heartbeats + parameters over UART

The purpose of capturing this as a wiki is to provide **handoff-ready SOPs** so future engineers can replicate the setup in minutes instead of re-discovering configuration pitfalls (UART mapping, permissions, flow control, etc.).

---

## What we have achieved (Known-Good Baseline)

✅ **Hardware link validated**  
- TELEM2 wired to Pi 5 GPIO UART (TX/RX/GND)

✅ **ArduPilot serial configuration validated**  
- `SERIAL2_PROTOCOL = MAVLink2`  
- `SERIAL2_BAUD = 115200`  
- `BRD_SER2_RTSCTS = Disabled` (required for TX/RX/GND-only cables)

✅ **Pi 5 Ubuntu UART mapping validated**  
- Pi 5 GPIO header UART successfully exposed as **`/dev/ttyAMA0`**
- Required boot config overlay applied: `dtoverlay=uart0-pi5`

✅ **Telemetry application-layer validation**
- MAVLink frames observed on `/dev/ttyAMA0` (raw bytes)
- MAVProxy receives heartbeat and downloads parameters

---

## Start here (Recommended reading order)

1) **UART MAVLink Validation (TELEM2 ↔ Raspberry Pi 5)**  
   The full SOP: wiring, ArduPilot params, Pi boot config, permissions, and end-to-end validation commands.

2) **Quick Reference / Golden Commands**  
   Copy/paste commands for: listing serial ports, checking boot config, byte sniffing, and launching MAVProxy.

3) **Troubleshooting Decision Tree**  
   “If you see X, do Y” workflow:
   - Permission denied
   - No `/dev/serial0`
   - Waiting for heartbeat / link down
   - No bytes on UART
   - Wrong UART device node (Pi 5 overlay issues)

4) **Telemetry Routing to GCS (Serial → UDP/TCP)** *(Next phase / in progress)*  
   How to forward MAVLink from the Pi to GCS software over the network, including recommended port conventions and validation steps.

---

## System baseline (for reproducibility)

- Flight Controller: **Cube Orange / Cube Orange+**
- Firmware: **ArduPilot** (example validated: ArduPlane 4.6.x)
- Companion computer: **Raspberry Pi 5**
- OS: **Ubuntu on Raspberry Pi 5**
- Physical link: **TELEM2 UART ↔ Pi GPIO UART**
- Cable: **TX/RX/GND only**
- Baud: **115200**
- Tooling: **MAVProxy** (venv install)

---

## Operational goal (what this enables)

UART setup is only the first milestone. The end goal is to make the Pi act as a **telemetry gateway**:

**Flight Controller (TELEM2 UART) → Raspberry Pi 5 (MAVLink endpoint/router) → GCS software (UDP/TCP/logging)**

This supports:
- Live telemetry display in GCS
- Persistent logging for post-flight analysis
- Future extensions (health monitoring, autonomy services, payload integration)

---

## Maintainers / Notes

- Keep procedures **copy/paste runnable**.
- When possible, include:
  - Expected outputs
  - “Known-good” parameter values
  - Failure modes + fixes
- Update the wiki first when new findings are discovered.

---
