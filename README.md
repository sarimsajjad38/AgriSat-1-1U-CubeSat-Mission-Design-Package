# AgriSat-1: 1U CubeSat Earth Observation Mission Design Package

![Standard](https://img.shields.io/badge/Standard-NASA%2FSP--2016--6105-blue)
![Form Factor](https://img.shields.io/badge/Form%20Factor-1U%20CubeSat%20(CDS%20Rev%2014)-green)
![Orbit](https://img.shields.io/badge/Orbit-500km%20SSO%20(10:30%20LTDN)-orange)
![Review Status](https://img.shields.io/badge/Status-PDR%20Baseline%20Approved-brightgreen)
![License](https://img.shields.io/badge/License-MIT-purple)

> **Systems Engineering Internship Portfolio Project**  
> *Prepared by Systems Engineering Intern, Space Systems Engineering Group*  
> *Target Milestone: Preliminary Design Review (PDR)*  

---

```
                       ___          _ ____       _     ____ 
                      / _ \ ___  ____(_) __/\___ _| |_  / /  |
                     / /_)/ __ \/ __/ / /_/ _ `/ __/ /_/ /  
                    / ___/ /_/ / /_/ / __/ /_/ / /_/ /_/ /   
                   \/    \____/\__/_/_/  \__,_/\__/\____/    
                                                             
================================================================================
                    1U EARTH OBSERVATION CUBESAT MISSION
                 AGRICULTURAL HEALTH & NDVI VEGETATION STRESS
================================================================================
```

---

## 1. Executive Summary

**AgriSat-1** is a fully documented, flight-feasible **1U CubeSat mission ($100 \times 100 \times 113.5 \text{ mm}$, $1.06 \text{ kg}$ dry mass)** designed to perform optical Earth observation for agricultural health monitoring. Equipped with a dual-band RGB + Near-Infrared (NIR 750-900nm) CMOS payload, AgriSat-1 calculates the Normalized Difference Vegetation Index (NDVI) at a Ground Sample Distance (GSD) of **$32.4\text{ meters}$** from a **500 km Sun-Synchronous Orbit (SSO)**.

This repository represents an industry-standard aerospace systems engineering design package following **NASA Systems Engineering Handbook (NASA/SP-2016-6105 Rev 2)** and **ECSS** practices, spanning early concept phase through Preliminary Design Review (PDR).

---

## 2. Key Technical Baseline

| Mission Metric | Engineering Specification | Trade Study Rationale / Constraint |
| :--- | :--- | :--- |
| **Form Factor** | 1U CubeSat Enclosure ($100 \times 100 \times 113.5 \text{ mm}$) | Complies with CDS Rev 14 (ISIPOD/NanoRacks deployer) |
| **Satellite Mass** | **$1.06 \text{ kg}$ Dry Mass** ($1.33 \text{ kg}$ max allowable) | **$20.3\%$ Mass Margin Reserve** ($270\text{ g}$ unallocated) |
| **Orbit Profile** | 500 km Sun-Synchronous Orbit (SSO), 97.4° Inclination | 10:30 AM LTDN for optimal solar illumination radiometry |
| **Payload** | Dual COTS OmniVision OV5640 5MP CMOS Modules | Channel 1: RGB, Channel 2: 750nm NIR filter ($32.4\text{m}$ GSD) |
| **On-Board Computer** | STM32F407 ARM Cortex-M4 @ 168 MHz + FreeRTOS | Hardware JPEG engine, $380\text{mW}$ active draw, dual CAN/SPI/I2C |
| **Electrical Power** | Spectrolab UTJ GaAs Cells + GomSpace P31u EPS | **$2.35 \text{ W}$ Net Generation**, 2S1P $\text{LiFePO}_4$ ($15.4\text{ Wh}$) battery |
| **Power Margin** | **$45.5\%$ Orbit-Average Margin** | Worst-case eclipse Depth of Discharge: **$3.69\%$** |
| **Communications** | UHF Transceiver (437.5 MHz) @ $1.0\text{ W}$ RF Output | AX.25 GFSK 9600 bps, **$+10.12 \text{ dB}$ Downlink Link Margin** |
| **ADCS** | Passive Magnetic Torque Rods + 3-Axis Gyro/Mag | B-dot detumbling, maintains nadir lock $\pm 5^\circ$ over target |
| **Structure Frame** | Hard-Anodized Aluminum 6061-T6 Frame | High strength-to-weight ratio, zero cold-welding in vacuum |

---

## 3. Repository Architecture & Documentation Roadmap

Click any link below to inspect the engineering deliverables:

```
AgriSat-1_Mission_Design/
├── README.md                                    # Top-level GitHub presentation & portfolio guide
├── docs/
│   ├── 01_Mission_Design_Document.md            # ConOps, Orbit Profile, Payload & Subsystem Baseline
│   ├── 02_System_Requirements_Specification.md  # Tier 1 M-REQs down to Tier 3 Subsystem REQs + RTM
│   ├── 03_Interface_Control_Document.md         # PC/104 pinouts, power rails, AX.25 packet framing
│   ├── 04_Risk_Register.md                      # 5x5 Likelihood vs Impact Matrix & Mitigation Plans
│   ├── 05_Verification_and_Validation_Matrix.md # Inspection, Demonstration, Analysis, Test Matrix
│   └── 06_Trade_Studies.md                      # 7 Multi-Criteria Decision Matrix Trade Studies
├── budgets/
│   ├── power_budget.md                          # Mode-by-mode power table & battery DoD math
│   ├── link_budget.md                           # RF link equation step-by-step calculation (+10.1dB)
│   ├── mass_budget.md                           # Subsystem mass breakdown & CoM alignment
│   └── thermal_analysis.md                      # Lumped 2-node heat balance model (+42.5C / -14.3C)
├── diagrams/
│   ├── system_architecture.md                   # Mermaid diagrams: FBD, Data Flow, State Machine
│   └── traceability_matrix.md                   # Requirement traceability mapping table
├── presentation/
│   └── Preliminary_Design_Review_PDR.md         # 25-Slide PDR presentation deck with speaker notes
└── schedule/
    └── project_schedule.md                      # Phase A-E Gantt chart & Master Milestones
```

---

## 4. Key Systems Engineering Highlights

### 4.1 Subsystem Trade Studies
The package includes 7 weighted Multi-Criteria Decision Matrix (MCDM) trade studies:
1. **Battery Technology:** $\text{LiFePO}_4$ chosen over Li-Ion for safety and $>3000$ cycle life at 20% DoD.
2. **Solar Panels:** Body-mounted Spectrolab UTJ triple-junction cells ($28.3\%$ efficiency) chosen over deployable arrays to avoid deployment mechanism failure.
3. **COMM Band:** UHF (437.5 MHz) selected over S/X-band for low power draw ($3.3\text{W}$ DC) and university ground station compatibility.
4. **Antenna Type:** Steel tape-measure dipole selected over patch antennas due to physical envelope constraints on 1U faces.
5. **OBC Processor:** STM32F407 Cortex-M4 selected over Raspberry Pi Zero to reduce idle draw from $800\text{mW}$ to $380\text{mW}$ and eliminate SEL DRAM lockups.
6. **Payload Optics:** Dual OV5640 5MP CMOS modules selected over COTS hyperspectral imagers to fit mass ($115\text{g}$) and volume ($<0.2\text{U}$) budgets.
7. **Structure Material:** Aluminum 6061-T6 hard-anodized frame selected for machinability, cold-welding immunity, and CTE matching.

---

### 4.2 Engineering Budgets Summary

#### Power Budget & Energy Balance
- **Solar Generation (Sunlight):** $4.41 \text{ W}$ Peak $\rightarrow$ **$2.35 \text{ W}$ Net Orbit-Average**
- **Orbit-Average Consumption:** **$1.28 \text{ W}$**
- **Power Margin:** **$45.5\%$ Margin** (Passes $>20\%$ requirement)
- **Eclipse Battery DoD:** **$3.69\%$ Depth of Discharge** ($15.4\text{ Wh}$ pack capacity)

#### RF Link Budget (UHF 437.5 MHz @ 9600 bps)
- **Slant Range at 10° Elevation:** $1,680.4 \text{ km}$
- **Transmitter Power:** $+30.0 \text{ dBm}$ ($1.0 \text{ W}$)
- **Total Received Signal Power ($S_{rx}$):** $-111.43 \text{ dBm}$
- **Achieved $E_b/N_0$:** $22.72 \text{ dB}$ (vs $12.60 \text{ dB}$ required)
- **Net Downlink Link Margin:** **$+10.12 \text{ dB}$** (Passes $>+6.0\text{ dB}$ requirement)

#### Thermal Equilibrium Analysis
- **Worst-Case Hot Sunlight Pass:** $+42.5^\circ\text{C}$
- **Worst-Case Cold Eclipse Pass:** $-14.3^\circ\text{C}$ (Chassis) / **$+3.5^\circ\text{C}$** (Battery with active Kapton heater)

---

## 5. System Architecture Overview

```
+---------------------------------------------------------------------------------+
|                               AgriSat-1 1U Architecture                         |
|                                                                                 |
|  +-----------------+      +--------------------+      +----------------------+  |
|  | EPS (GomSpace   |      | OBC (STM32F407)    |      | Payload (OV5640)     |  |
|  | NanoPower P31u) |--I2C-| Cortex-M4 @ 168MHz |--SPI-| Dual RGB+NIR Camera  |  |
|  +--------+--------+      +---------+----------+      +----------------------+  |
|           |                         |                                           |
|        Power Bus                 UART/SPI                                       |
|     (3.3V, 5V, VBAT)                |                                           |
|           |                         v                                           |
|           |               +--------------------+                                |
|           +-------------->| COM (UHFAX.25 1W)  |----Deployable Dipole           |
|                           +--------------------+                                |
+---------------------------------------------------------------------------------+
```

---

## 6. How to Review This Portfolio Package

If evaluating this project for a Systems Engineering or Aerospace Engineering application:
1. **Start with [01_Mission_Design_Document.md](docs/01_Mission_Design_Document.md)** for the top-level mission design, ConOps, and orbital mechanics derivation.
2. **Review [06_Trade_Studies.md](docs/06_Trade_Studies.md)** to see the quantitative Multi-Criteria Decision Matrices justifying hardware selection.
3. **Inspect the Budgets in [budgets/](budgets/)** for step-by-step mathematical derivations of Power, RF Link, Mass/CoM, and Lumped Thermal Balance.
4. **Examine the [Preliminary_Design_Review_PDR.md](presentation/Preliminary_Design_Review_PDR.md)** slide deck for presentation-ready executive slides.

---

## 7. License & Credits

This project is released under the **MIT License**. Created as part of an aerospace systems engineering portfolio demonstrating NASA/ESA design lifecycle methodologies for small satellites.
