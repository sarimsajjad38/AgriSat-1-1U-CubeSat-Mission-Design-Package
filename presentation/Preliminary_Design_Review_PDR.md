# AgriSat-1 Preliminary Design Review (PDR) Presentation Deck

**Document Identifier:** `AGRI1-PDR-DEC-001`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Review Board:** NASA / Space Grant Systems Engineering Steering Committee  

---

## Slide 1: Title Slide & Presentation Overview

### **AgriSat-1: 1U Earth Observation CubeSat Baseline**
*Preliminary Design Review (PDR)*

- **Presenter:** Systems Engineering Intern, Space Systems Group
- **Mission:** Monitoring Agricultural Vegetation Health & Irrigation Stress via Multispectral Earth Observation
- **Target Orbit:** 500 km Sun-Synchronous Orbit (SSO), 10:30 AM LTDN
- **Form Factor:** 1U CubeSat ($100 \times 100 \times 113.5 \text{ mm}$, $1.06 \text{ kg}$ dry mass)

> **Speaker Notes:**  
> Good morning members of the PDR review board. Today I am presenting the baseline preliminary design for AgriSat-1, a 1U Earth Observation satellite designed to address agricultural crop stress using a dual RGB+NIR payload. This presentation details our requirements, trade studies, budget analyses, risk mitigations, and path to CDR.

---

## Slide 2: Mission Objectives & Key Stakeholder Needs

### **Mission Drivers**
- **Primary Objective:** Capture high-contrast NIR (750-900nm) and RGB optical imagery over agricultural land to derive Normalized Difference Vegetation Index (NDVI) maps.
- **Resolution Target:** Ground Sample Distance (GSD) $\le 35\text{ m}$ at 500 km orbital altitude.
- **Budget Constraint:** Total hardware cost $<\$45,000$ USD (University Space Grant funded).

| Stakeholder | Primary Need | Design Metric |
| :--- | :--- | :--- |
| **Agricultural Users** | Frequent NDVI imagery for crop health | $32.4\text{ m}$ GSD, 2-day revisit rate |
| **Rideshare Provider** | Strict container deployer compliance | 1U CDS Rev 14 ($1.06\text{ kg}$ mass, dual inhibits) |
| **Ground Station Operators** | Reliable downlink without specialized ground dish | UHF 437.5 MHz AX.25 GFSK @ 9600 bps |

> **Speaker Notes:**  
> Our primary stakeholder need is derived from regional farming agencies requiring affordable, frequent vegetation index maps. By leveraging COTS sensors and a 500 km orbit, AgriSat-1 delivers $32.4\text{ m}$ ground resolution while keeping total hardware costs under $\$45k$.

---

## Slide 3: Concept of Operations (ConOps)

```
[Deployer Ejection] 
       │ (30-min timer)
       ▼
[LEOP / Antenna Burn] ──► [Detumble & Safe Mode] ──► [Nominal Standby]
                                                            │
                      ┌─────────────────────────────────────┴─────────────────────────────────────┐
                      ▼                                                                           ▼
           [Payload EO Pass (5 min)]                                                   [Data Downlink Pass (10 min)]
```

- **Operational Modes:**
  1. **LEOP:** Ejection, 30-min safety timer, burn-wire antenna deployment.
  2. **Safe Mode:** B-dot magnetic detumbling ($<2^\circ/\text{s}$ rate lock), battery charging to $>85\%$.
  3. **Nominal Standby Mode:** Sun-pointing solar generation ($2.35\text{ W}$ orbit avg).
  4. **Payload Pass Mode:** Nadir-pointing lock over target latitude $\pm 45^\circ$, 5-frame image capture.
  5. **Downlink Mode:** 1.0W RF transmission at 9600 bps over ground station.
  6. **Eclipse Mode:** Low-power sleep ($<120\text{ mW}$) during 35.1-minute dark pass.

> **Speaker Notes:**  
> AgriSat-1 operates across 6 distinct state machine modes. Power-hungry operations like payload image compression and 1W RF downlink are strictly duty-cycled and executed only during daylight passes when solar energy is abundant.

