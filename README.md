<img src="assets/numenant-motion.svg" alt="Numenant" width="100%">

# Numenant

Local-first control and automation foundation for physical hardware domains.

Numenant separates read-only observation and planning from physical actuation. Every domain built on it shares the same core invariants: read-before-write state verification, explicit human approval before moving hardware, stale/offline telemetry rejection (never silently coerced to zero), local SQLite persistence, and auditable action logs.

---

## Domains

<img src="assets/forge.svg" alt="Forge, powered by Numenant" width="100%">

### Forge (Fabrication & Additive Manufacturing)

Local-first printer fleet control, filament calibration, and shop-floor execution built on a Rust service (`GRAIN`) backed by SQLite WAL and 700+ automated tests.

<img src="assets/forge-printers-live.png" alt="Live Forge/GRAIN printer fleet dashboard showing Bambu P1S and A1 Mini telemetry, library, queue, and Print Eye" width="100%">

- **Direct LAN printer control:** Communicates with local Bambu printers over MQTT/TLS and FTPS with live nozzle/bed telemetry, AMS slot tracking, and explicit offline/unknown state handling.
- **Safety-gated job dispatch:** Parses nozzle, filament, and build-plate requirements directly from sliced `.3mf` files and blocks job start until plate-clear and physical readiness are confirmed. Distinct job lifecycle states (`planned`, `sliced`, `reviewed`, `sent`, `printing`, `unconfirmed`, `accepted`) prevent duplicate blind dispatches.
- **Structured calibration pipeline:** Plans, slices, and tracks temperature, flow dynamics / pressure advance (`K`), flow rate, and max volumetric speed tests, presenting profile diffs for explicit review before writing to presets or printers.
- **Hardware spool tracking:** Integrates an ESP32 + HX711 load-cell Wi-Fi scale (with interrupt-safe clocked reads and consecutive-sample stability filtering) to compute net remaining filament automatically.
- **Audited MCP & assistant surface:** Exposes read/plan tooling via MCP while keeping physical actuation strictly behind human confirmation.

<img src="assets/forge-architecture.png" alt="GRAIN local-first system architecture connecting clients, approval gates, calibration, slicer, scale, and printers" width="100%">

---

<img src="assets/hearth.svg" alt="Hearth, powered by Numenant" width="100%">

### Hearth (Local Home Climate & Edge Devices)

LAN-only home climate and edge-device control running on Node 22 + SQLite, paired with an ESP32-S3 MicroPython rotary encoder controller for tactile room control without a phone or cloud round-trip.

<img src="assets/hearth-climate-ui.png" alt="Hearth local climate interface showing Living room target temperature and live local status" width="100%">

- **Verified actuation:** Reads device state before every write and verifies readback afterward. Unconfirmed writes are flagged explicitly rather than silently retried.
- **Hysteresis-guarded threshold rules:** Sensor-driven rules enforce deadbands and reject stale or offline readings so dropped telemetry never triggers actuator chatter.
- **Local protocols & schedules:** Supports local HVAC control, Matter/Thread accessories without displacing existing controllers, per-room comfort schedules with manual holds, and 24-hour local telemetry history.

---

### Grove (Cultivation)

In design. Extends the same local sensor, telemetry, and verified-actuation core to modular indoor cultivation hardware.

---

## Architecture Docs

- [Forge — Fabrication & Printer Control](docs/forge.md)
- [Hearth — Local Climate & Edge Devices](docs/hearth.md)
