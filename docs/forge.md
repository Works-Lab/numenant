<img src="../assets/forge.svg" alt="Forge, powered by Numenant" width="100%">

# Forge

Local-first fabrication control, printer telemetry, calibration management, and spool tracking built on the Numenant architecture and backed by a local Rust service (`GRAIN`, SQLite WAL, 700+ automated tests).

<img src="../assets/forge-printers-live.png" alt="Live Forge/GRAIN printer fleet dashboard showing Bambu P1S and A1 Mini telemetry, library, queue, and Print Eye" width="100%">

## Fleet Telemetry & Edge Bridge

- **LAN protocol layer:** Connects directly to local Bambu printers via MQTT/TLS and FTPS for telemetry, job upload, and chamber monitoring without cloud dependencies.
- **Explicit unknown states:** Disconnected or silent printers report telemetry as `unknown` rather than coercing missing values to `0`, preventing false-safe thermal or readiness reads.

## Calibration Pipeline

- **End-to-end test workflows:** Plans and slices calibration matrices across temperature, flow dynamics / pressure advance (`K`), flow rate, and maximum volumetric speed.
- **Diff-reviewed writes:** Operator selection from physical test prints generates an explicit diff before writing parameters to filament presets or printer memory.

## Spool & Material Tracking

- **ESP32 + HX711 Wi-Fi scale:** Hardware load-cell scale with interrupt-protected HX711 reads and consecutive-sample stability filtering posts gross weight over LAN; Forge subtracts calibrated tare (empty spool) weight to update net remaining mass.
- **Slot & consumption ledger:** Tracks spool material, color, tare weight, AMS/printer slot assignment, and per-job consumption history.

## Gated Dispatch & QA

- **Pre-flight interlocks:** Reads nozzle diameter, material, and plate metadata from the sliced `.3mf` package and blocks print start until plate-clear and bed seating are explicitly confirmed.
- **Strict state machine:** Separates `planned`, `sliced`, `reviewed`, `sent`, `printing`, `unconfirmed`, and `accepted`. If a printer fails to acknowledge a start command, the job transitions to `unconfirmed` with a duplicate-dispatch guard rather than retrying blindly.
- **Part acceptance:** Completed prints remain unaccepted until inspected and logged with pass/fail outcome and notes.

## System Architecture

<img src="../assets/forge-architecture.png" alt="GRAIN local-first system architecture" width="100%">

## MCP & Advisory Surface

- **Read/plan separation:** Local assistants and MCP clients can inspect telemetry, calibration history, and print logs to diagnose defects (e.g., stringing, under-extrusion, adhesion failures), while physical actuation remains gated on human confirmation.
- **Evaluated feedback loop:** Operator corrections are recorded per-print or globally and only promoted into model updates after clearing held-out review checks.