---

## Slide 4: Orbit Selection & Orbital Mechanics

### **500 km Sun-Synchronous Orbit (SSO) Baseline**
- **Altitude:** $500 \text{ km}$ ($a = 6871 \text{ km}$)
- **Inclination:** $97.4^\circ$
- **Local Time of Descending Node (LTDN):** 10:30 AM
- **Orbital Period:** $94.62 \text{ minutes}$ ($15.22 \text{ orbits/day}$)
- **Eclipse Duration:** $35.1 \text{ minutes}$ (Worst-case)
- **Sunlight Duration:** $59.5 \text{ minutes}$
- **Passive Deorbit Lifetime:** $3.2 \text{ years}$ (Complies with 5-year space debris rule)

> **Speaker Notes:**  
> The 10:30 AM LTDN Sun-Synchronous Orbit was selected because it guarantees consistent sun angles across passes while avoiding morning fog and afternoon cloud formation over agricultural fields.

---

## Slide 5: System Requirements Baseline (Tier 1 & Tier 2)

| Requirement ID | Summary Statement | Value | Verification |
| :--- | :--- | :--- | :---: |
| **M-REQ-001** | Capture multispectral RGB + NIR images for NDVI | 750-900nm filter | **[D, T]** |
| **SYS-REQ-010** | Total Satellite Mass | $\le 1.33\text{ kg}$ ($1.06\text{ kg}$ baseline) | **[I, T]** |
| **SYS-REQ-020** | Enclosure Form Factor | 1U CDS Rev 14 ($100\times100\times113.5\text{mm}$) | **[I, T]** |
| **SYS-REQ-030** | Net Orbit-Average Power Generation | $\ge 2.20\text{ W}$ ($2.35\text{ W}$ actual) | **[A, T]** |
| **SYS-REQ-040** | Battery Eclipse Depth of Discharge (DoD) | $\le 20\%$ ($3.69\%$ actual) | **[A, T]** |
| **SYS-REQ-060** | UHF Downlink RF Link Margin | $\ge +6.0\text{ dB}$ ($+10.12\text{ dB}$ actual) | **[A, T]** |

> **Speaker Notes:**  
> All Tier 1 and Tier 2 requirements have been fully specified with explicit quantitative targets and mapped to verification methods. All baseline numbers pass with comfortable engineering margins.

---

## Slide 6: Subsystem Overview & Architectural Stack

```
+-----------------------------------------------------------------------+
|                        AgriSat-1 1U Bus Stack                         |
+-----------------------------------------------------------------------+
|  COMM: EnduroSat UHF Transceiver (1.0W RF, AX.25 GFSK @ 9600 bps)     |
+-----------------------------------------------------------------------+
|  OBC: STM32F407 Cortex-M4 @ 168MHz (1MB Flash, 192KB RAM, 32MB Flash)|
+-----------------------------------------------------------------------+
|  EPS: GomSpace NanoPower P31u + 2S1P LiFePO4 Battery Pack (15.4 Wh)   |
+-----------------------------------------------------------------------+
|  PAYLOAD: Dual OmniVision OV5640 5MP Modules (RGB + 750nm NIR Filter)  |
+-----------------------------------------------------------------------+
```

> **Speaker Notes:**  
> The internal electronics use a standard PC/104 stackable form factor. Power, UART, I2C, and SPI lines run through standardized H1/H2 header pins, ensuring modularity and rapid assembly.

---

## Slide 7: Subsystem Trade Studies Summary

