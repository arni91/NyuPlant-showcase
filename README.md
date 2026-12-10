<p align="center">
  <img src="assets/banner.svg" alt="NyuPlant: a jacketed batch reactor drawn as a P&ID next to a drawing title block" width="900">
</p>

# NyuPlant™

A small batch chemical plant, simulated and engineered the way a real plant project runs: requirements, P&ID and tag lists first, then control, batch, SCADA, MES and ERP, all on free software and following ISA-88 and ISA-95.
For engineers who want to see one plant's whole automation stack, from the instrument tag up to the ERP order.

This repository is the public showcase: it shows results, layer by layer. The code is private.

## The plant

[![P&ID NYU-PID-001 rev. 0.5](assets/pid-NYU-PID-001.png)](assets/pid-NYU-PID-001.png)

P&ID NYU-PID-001 rev. 0.5 (draft), drawn to ISA-5.1 and ISO 10628. Three units: dosing of two raw materials (unit 100), a 100 L jacketed reactor with an exothermic reaction and a tempered water loop on cascade temperature control (unit 200), and transfer to the product tank (unit 300).

## What exists today

The basic engineering package and a simulated process, served over OPC UA:

| Deliverable | Content |
|---|---|
| User requirements, NYU-URS-001 v0.3 | 77 requirements in ten areas: process, control, batch, HMI, alarms, data, security, integration, availability and maintenance |
| Tag lists | 9 equipment items, 44 instruments and 16 lines; each equipment item and instrument is traced to the requirements it covers |
| P&ID NYU-PID-001 rev. 0.5 | Drawn in draw.io; also read from AutoCAD as DXF |
| DEXPI 2.0.1 file | The P&ID topology in the open exchange format, validated against the official schema |
| I/O signal list, NYU-IO-001 | 38 signals (AI, AO, DI, DO) with type and range; printable XLSX workbook |
| Process model | Dynamic mass and energy balances of tanks, dosing, reactor, jacket loop and transfer, with Arrhenius kinetics; deterministic and runs up to 100 times faster than real time |
| OPC UA server | The process model as the control sees it, as if it were the plant: one variable per I/O signal, with engineering units and range; signed and encrypted, each client trusted by its certificate; real time or step by step for automated tests; checked with 4diac FORTE as the client |

## Target architecture

Each layer is a separate process that talks to the others only through a standard interface, so any of them can be replaced.

```mermaid
flowchart TB
    ERP["ERP<br/>Odoo Community"]
    MES["Lightweight MES"]
    BATCH["ISA-88 batch manager"]
    SCADA["SCADA/HMI<br/>FUXA"]
    HIST["Historian<br/>PostgreSQL + TimescaleDB"]
    CTRL["Distributed control<br/>4diac/FORTE, OpenPLC as alternative"]
    PROC["Simulated process"]

    ERP <-->|"B2MML (ISA-95)"| MES
    MES <-->|BatchML| BATCH
    BATCH <-->|OPC UA| CTRL
    CTRL <-->|"OPC UA, MQTT"| SCADA
    CTRL -->|"OPC UA, MQTT"| HIST
    CTRL <-->|simulated I/O| PROC
```

## Status by layer

| Step | Layer | Result | Status |
|---|---|---|---|
| 1 | Engineering and process model | URS, P&ID, tag lists, DEXPI file, I/O list, process model | Done (v0.8.0) |
| 2 | Distributed control, 4diac and OPC UA | The three units controlled independently | In progress: OPC UA server of the process model done (v0.8.0) |
| 3 | ISA-88 batch manager | A BatchML recipe runs end to end | Planned |
| 4 | SCADA with FUXA | Operator screens, alarms, users | Planned |
| 5 | Historian, audit trail and batch report | Automatic batch report | Planned |
| 6 | Network zones (OPNsense) | Purdue model zones applied | Planned |
| 7 | Odoo and ISA-95 integration | ERP order to batch, consumption back in the ERP | Planned |
| 8 | Lightweight MES | Orders, genealogy and batch traceability | Planned |
| 9 | Controller swap test (OpenPLC) | Video of the complete flow | Planned |

Screenshots and short videos of each layer are added here when it is finished. No dates are promised.

## How it is built

Python 3.12 with uv, ruff, mypy and pytest, and GitHub Actions running the same checks as the local hooks. Every feature starts from a written spec traced to the user requirements, and it is built with AI coding agents, with every change reviewed by me.

## License

All rights reserved. The code is not public, and the drawings, images and videos may not be reused.
