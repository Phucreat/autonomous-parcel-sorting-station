## Demo Video

[![Watch the Demo on YouTube](https://img.youtube.com/vi/YBnk20QLbsU/maxresdefault.jpg)](https://www.youtube.com/watch?v=YBnk20QLbsU)

> Click the image above to watch the full hardware demonstration on YouTube.
# Autonomous Parcel Sorting & Warehouse SCADA System
**End-to-End Automated E-Commerce Fulfillment Station: 2K Computer Vision Inspection, ESP32 Conveyor Control, 6-DOF 3D-Printed Robot Arm, and Real-Time Full-Stack Web SCADA**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)
![PyQt6](https://img.shields.io/badge/Desktop%20GUI-PyQt6-41CD52?logo=qt&logoColor=white)
![OpenCV](https://img.shields.io/badge/Vision-OpenCV%20%2B%20ZXing-5C3EE8?logo=opencv&logoColor=white)
![ESP32](https://img.shields.io/badge/Firmware-ESP32%20%2F%20ESP32--S3-E7352C?logo=espressif&logoColor=white)
![Docker](https://img.shields.io/badge/Deploy-Docker%20Compose-2496ED?logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-206%20Passed-4FB985)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## Overview

This project implements a complete, industrial-inspired **automated parcel sorting and warehouse management system** modeled after modern high-throughput fulfillment hubs (Shopee Express / Mega SOC workflow). It bridges **web-based e-commerce ordering**, **A7 shipping label generation**, **computer vision quality control**, **embedded conveyor & robotics automation**, and **real-time Web SCADA telemetry**.

### System Architecture

```mermaid
flowchart LR
    A[E-Commerce Web & Seller Centre<br/>FastAPI + SQLite/PostgreSQL] -->|Generate A7 Label<br/>Code128 + QR| B[Parcel on Conveyor]
    B --> C[2K Webcam Station<br/>Full-Frame Detection]
    C -->|UDP STOP Command| D[Machine Vision Pipeline<br/>ZXing QR, SIFT+RANSAC Logo,<br/>Torn Label & Damage Check]
    D -->|Query Order & Routing| E[(Supabase / Web SCADA)]
    D -->|PASS: Advance to Pickup| F[ESP32 + W5500 Conveyor<br/>IR Sensor Stop]
    D -->|REJECT: Damaged / Unreadable| G[Reject Bin<br/>End of Conveyor]
    F --> H[6-DOF Robot Arm<br/>ESP32-S3 + TMC2209 + PoE IK]
    H -->|Sort by Destination Hub| I[Regional Sorting Chutes]
    E -->|WebSocket & Trigger| J[Live Order Tracking<br/>Status: SORTED]
```

---

## Key Features & Highlights

### 1. Machine Vision Inspection Pipeline
- **Multi-Stage Parcel Verification:** Uses a 2K webcam to automatically trigger capture only when a parcel sits cleanly inside the inspection frame—preventing false triggers on empty belts or glossy light reflections.
- **High-Accuracy Barcode & Label Checks:** Decodes QR codes via **OpenCV + ZXing**, verifies brand logos using **SIFT + RANSAC** feature matching, and detects torn labels, smeared/blurry QR prints, or physical box damage.
- **Automated Conveyor Recovery:** Supports backward conveyor reversal when two parcels enter too close together, plus automatic routing to a dedicated reject bin for failed scans.

### 2. 6-DOF Robot Arm & Digital Twin
- **3D-Printed 6-Axis Manipulator:** Controlled by an **ESP32-S3** with **TMC2209** stepper drivers (`firmware/robot_arm_6dof.ino`).
- **Product-of-Exponentials (PoE) Kinematics:** Exact forward and inverse kinematics derived from the 3D CAD assembly (`hardware/cad-3d/sorting_station.step`).
- **Unified Desktop Control & Digital Twin (`PyQt6`):** Integrates live camera feeds, conveyor status, 3D station digital twin visualization, pick-and-place sequencer, and 5-step parcel journey tracking.

### 3. Full-Stack Web SCADA & E-Commerce Simulator
- **FastAPI Backend + Relational Database:** Built with SQLite persistence (Docker-ready) and optional cloud PostgreSQL/Supabase synchronization.
- **Three Integrated Portals:**
  - **Storefront (`/`)**: Customers browse items, place orders, and scan a QR code for mobile ordering.
  - **Seller Centre (`/seller`)**: Generates print-ready **A7 shipping labels** (74 × 105 mm with Code128 barcode, 2D QR code, and regional routing codes) and hands parcels over to the sorting hub.
  - **SCADA Hub (`/spx-hub`)**: Real-time WebSocket dashboard monitoring conveyor status, chute counts across regional hubs and the reject bin, plus interactive Swagger API documentation (`/docs`).

---

## Repository Structure

```text
├── firmware/                          # Embedded microcontroller firmware
│   ├── conveyor_sensor.ino            # ESP32 + W5500 UDP conveyor & IR sensor controller
│   └── robot_arm_6dof.ino             # ESP32-S3 + TMC2209 6-DOF robot arm controller
├── software/
│   ├── pc-control/                    # Desktop vision, robotics & unified station app
│   │   ├── SortingStation/            # Unified station GUI, digital twin & pick-and-place sequencer
│   │   ├── robotarm-6-axis/           # 6-DOF PoE kinematics, GUI & 3D CAD assets
│   │   └── Webcamandconveyor/         # MachineVision pipeline, UDP client & conveyor tests
│   └── web-scada/                     # FastAPI Web SCADA, E-Commerce storefront & Seller Centre
│       ├── api/                       # REST & WebSocket API endpoints
│       ├── static/                    # Frontend CSS/JS assets
│       ├── templates/                 # HTML templates (Storefront, Seller Centre, SCADA Hub)
│       ├── docker-compose.yml         # One-command containerized deployment
│       └── main.py                    # FastAPI application entry point
├── hardware/
│   ├── cad-3d/
│   │   └── sorting_station.step       # Full mechanical assembly STEP file
│   ├── schematics/
│   │   └── wiring_diagram.png         # Electrical & hardware wiring schematic
│   └── labels/
│       └── shipping_label_a7_test_qr_a4.pdf  # Printable A7 test shipping labels on A4 sheet
├── docs/
│   ├── diagrams/
│   │   ├── drawio/                    # Editable architecture, ERD, state & flow diagrams
│   │   └── png/                       # Exported system diagrams & UI previews
│   └── report/
│       └── project_report.docx        # Full engineering design report
├── media/                             # Demo videos (excluded from Git; see Releases)
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## Quick Start

### 1. Run Web SCADA & E-Commerce Simulator

#### Option A: Docker Compose (Recommended)
```bash
cd software/web-scada
cp .env.example .env
docker compose up -d
```

#### Option B: Local Python Environment
```bash
cd software/web-scada
cp .env.example .env
pip install -r requirements.txt
python seed_data.py
python -m uvicorn main:app --host 0.0.0.0 --port 8090 --reload
```

Access the interfaces in your browser:
- **E-Commerce Storefront:** `http://localhost:8090/`
- **Seller Centre (A7 Label Generator):** `http://localhost:8090/seller`
- **Warehouse SCADA Hub:** `http://localhost:8090/spx-hub`
- **API Docs (Swagger UI):** `http://localhost:8090/docs`

### 2. Run PC Control & Unified Sorting Station (Windows, Python 3.12)

Keep the internal folder layout inside `software/pc-control/` unchanged so relative paths in `SortingStation/config/station.yaml` resolve properly.

```powershell
cd software/pc-control
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r robotarm-6-axis\requirements.txt
.\.venv\Scripts\python.exe -m pip install -e "Webcamandconveyor\too\MachineVision[dev,database]"
```

Configure `Webcamandconveyor\too\MachineVision\.env` from its `.env.example` if connecting to Supabase (without it, the application runs in local mode). Launch the unified station with:

```powershell
SortingStation\run_station.bat
```

### 3. Flash Embedded Firmware
- **Conveyor & Sensor Node:** Open `firmware/conveyor_sensor.ino` in Arduino IDE / PlatformIO and flash to your **ESP32** board connected to the W5500 Ethernet module and IR sensor.
- **6-DOF Robot Arm:** Open `firmware/robot_arm_6dof.ino` and flash to your **ESP32-S3** controller driving the TMC2209 stepper drivers.

---

## Experimental Validation & Automated Testing

### Physical Conveyor Validation
Tested on the physical hardware station across real-world edge cases:
- **Empty Shiny Belt with Reflections:** Zero false triggers.
- **Standard Parcels (Dual Tracking Barcodes):** 100% PASS and QR decode accuracy.
- **Defective Parcels (Torn Labels, Torn/Blurry/Smeared QR):** 100% REJECT routed to the error bin.
- **Skewed or Oversized Parcels:** Reliably stopped and inspected within frame.
- **Back-to-Back Parcels:** Automatic conveyor reversal recovered and passed **3/3** trailing parcels.
- **PWM Speed Sweep (30 / 40 / 50):** Reliable stopping and inspection; operational setpoint locked at **PWM 40**.
- **Cloud Database Sync:** Verified `SORTED` order status updates via real database triggers.

### Automated Test Suite (**206 Tests Passed**)
- **MachineVision (`184 tests`):** Image processing algorithms, defect classification, UDP communication, simulated ESP32 auto-cycle, offline retry queue, and **52 real-conveyor replay test cases**.
- **SortingStation (`22 tests`):** Robot kinematic model, inverse kinematics (IK), and pick-and-place sequencer logic.

---

## Screenshots & Diagrams

| E-Commerce Storefront | Warehouse SCADA Hub | Hardware Wiring Schematic |
| :---: | :---: | :---: |
| ![Storefront](docs/diagrams/png/web_01_shopaa_store.png) | ![SCADA Hub](docs/diagrams/png/web_03_spx_scada.png) | ![Wiring Schematic](hardware/schematics/wiring_diagram.png) |

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
