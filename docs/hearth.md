<img src="../assets/hearth.svg" alt="Hearth, powered by Numenant" width="100%">

# Hearth

Local-first home climate and edge-device controller running on Node 22 + SQLite on a LAN host, paired with a physical ESP32-S3 MicroPython rotary encoder interface.

<img src="../assets/hearth-climate-ui.png" alt="Hearth local climate interface showing Living room target temperature and live local status" width="100%">

## Climate & Tactile Control

- **Hardware + LAN web parity:** Rooms can be adjusted directly from the ESP32-S3 rotary dial/display or from the local web interface with identical state semantics (power, setpoint, mode, fan speed, louver/airflow).
- **Capability-aware commands:** Queries each unit's supported modes (sleep, quiet, turbo) and surfaces unsupported settings explicitly instead of failing silently.
- **Telemetry history:** Retains 24-hour local temperature and sensor history in SQLite, tagging and excluding offline gaps from aggregates and rules.

## Schedules, Holds & Rules

- **Deterministic schedules with manual overrides:** Recurring per-room schedules respect manual adjustments via configurable temporary holds (default 1 hour, extendable up to 24 hours, or cleared early).
- **Hysteresis-guarded threshold rules:** Rules triggered by temperature or humidity thresholds enforce reset deadbands so sensor noise cannot cause rapid cycling.
- **Freshness invariant:** Stale or offline sensor readings are rejected and never trigger automated rules.
- **Matter/Thread coexistence:** Pairs Matter accessories locally without replacing existing ecosystem controllers.

## Read-Before-Write Verification

- **Verified actuation:** Every state change reads current device state first, issues the command, and confirms readback afterward.
- **Zero blind retries:** Unconfirmed commands transition to an explicit `unconfirmed` state and are logged rather than re-transmitted automatically.
- **Unified audit log:** Records every manual command, rule trigger, readback mismatch, and connectivity event locally on the host.

## Local Hosting & Access Control

- Runs entirely on a local Mac on the home network with per-user room and device access scopes (`control`, `view`, `none`).