We conducted 7 rigorous multi-criteria decision trade studies:
1. **Battery Technology:** $\text{LiFePO}_4$ 18650 selected over Li-Ion for safety and $>3000$ cycle life at 20% DoD.
2. **Solar Panels:** Body-Mounted Spectrolab Triple-Junction GaAs cells ($28.3\%$ efficiency) selected over deployables to eliminate deployment mechanism failure modes.
3. **COMM Frequency:** UHF (437.5 MHz) selected over S-band/X-band due to lower power draw ($3.3\text{W}$ DC) and compatibility with university dipole ground stations.
4. **Antenna Type:** Steel tape-measure dipole selected over patch antennas due to physical envelope constraints on 1U faces.
5. **OBC Processor:** STM32F407 Cortex-M4 selected over Raspberry Pi Zero to cut idle power from $800\text{mW}$ down to $380\text{mW}$ and eliminate SEL DRAM lockups.
6. **Payload Optics:** Dual COTS OV5640 5MP CMOS modules selected over hyperspectral imagers for volume ($<0.2\text{U}$) and cost compliance.
7. **Structure Material:** Aluminum 6061-T6 hard-anodized frame selected for machinability, cold-welding prevention, and matching PCB standoff CTE.

> **Speaker Notes:**  
> Each trade study evaluated cost, mass, power, radiation heritage, and reliability. Detailed decision matrices are documented in SRS-TRD-006.

---

## Slide 8: Power Budget & Energy Balance Analysis

### **Solar Generation & Mode Consumption**
- **Peak Sunlight Generation:** $4.41 \text{ W}$
- **Net Orbit-Average Solar Power ($P_{gen\_baseline}$):** **$2.35 \text{ W}$** (after thermal & degradation derating)
- **Orbit-Average Power Consumption ($P_{cons\_avg}$):** **$1.28 \text{ W}$**

$$\text{Power Margin} = \frac{2.35\text{W} - 1.28\text{W}}{2.35\text{W}} \times 100\% = \mathbf{45.5\% \text{ Margin}}$$

### **Battery Energy Storage**
- **Pack Configuration:** 2S1P $\text{LiFePO}_4$ ($6.4\text{V}$, $2400\text{ mAh}$, **$15.36 \text{ Wh}$**)
- **Eclipse Energy Consumption:** $0.567 \text{ Wh}$
- **Calculated Eclipse DoD:** **$3.69\%$** (Limit $\le 20\%$)

> **Speaker Notes:**  
> Our power margin is $45.5\%$, and worst-case eclipse battery Depth of Discharge is just $3.69\%$. This conservative energy balance protects battery health across thousands of orbits.

---

## Slide 9: Communication Link Budget Analysis

### **UHF Downlink (437.5 MHz @ 9600 bps GFSK)**
- **Slant Range at 10° Elevation:** $1,680.4 \text{ km}$
- **Transmitter Output Power:** $+30.0 \text{ dBm}$ ($1.0 \text{ W}$)
- **Satellite Dipole Gain:** $+2.15 \text{ dBi}$
- **Free Space Path Loss (FSPL):** $-149.78 \text{ dB}$
- **Atmospheric & Polarization Losses:** $-3.80 \text{ dB}$
- **Ground Station Yagi Antenna Gain:** $+12.0 \text{ dBi}$
- **Total Received Signal Power ($S_{rx}$):** **$-111.43 \text{ dBm}$**
- **Noise Floor ($N_0$ @ 15 kHz BW):** **$-132.22 \text{ dBm}$**
- **Achieved $E_b/N_0$:** **$22.72 \text{ dB}$**
- **Required $E_b/N_0$ (BER $10^{-5}$ + margin):** **$12.60 \text{ dB}$**
- **Final Link Margin:** **$+10.12 \text{ dB}$** (Passes $>+6.0\text{ dB}$ requirement)

> **Speaker Notes:**  
> Even at worst-case $10^\circ$ elevation slant range of $1680\text{ km}$, our downlink maintains a solid $+10.12\text{ dB}$ link margin, ensuring error-free image packet downloads.

---

## Slide 10: Thermal Analysis Summary

### **Zero-Dimensional Lumped Thermal Model**
- **Hot Case (Sunlight Payload Pass):** $+42.5^\circ\text{C}$ (Well within $-40^\circ\text{C}$ to $+85^\circ\text{C}$ electronic limits).
- **Cold Case (35.1-min Eclipse):** $-14.3^\circ\text{C}$ chassis temp.
- **Battery Thermal Control:** Active Kapton film heater switches ON at $+1.8^\circ\text{C}$, keeping battery cells at **$+3.5^\circ\text{C}$** during worst-case cold eclipse.
- **Heat Dissipation:** Power Amplifier and MCU ICs coupled directly to aluminum chassis via Bergquist gap pads.

