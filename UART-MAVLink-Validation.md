# UART MAVLink Validation (TELEM2 ↔ Raspberry Pi 5)

This SOP is **planned**. The goal is to provide a copy/paste, end-to-end checklist for validating
MAVLink UART communication between a Cube/Pixhawk and a Raspberry Pi 5 using **TELEM2 → Pi GPIO
UART** and MAVProxy.

## Scope (planned)
- Hardware wiring (TELEM2 pinout, Pi GPIO UART pins, TX/RX cross)
- ArduPilot serial parameters (protocol, baud, flow control)
- Pi 5 UART enablement and mapping (`/dev/ttyAMA0` with `uart0-pi5` overlay)
- Permissions (dialout group)
- Interfering services (ModemManager, serial getty)
- Raw-byte validation (hexdump/sniff test)
- MAVProxy validation (heartbeat + parameters)

## Status
- UART device mapping confirmed on Pi 5 (`/dev/ttyAMA0`)
- MAVLink frames observed on TELEM2
- MAVProxy receives heartbeat + parameters

If you need this SOP now, the short-form status and notes live in the code repo `README.md`,
and detailed procedures should be added there first (under `docs/wiki`) before mirroring here.
