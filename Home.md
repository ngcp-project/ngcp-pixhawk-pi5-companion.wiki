# Home

Welcome to the **NGCP Pixhawk ↔ Raspberry Pi 5 Companion Link (MAVLink Telemetry Pipeline)** wiki.

This wiki mirrors the **engineering playbook** in the code repository and captures the
**validated, repeatable** procedures for bringing up a **Pixhawk/Cube ↔ Raspberry Pi 5** UART link
and building a **MAVLink telemetry pipeline** for NGCP.

---

## Core objective
Validate and operationalize **Pixhawk ↔ Pi 5 MAVLink over UART (TELEM2)**, then
**route/bridge telemetry to the Ground Control Station (GCS)** (e.g., serial → UDP/TCP, logging,
diagnostics, future autonomy hooks).

---

## What this repo is for
- Repeatable bring-up and validation of MAVLink telemetry between Pixhawk and Pi 5
- Configuration + troubleshooting SOPs (FC params, Pi UART mapping, verification steps)
- Telemetry forwarding workflows to support GCS software integration

---

## Documentation (Start Here)
The short summaries live in the code repo. These wiki pages are the long-form SOPs.

Suggested reading order:
1. **MAVProxy Autostart (Pi 5 Desktop Validation)** (`MAVProxy-Autostart.md`)
2. **UART MAVLink Validation (TELEM2 ↔ Pi 5)** *(planned)* (`UART-MAVLink-Validation.md`)
3. **Quick Reference / Golden Commands** *(planned)*
4. **Troubleshooting Decision Tree** *(planned)*

---

## Current status
- ✅ UART device mapping confirmed on Pi 5 (`/dev/ttyAMA0`)
- ✅ MAVLink frames observed on TELEM2 (raw byte validation)
- ✅ MAVProxy receives heartbeat + parameters over UART (end-to-end link validated)

---

## Repo layout
- `README.md` – overview + quickstart info
- `docs/wiki/` – detailed pages intended for the GitHub Wiki (mirrored here)
- `scripts/` – helper scripts for MAVProxy validation and autostart

### Script inventory
- `scripts/install-mavproxy-autostart.sh` – installs helpers into `~/.local/bin` and creates a
  GNOME desktop autostart entry
- `scripts/ngcp-mavproxy-autostart.sh` – opens a terminal emulator and runs the telemetry helper
- `scripts/ngcp-mavproxy-telemetry.sh` – launches MAVProxy against the configured UART device

---

## Autostart MAVProxy on Pi 5 boot (desktop)
Use the helper script below to install a desktop autostart entry that launches a terminal and runs
MAVProxy for quick visual confirmation of MAVLink traffic over UART. This has been validated
against Ubuntu 24.04 LTS desktop defaults (GNOME).

```bash
./scripts/install-mavproxy-autostart.sh
```

Optional overrides (set in your shell profile or systemd user environment):
```bash
export MAVPROXY_MASTER=/dev/ttyAMA0
export MAVPROXY_BAUD=57600
export MAVPROXY_EXTRA_ARGS="--map --aircraft test"
export TERMINAL_EMULATOR=gnome-terminal
export MAVPROXY_BIN=mavproxy.py
```

---

## Contributing / Updating the SOP
If you improve a procedure or discover a new failure mode, update the Markdown in the
code repo (`docs/wiki`) and mirror it here so future engineers don’t repeat the same debugging.

---
