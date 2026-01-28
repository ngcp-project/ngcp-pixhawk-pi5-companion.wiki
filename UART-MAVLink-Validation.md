# UART MAVLink Validation (TELEM2 ↔ Raspberry Pi 5)

This page is the step-by-step SOP to validate MAVLink UART communication between a Cube Orange / Cube Orange+ (ArduPilot) and a Raspberry Pi 5 (Ubuntu) using TELEM2 → Pi GPIO UART and MAVProxy.

**Target outcome:** MAVProxy prints **Detected vehicle** and receives **heartbeat + parameters** over UART.

---

## 1) Hardware Wiring

### Cube TELEM2 JST-GH 6-pin pinout
- Pin 1: +5V  
- Pin 2: **TX** (FC → external)
- Pin 3: **RX** (external → FC)
- Pin 4: CTS
- Pin 5: RTS
- Pin 6: **GND**

### Raspberry Pi 5 40-pin header (UART)
- Pin 8: **GPIO14 / TXD**
- Pin 10: **GPIO15 / RXD**
- Any GND (e.g., pin 6)

### Connect (cross TX/RX)
- **Cube TX (pin 2)** → **Pi RX (pin 10 / GPIO15)**
- **Cube RX (pin 3)** → **Pi TX (pin 8 / GPIO14)**
- **Cube GND (pin 6)** → **Pi GND**

> Do **NOT** connect Cube +5V to the Pi for this validation.

---

## 2) ArduPilot Parameters (Set in QGroundControl)

With QGC connected to the flight controller (typically via USB), set:

- `SERIAL2_PROTOCOL = MAVLink2`
- `SERIAL2_BAUD = 115200`
- `BRD_SER2_RTSCTS = Disabled (0)` ✅ **Required** for TX/RX/GND-only cables

Then **reboot / power-cycle** the flight controller.

> Why this matters: If RTS/CTS is enabled but not wired, the TELEM port can stall.

---

## 3) Raspberry Pi 5 (Ubuntu) UART Enable + Mapping

On Ubuntu Pi 5, the GPIO header UART may not be mapped by default. Apply the Pi 5 UART overlay.

### 3.1 Edit boot config

```
sudo nano /boot/firmware/config.txt
```
### 3.2 Ensure these lines exist

```
enable_uart=1
dtoverlay=disable-bt
dtoverlay=uart0-pi5
```
### 3.3 Reboot

```
sudo reboot
```
3.4 Verify UART nodes exist

```
ls -l /dev/ttyAMA* /dev/ttyS* 2>/dev/null
```
Expected: /dev/ttyAMA0 exists and will be used in this SOP.

Note: /dev/serial0 may not exist on Ubuntu Pi images. Use /dev/ttyAMA0 directly.

### 4) Linux Permissions (dialout group)

UART device nodes are typically owned by root:dialout.

### 4.1 Check current groups

```
groups
```

### 4.2 Add user to dialout (if missing) and apply immediately

```
sudo usermod -aG dialout $USER
newgrp dialout
groups
```

### 5) Recommended: Disable Serial Interference Services

Ubuntu Desktop can run services that interfere with serial ports.

```bash
sudo systemctl disable --now ModemManager
```
### 5.2 Disable serial getty on ttyAMA0 (if present)

```bash
sudo systemctl disable --now serial-getty@ttyAMA0.service
```

#5.3 Check who is using the UART

```bash
sudo lsof /dev/ttyAMA0 2>/dev/null || true
```
