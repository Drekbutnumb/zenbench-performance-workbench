<div align="center">

# ZenBench — Performance Workbench

### Performance measurements with the conditions that explain them.

**Project showcase · Drekbutnumb**

Python · GTK4 · libadwaita · SQLite · Linux telemetry · polkit

[Overview](#overview) · [Engineering](#engineering-work) · [Architecture](#architecture) · [Validation](#validation)

</div>

---

![Live dashboard: aligned hardware readings and controls.](assets/live.png)

*Live dashboard: aligned hardware readings and controls.*

## Overview

A native Linux desktop workbench combining hardware telemetry, external benchmark orchestration, recorded sessions, cooling experiments, and local thermal-model logic. The target platform is an ASUS Zenbook 14X UX5401ZA.

This package presents the project without including its application source, credentials, private records, or executable build artifacts. Source access can be discussed separately with the project owner.

## Engineering work

| Area | Project scope |
| :--- | :--- |
| **Live observability** | Aligned power, temperature, clock, fan, memory, and limiting-condition views. |
| **Benchmark workflows** | Integration with Cinebench R23 through Wine, Geekbench 7, Blender, Phoronix 7-Zip, and stress-ng. |
| **Experimental records** | Sessions, samples, events, setup metadata, baselines, comparisons, and exports. |
| **Controlled experiments** | Mod Lab sequencing, cooldown stages, power sweeps, and before/after reports. |
| **Local adaptive logic** | Thermal estimation, workload classification, calibration, and a ledger of observed operating limits. |

## Design challenges

### Interpreting scores

Keep operating conditions and time-series evidence beside benchmark results.

### Separating authority

Run the desktop as the ordinary user and route privileged operations through an explicit helper protocol.

### Testing without hardware

Use fake actuators, virtual clocks, synthetic thermal plants, and temporary stores for core checks.

## Architecture

```mermaid
flowchart TD
    UI[GTK desktop] --> CORE[Recording and analysis]
    CORE --> DB[(SQLite)]
    UI --> HELPER[Privileged helper]
    HELPER --> HW[Hardware interfaces]
    HELPER --> MODEL[Local thermal model]
    UI --> BENCH[External benchmarks]
```

<details>
<summary><strong>Explore more of the interface</strong></summary>

### Sensors

![Sensors: searchable readings and observed extrema.](assets/sensors.png)

Sensors: searchable readings and observed extrema.

### Memory

![Memory: history and per-application accounting.](assets/memory.png)

Memory: history and per-application accounting.

### Mod Lab

![Mod Lab: staged experiments and power sweeps.](assets/mod-lab.png)

Mod Lab: staged experiments and power sweeps.

### Adaptive interface

![Adaptive interface: model status and calibration controls.](assets/ai.png)

Adaptive interface: model status and calibration controls.

</details>

## Validation

A source review on 2 December 2026 parsed 97 Python sources and executed 12 selected unit/simulation scripts, recording 176 passing checks. The review reproduced two measurement issues involving sampling-interval validity and transient power-limit detection. No physical benchmark, hardware tuning, or safety certification was performed during that review.

## Current boundaries

Hardware control is platform-specific. Model estimates and synthetic-plant results are distinct from measured performance gains. The identified measurement findings were documented rather than patched in that review.

[Read the technical assessment (PDF)](reports/ZenBench-Technical-Report.pdf).

## Technologies

- Python, Bash, GTK4, libadwaita, PyGObject, GLib/Gio, Pango, Cairo, and VTE.
- SQLite, JSON/JSONL, CSV, polkit/pkexec, systemd, udev, procfs/sysfs, MSR/RAPL and ACPI interfaces.
- Raw USB serial integration using termios/fcntl for optional ZenCool hardware; no pyserial dependency is assumed.
- Cinebench R23/Wine, Geekbench 7, Blender, Phoronix Test Suite/7-Zip, and stress-ng are external integrations.

## Engineering skills

- Linux desktop development and event-driven interfaces.
- Time-series sampling, telemetry visualization, data summaries, and persistent session design.
- Privilege separation, subprocess orchestration, constrained hardware-control interfaces, and recovery behavior.
- Thermal modeling with recursive least squares, workload classification, calibration, and experimental comparison.
- Simulation-based testing, virtual clocks, fake actuators, and technical reporting.

## Technical discussion

Desktop application architecture, time-series analysis, systems integration, persistent experimental data, model-based control, and reproducible testing.

For a technical interview, the project can be discussed through its domain model, architecture, trade-offs, failure handling, test strategy, and recorded limitations. Implementation access is a separate decision; this page does not promise public source availability.

[Project owner](https://github.com/Drekbutnumb) · [Existing project page](https://github.com/Drekbutnumb/zenbench) · [Presentation rights](RIGHTS.md)
