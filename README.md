# Trackim — EE304 Embedded Systems Project

## Overview
**Trackim** is an STM32-based embedded mobile robot system designed for autonomous scanning, real-time position tracking, and live visualization on a host computer. The onboard OLED interface displays real-time system status (`STATE: SCAN`), battery level, and coordinates (`X, Y`), while a Python-based **Host PC Live Map** visualizes the environment and robot trajectory.

## Team Members
* **Volkan Gün** — [@VolkanGun](https://github.com/VolkanGun)
* **[Arkadaşının Adı Soyadı]** — [@kullanici_adi](https://github.com/kullanici_adi)

## System Architecture
![System Architecture](hardware/system_architecture.png)

> *Note: See the full project proposal in [`docs/`](docs/) for detailed objectives and design specifications.*

## Key Features
* **Microcontroller Platform:** STM32-based real-time control and peripheral management
* **Onboard Display:** OLED screen showing operational state, battery status, and live `(X, Y)` position
* **Host PC Live Map:** Python visualization tool receiving live telemetry from the robot
* **Modular Hardware & Firmware:** Structured, commented embedded code with documented circuit schematics

## Repository Structure
```text
trackim-ee304/
├── src/          # STM32 firmware and embedded source code
├── hardware/     # Circuit diagrams, schematics, pinouts, and system diagram
├── pc_tools/     # Python scripts for Host PC Live Map visualization
├── docs/         # Project proposal, timeline, development logs, final report, and slides
└── README.md     # Project overview and documentation
