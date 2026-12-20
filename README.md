# RFID Entry-Exit System for Vasant Valley School
Tap a school ID card to log attendance and laptop loans: ESP32 reader, FastAPI backend, web dashboard. For schools and makers.
```bash
cd rfid_system/backend && pip install -r requirements.txt && uvicorn main:app --reload   # use a venv, see rfid_system/GETTING_STARTED.md
```

A prototype of an RFID-based attendance, entry-exit, and laptop-borrowing system
built around the school's existing ID cards: ESP32 firmware with an RC522 reader
and TFT status display, a custom KiCad PCB, a FastAPI backend with a test suite,
and a web dashboard with optional Firebase mirroring.

[![CI](https://github.com/Kushal-Sachdeva78/RFID/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Kushal-Sachdeva78/RFID/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/github/check-runs/Kushal-Sachdeva78/RFID/main?nameFilter=Backend%20tests%20%28pytest%29&label=tests)](https://github.com/Kushal-Sachdeva78/RFID/actions/workflows/ci.yml)
[![Firmware](https://img.shields.io/badge/Firmware-ESP32%20%2B%20RC522-blue)](Main.ino)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-teal)](rfid_system/backend)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## Deployment

This repository is the earlier prototype that Kushal pitched. The system now
deployed at Vasant Valley School grew from it: the school's IT department helped
refine it for deployment and integrate it with the school's systems, the
Principal approved it, and it is used daily by 800+ students. The deployed
version holds school data, so it stays private.

## Motivation

At Vasant Valley School, attendance is marked manually by class teachers,
latecomers wait in a morning "late line" for manual strike marking, student
exits run on paper sign-out sheets, and borrowing a laptop needs a paper chit
signed across several flights of stairs. This project prototypes a replacement:
students and staff tap their existing ID cards, and the system records who
arrived, when, whether they were late, which way they are authorised to travel
home, and who is holding which laptop.

## What is in this repo

| Component | Path | What it does |
| --- | --- | --- |
| ESP32 firmware | `Main.ino` | Reads RC522 taps, keeps a real clock over NTP (with a simulated fallback), renders a status card, weekly grid, and entry/exit banner on the ILI9341 TFT, and posts each scan to the backend over Wi-Fi with retry and an offline buffer. Pin assignments match the fabricated board. |
| Backend service | `rfid_system/backend` | A FastAPI REST API covering health, roster, attendance events (entry/exit direction and second-resolution lateness), an office manual fallback, three-strike teacher notification, and laptop borrowing. Pydantic v2, timezone-aware, a swappable storage layer, role-scoped API keys, and a pytest suite. |
| Web dashboard | `rfid_system/frontend` | A static dashboard showing the roster, attendance events with direction, a gate exit-authorization banner, manual entry, and a laptop borrowing panel. Optional Firebase mirroring of manual scans. |
| PCB design | `RFID KICAD/` | Full KiCad schematic and board layout integrating the ESP32 DevKit V1, RFID reader, display, buzzer, power switch, and battery holder, with exported Gerbers in `RFID KICAD/RFID_PCB/`. |
| Hardware outputs | `hardware/` | Schematic PDF, bill of materials, KiCad ERC and DRC reports, and photos of the board and the hand-drawn wiring sketch. |

## Features

- Attendance to the second against a real clock, with the 08:05 cutoff and bus
  riders exempt from lateness. A repeat tap does not double-mark attendance.
- Entry and exit logging on a single gate reader (a per-day toggle), with the
  guard-facing display showing whether a departing student may walk, go by car,
  or take the bus.
- An office manual fallback for a forgotten or lost card, flagged manual and
  attributed to the staff member.
- Three late days in a learning cycle notify the class teacher through a
  pluggable notifier (a file/stdout default, or SMTP from environment
  variables). No credentials are committed.
- Laptop borrowing with a full state machine: a student requests, a teacher
  approves or denies, a tech-lab helper issues a numbered unit and records the
  return, and the dashboard shows outstanding loans and how long each is held.

## Hardware

| Component | Purpose |
| --- | --- |
| ESP32 DevKit V1 | Wi-Fi microcontroller running the firmware |
| RC522 RFID module (SPI) | Scans ID cards |
| ILI9341 320x240 TFT | Shows the scan result, lateness, direction, and transport authorization |
| Buzzer | Audible scan feedback |
| Custom PCB | Integrates the components (KiCad sources and Gerbers in this repo) |

The firmware pin defines match the nets on the fabricated board (RC522 SS on
GPIO14 and RST on GPIO27; TFT CS on GPIO5, DC on GPIO21, RST on GPIO22; buzzer on
GPIO15; shared SPI on GPIO18/23/19). Verify with a continuity check before
flashing a unit.

The schematic and board also include a 16x2 character LCD (DS1, WC1602A) and its
contrast potentiometer (R1); `Main.ino` has no code for that LCD.

### Board files and checks

Generated from the KiCad project in `RFID KICAD/` with `kicad-cli` from KiCad
10.0.4. The design files were last saved in KiCad 9.0 and are
unchanged.

| File | What it is |
| --- | --- |
| [`hardware/RFID_schematic.pdf`](hardware/RFID_schematic.pdf) | Schematic, vector PDF (`kicad-cli sch export pdf`) |
| [`hardware/RFID_BOM.csv`](hardware/RFID_BOM.csv) | Bill of materials: references, values, footprints, quantities (`kicad-cli sch export bom`) |
| [`hardware/kicad-erc-report.txt`](hardware/kicad-erc-report.txt) | ERC (`kicad-cli sch erc --severity-all`): 0 errors, 16 warnings |
| [`hardware/kicad-drc-report.txt`](hardware/kicad-drc-report.txt) | DRC (`kicad-cli pcb drc --severity-all --schematic-parity`): 3 errors, 27 warnings |

The checks are not clean yet. ERC: 15 of the 16 warnings concern symbol and
footprint libraries that are not in this repo or differ from KiCad's copy, and
one is a pin-type warning on the TFT's GND pin. DRC errors: the courtyards of U1
(RC522 module) and BT2 (battery holder) overlap, and the GND pads of DS1 and U2
(TFT) are not connected to the GND zone. DRC warnings: 16 silkscreen overlaps,
7 footprint libraries not in this repo, 2 isolated copper fills, 1 dangling
track and 1 field mismatch between schematic and board.

### Photos

![KiCad board layout, and the bare boards back from fabrication](hardware/photos/rfid-board.jpg)

![Hand-drawn wiring sketch: ESP32, RFID reader, TFT on SPI, LCD with a contrast potentiometer, 5 V battery and switch](hardware/photos/rfid-wiring-sketch.jpg)

## Getting started

To run the software on a laptop with no hardware, follow
[`rfid_system/GETTING_STARTED.md`](rfid_system/GETTING_STARTED.md): it covers the
backend and its tests, the dashboard, compiling the firmware with `arduino-cli`,
the laptop borrowing flow, and optional Firebase setup.

Continuous integration (`.github/workflows/ci.yml`) runs the backend tests and a
firmware compile for the ESP32 DevKit V1 on every push to `main` and on every
pull request.

## Status

Implemented in this prototype: the firmware (real clock, Wi-Fi posting, offline
buffer, corrected pins); the backend (attendance with direction and lateness,
manual fallback, three-strike notification, laptop borrowing) with a pytest
suite; the dashboard; and the complete PCB design.

Not yet done: Firebase Auth so the optional Firestore mirror can be enabled,
on-device roster caching so the gate can identify all cards while offline, and
real per-user authentication in place of the prototype role keys.

## Privacy and security

This describes the prototype's code in this repo, not the private deployed version.

- **Sample data.** The files in `rfid_system/backend/data/` are made up:
  placeholder names such as "Sample Student" with invented card UIDs, class
  teachers at `example.com` addresses, and empty attendance, laptop and loan
  files. The four cards built into `Main.ino` are synthetic too. The real
  roster and scan records belong to students currently at the school, so they
  can't be published.
- **What is stored.** JSON files in `rfid_system/backend/data/` (or
  `RFID_DATA_DIR`): the roster (card UID, name, role, class, transport, optional
  photo URL); every scan, unknown cards included (UID, time, reader, status,
  entry or exit, the person's roster details, lateness, and who recorded a manual
  entry); class teachers' names and email addresses; laptops; and loans. The
  default notifier appends three-strike alerts (name, UID, class, late dates) to
  `notifications.log`. The reader holds up to 32 unsent scans in RAM, and the
  dashboard keeps the backend URL and the staff API key in the browser's
  `localStorage`. Mirroring manual scans to Firestore is off unless a
  `firebase.config.js` is supplied.
- **Who can see it.** The read endpoints (`GET /api/roster`, `/api/logs`,
  `/api/laptops`, `/api/loans`, `/api/loans/outstanding`) need no key, and CORS
  allows any origin, so anyone who can reach the backend can read them. Device
  scans and borrow requests are open by design. Staff actions (roster upload,
  manual entry, laptop changes, every loan step after the request) need an
  `X-API-Key` for an allowed role, but only when `RFID_API_KEYS` is set; by
  default it is unset and every endpoint is open. Keys are shared per role, with
  no per-user login, rotation or expiry.
- **How long it is kept.** The code sets no retention period. There is no delete
  endpoint or clean-up job, so scans, loans and alerts stay until someone deletes
  the files.
- **How the dashboard is protected.** It has no login: it is a static page that
  shows whatever the open endpoints return. Nothing in the repo sets up HTTPS:
  the backend runs on plain `uvicorn`, the firmware posts scans without a key to
  the `http://` address in its config, and the dashboard defaults to
  `http://localhost:8000`.

## Developed by

**Kushal Sachdeva**, Vasant Valley School

More of my work: [github.com/Kushal-Sachdeva78](https://github.com/Kushal-Sachdeva78),
including [autonomous RoboCup soccer robots](https://github.com/Kushal-Sachdeva78/VVS-Ballers-RoboCup)
and [EnerJee](https://github.com/Kushal-Sachdeva78/EnerJee), a renewable energy
planning platform.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