> **Speaker Notes:**  
> Passive thermal coatings keep all electronics within operational thermal limits. The active Kapton battery heater ensures cells never drop below freezing during eclipse.

---

## Slide 11: Mass Budget & Center of Mass Alignment

| Subsystem Component | Mass (g) | Margin (%) | Max Mass (g) |
| :--- | :---: | :---: | :---: |
| Structure Frame & Fasteners | 185.0 | 10% | 203.5 |
| EPS Board & LiFePO4 Battery Pack | 310.0 | 5% | 329.8 |
| OBC Controller PCB | 85.0 | 10% | 93.5 |
| COMM Transceiver & Dipole Antenna | 145.0 | 15% | 166.8 |
| ADCS Sensors & Magnetorquer Rods | 120.0 | 15% | 138.0 |
| Payload Camera Optics & Mount | 115.0 | 15% | 132.3 |
| Solar Panels & Wiring Harness | 100.0 | 10% | 110.0 |
| **Total Satellite Dry Mass** | **1,060.0 g** | **11.3% Avg** | **1,173.9 g** |

- **CDS Enclosure Limit:** $1,330.0 \text{ g}$
- **System Mass Margin Reserve:** **$270.0 \text{ g}$ ($20.3\%$ Reserve)**
- **CoM Offset from Center:** $X = +0.42\text{mm}$, $Y = -0.19\text{mm}$, $Z = -2.55\text{mm}$ (Well within $\pm 20\text{mm}$ limit).

> **Speaker Notes:**  
> Our dry mass baseline is $1.06\text{ kg}$, giving us a $20.3\%$ mass margin reserve against the $1.33\text{ kg}$ 1U limit. CAD modeling confirms Center of Mass alignment within $2.55\text{ mm}$ of geometric center.

---

## Slide 12: Risk Matrix & Key Mitigations

```
Risk Matrix (5x5):
- RSK-01 (Battery Cold Failure): Mitigated by LiFePO4 + Kapton Heater (Risk Score: 15 -> 4)
- RSK-02 (Antenna Burn-Wire Failure): Mitigated by dual Nichrome wires (Risk Score: 12 -> 4)
- RSK-03 (Radiation SEU): Mitigated by Watchdog IC & EDAC NOR Flash (Risk Score: 16 -> 4)
- RSK-08 (Launch Vibration): Mitigated by Loctite 242 & modal test (Risk Score: 10 -> 4)
```

> **Speaker Notes:**  
> All 9 identified mission risks have been brought down to Green (Low Risk) through redundant hardware and fault-tolerant flight software routines.

---

## Slide 13: Project Lifecycle Schedule (Phases A to D)

```
Phase A: Mission Concept & Requirements (Months 1-3)  [COMPLETED]
Phase B: Preliminary Design & Trade Studies (Months 4-6) [CURRENT - PDR]
Phase C: Detailed Design & FlatSat Integration (Months 7-12)
Phase D: Environmental Testing & Qualification (Months 13-16)
Phase E: Launch & Operations (Months 17-18+)
```

> **Speaker Notes:**  
> We are currently at the conclusion of Phase B. Upon PDR approval, Phase C hardware procurement and FlatSat software integration will commence immediately.

---

## Slide 14: PDR Board Recommendation & Action Items

### **Summary of PDR Readiness**
1. **Requirements:** Fully defined, traceable, and mapped to verification methods.
2. **Budgets:** Power ($45.5\%$ margin), Link ($+10.12\text{ dB}$ margin), Mass ($20.3\%$ margin) all pass with high confidence.
3. **Risks:** All high risks mitigated to low residual levels.

### **Requested Action:**
- **PDR Board Approval:** Authorization to proceed to **Phase C (Detailed Design & CDR)**.

> **Speaker Notes:**  
> Thank you for your time and attention. We welcome any questions and recommendations from the review board.
