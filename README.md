# ATV-IT435 Alcohol Detection System — SysML Design

## Overview
A complete SysML model of an automotive embedded system designed to detect 
alcohol concentration in a driver's breath. The system continuously monitors 
alcohol levels every 10 seconds and communicates results to the Vehicle Control 
Unit (VCU) and Dashboard via CAN bus. If alcohol exceeds the legal driving limit, 
the VCU disables vehicle ignition to prevent drunk driving.

Developed as a final project for the **Codesign Methods and Tools** course  
(ATV-IT435) at **Politecnico di Torino**.

---

## System Architecture
The system integrates the following hardware modules:
- **Alcohol Sensor** — Electrochemical sensor (ME2-C2H5OH-Φ16) detecting ethanol in breath
- **Microcontroller** — Texas Instruments CC2640R2LRHBR2 (ARM Cortex-M3)
- **Sensor Conditioning** — Transimpedance amplifier circuit converting sensor current to voltage
- **Power Regulation** — LDO LM1117DT-3.3 converting 12V vehicle battery to 3.3V
- **Temperature & Humidity Module** — HDC1080 sensor for environmental compensation
- **CAN Interface** — MCP2515 controller for VCU and Dashboard communication

---

## SysML Diagrams

| Diagram | Description |
|--------|-------------|
| Use Case Diagram | System actors and interactions |
| Main Class Diagram | Top-level hardware architecture |
| Software Class Diagram | Firmware architecture on CC2640R2LRHBR2 |
| Microcontroller Class Diagram | MCU and supporting components |
| Power Regulation Class Diagram | Voltage regulation circuit |
| Sensor Conditioning Class Diagram | Signal conditioning and SPICE model |
| Temperature & Humidity Class Diagram | Environmental sensing module |
| FSM State Machine Diagram | 8-state alcohol monitoring finite state machine |
| Requirements Diagram | Electrical, functional, environmental and mechanical requirements |
| Sequence Diagram | System execution flow from ignition to CAN transmission |

---

## Key Features
- 10-second periodic alcohol monitoring cycle
- Environmental compensation for temperature and humidity effects
- CAN bus communication with VCU and Dashboard
- 8-state FSM: IDLE → INIT → READING → ENV_COMPENSATION → EVALUATE → SENDING_CAN
- SPICE simulation of sensor conditioning circuit
- Full requirements traceability (REQ001–REQ062)

---

## Tools Used
- **Visual Paradigm** — SysML modeling
- **SPICE** — Circuit simulation

---

## Repository Contents
- `/diagrams/` — All SysML diagram exports (JPG)
- `atv.vpp` — Visual Paradigm project file (editable)
- `project.xml` — XML export of the SysML model
- `report.pdf` — Full project report

---


