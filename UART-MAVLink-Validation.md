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

### 5.1 Disable ModemManager
```bash
sudo systemctl disable --now ModemManager
```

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

### 6) Validate Pi UART Mapping (Loopback Test)

This confirms /dev/ttyAMA0 maps to the Pi GPIO header UART pins.

This confirms /dev/ttyAMA0 maps to the Pi GPIO header UART pins.

### 6.1 Setup

Disconnect Pixhawk cable from the Pi.

Place a jumper between Pi pin 8 ↔ pin 10 (GPIO14 TX → GPIO15 RX).

### 6.2 Install pyserial

```bash
sudo apt update
sudo apt install -y python3-serial
```

### 6.3 Run loopback test

```bash
python3 - <<'PY'
import serial, time
ser = serial.Serial("/dev/ttyAMA0", 115200, timeout=0.5)
msg = b"LOOPTEST123\r\n"
ser.reset_input_buffer(); ser.reset_output_buffer()
ser.write(msg); ser.flush()
time.sleep(0.1)
print(ser.read(len(msg)))
ser.close()
PY
```

### Expected output:
```text
b'LOOPTEST123\r\n'
```
Remove the jumper after the test.

### 7) Confirm Raw Bytes From Pixhawk (MAVLink frames)

Reconnect TELEM2 to the Pi (TX/RX/GND), power the Pixhawk, then run:

### 7.1 Byte sniff test
```bash
sudo stty -F /dev/ttyAMA0 115200 raw -echo -ixon -ixoff
timeout 2s sudo hexdump -C /dev/ttyAMA0 | head -n 20
```
Expected:

* Non-empty hex output

* MAVLink2 frames often begin with fd ...

If output is empty:

* Re-check TELEM2 pinout/orientation

* Ensure TX/RX are crossed correctly

* Ensure FC was rebooted after param changes

### 8) Install MAVProxy + Validate Heartbeat

### 8.1 Install in a venv
```bash
sudo apt update
sudo apt install -y python3-venv
python3 -m venv ~/venv-mavproxy
source ~/venv-mavproxy/bin/activate
pip install -U pip
pip install MAVProxy
```

### 8.2 If MAVProxy errors with missing future

```bash
source ~/venv-mavproxy/bin/activate
pip install future
```

### 8.3 Run MAVProxy
```bash
~/venv-mavproxy/bin/mavproxy.py --master=/dev/ttyAMA0 --baudrate 115200
```

Expected success indicators:

* Detected vehicle ...
* online system 1
* ArduPilot banner lines (e.g., AP: ArduPlane ...)
* Parameter download count

Note: No module named 'adsb' is non-fatal (optional MAVProxy module).

You have a validated link when:

* Loopback succeeds on /dev/ttyAMA0

* Pixhawk bytes appear in the hexdump test

* MAVProxy detects vehicle + receives heartbeat

At this point, the UART companion link is ready for the next phase:
routing/bridging MAVLink telemetry from Pi → GCS (UDP/TCP).
