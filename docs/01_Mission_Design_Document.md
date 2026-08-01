# AgriSat-1 Mission Design Document (MDD)

**Document Identifier:** `AGRI1-SYS-MDD-001`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Project Target:** Preliminary Design Review (PDR) Baseline  

---

## Document Control & Revision History

| Rev | Date | Author / Role | Summary of Changes |
| :--- | :--- | :--- | :--- |
| `0.1` | 2026-06-15 | SE Intern | Initial draft of Mission Concept and Orbit Selection. |
| `0.5` | 2026-07-10 | SE Intern | Integrated Subsystem trade-offs, EPS energy balance, and Payload specs. |
| `1.0` | 2026-08-02 | SE Intern | Finalized for Preliminary Design Review (PDR). All baseline budgets updated. |

---

## 1. Executive Summary

**AgriSat-1** is a 1U Earth Observation CubeSat ($100 \times 100 \times 113.5 \text{ mm}$, $1.06 \text{ kg}$ dry mass / $1.33 \text{ kg}$ max allowable) designed to monitor agricultural health across target farmlands. Using a dual-band RGB + Near-Infrared (NIR) CMOS imaging payload, AgriSat-1 captures Earth surface reflectance data to compute the Normalized Difference Vegetation Index (NDVI), supporting regional crop stress assessment, drought warning, and irrigation scheduling.

The satellite operates in a **500 km Sun-Synchronous Orbit (SSO)** with a 10:30 AM Local Time of Descending Node (LTDN). Powered by body-mounted Spectrolab UTJ triple-junction solar cells delivering an orbit-average generation of $2.31 \text{ W}$, AgriSat-1 communicates via a UHF (437.5 MHz) AX.25 packet radio downlink at 9.6 kbps to university ground stations.

---

## 2. Mission Concept & Stakeholder Analysis

### 2.1 Stakeholder Expectations Matrix

```
+-----------------------------------------------------------------------+
|                         AgriSat-1 Stakeholders                        |
+------------------------------------+----------------------------------+
| Primary Users: Agricultural Agencies| Sponsor: Space Grant / University|
| - Frequent NDVI maps (GSD < 35m)   | - Sub-$50k total mission cost    |
| - Low latency downlink (<48 hours) | - 1U CubeSat CDS Rev 14 compliance|
| - Standard geotiff outputs         | - Student educational outcome    |
+------------------------------------+----------------------------------+
```

| Stakeholder | Key Need / Requirement | Impact on Design Baseline |
| :--- | :--- | :--- |
| **Agricultural Researchers / Farmers** | High-contrast vegetation health index maps (NDVI). | Requires NIR filter (750-900nm) + RGB payload, GSD $\le 35\text{ m}$. |
| **Launch Provider (Rideshare)** | Compliance with standard 1U POD deployer (ISIPOD/NanoRacks). | Strict physical envelope $100 \times 100 \times 113.5\text{ mm}$, mass $\le 1.33\text{ kg}$, dual deployment switches. |
| **Ground Station Operators** | Standardized protocol, reliable RF link margin. | UHF AX.25 GFSK packet telemetry at 9600 baud, amateur satellite band allocation (437.5 MHz). |
| **Regulatory Bodies (FCC/IARU/ITU)** | Orbital debris mitigation, ITU frequency compliance. | Deorbit lifetime $< 5$ years (well under 25-year rule); ITU registration; non-interfering power levels. |

---

## 3. Concept of Operations (ConOps)

AgriSat-1 executes six distinct operational phases during its expected 2-year operational lifespan.

```
       +-------------------+
       | 1. Launch & Eject |
       +---------+---------+
                 |
                 v
       +-------------------+
       |  2. Safe / Detumble| <----+
       +---------+---------+      | (Energy Crisis / SEU)
                 |                |
                 v                |
       +-------------------+      |
       | 3. Nominal Standby| -----+
       +---------+---------+
                 |
       +---------+---------+
       |                   |
       v                   v
+--------------+    +--------------+
|4. Payload    |    |5. Data       |
|   Pass (EO)  |    |   Downlink   |
+--------------+    +--------------+
```

### 3.1 ConOps Operational Modes

1. **Launch & Ejection Phase (LEOP):**
   - Stored in containerized deployer in powered-off state. Dual inhibit microswitches open.
   - Upon ejection, burn wire deploys UHF dipole antenna after 30-minute mandatory ITU safety delay.
2. **Detumbling & Safe Mode:**
   - ADCS executes B-dot algorithm using magnetorquers to reduce tumble rates below $2^\circ/\text{sec}$.
   - EPS charges battery to $>85\%$ state of charge (SoC). OBC transmits heartbeat telemetry every 30 seconds.
3. **Nominal Standby Mode:**
   - Satellite maintains sun-pointing attitude for maximum power generation ($2.31\text{ W}$ orbit avg).
   - Sensor telemetry (battery temp, power rails, attitude logs) sampled every 10 seconds.
4. **Payload Operation Mode (EO Pass):**
   - Nadir-pointing lock engaged over target agricultural regions (e.g., latitude $\pm 45^\circ$).
   - Camera captures 5-frame burst; raw frames processed and JPEG-compressed in RAM before flash storage.
5. **Data Downlink Mode (Pass over GS):**
   - Transceiver boosts RF power to 1.0W (30 dBm).
   - Telemetry and payload image blocks downlinked at 9600 bps via GFSK AX.25 framing.
6. **Eclipse Mode:**
   - Occurs when Earth blocks solar radiation (~35 minutes per 94.6-minute orbit).
   - High-power loads (payload, transmitter) forced OFF. OBC operates in low-power sleep state (draw $< 120\text{ mW}$).

---

## 4. Orbital Mechanics & Coverage Analysis

AgriSat-1 is targeted for a rideshare insertion into a **Sun-Synchronous Orbit (SSO)**.

### 4.1 Orbital Parameters Baseline

```
Orbit Parameter Calculation Summary:
- Altitude (h): 500 km
- Radius of Earth (R_E): 6371 km -> Semi-major axis (a): 6871 km
- Circular velocity: v = sqrt(mu / a) = sqrt(3.986004418e14 / 6871000) = 7.612 km/s
- Orbital Period: T = 2 * pi * sqrt(a^3 / mu) = 5677 sec = 94.62 minutes (15.22 orbits/day)
- Inclination: i = 97.4 deg (SSO precession matches Earth rotation around Sun)
- Eclipse Duration: T_eclipse = T * (1/pi) * arcsin(R_E / (R_E + h)) = 35.1 minutes
```

| Parameter | Value | Unit | Engineering Justification |
| :--- | :--- | :--- | :--- |
| **Orbit Type** | Sun-Synchronous Orbit (SSO) | - | Constant solar illumination angle ensures consistent shadow patterns for optical NDVI measurements. |
| **Altitude ($h$)** | 500 | km | Balances ground resolution ($32\text{ m}$ GSD) with passive atmospheric deorbit lifetime (~3.2 years). |
| **Inclination ($i$)** | 97.4 | deg | Provides near-global ground coverage and sun-synchronous nodal precession. |
| **Local Time of Descending Node (LTDN)** | 10:30 AM | Local Time | Optimal balance: morning dew has evaporated, clouds are minimal, and sun elevation is high ($>45^\circ$). |
| **Orbital Period ($T$)** | 94.62 | minutes | 15.22 revolutions per solar day. |
| **Eclipse Duration ($T_{e}$)** | 35.1 | minutes | Worst-case eclipse duration used for battery sizing ($15.4\text{ Wh}$ capacity). |
| **Sunlight Duration ($T_{s}$)** | 59.5 | minutes | Net generation window per orbit. |

---

## 5. System Subsystems Architecture Baseline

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

### 5.1 Subsystem Summary Matrix

| Subsystem | Selected Component | Key Tech Spec | Primary Interface |
| :--- | :--- | :--- | :--- |
| **OBC** | Custom STM32F407VG Board | 168 MHz ARM Cortex-M4, 1MB Flash, 192KB RAM, 32MB External NOR Flash | SPI, I2C, UART, CAN |
| **EPS** | GomSpace NanoPower P31u + 2S1P LiFePO4 | 3.3V @ 5A, 5V @ 4A, 7.4V battery bus ($15.4\text{ Wh}$), MPPT converters | I2C (Telemetry / Control) |
| **Solar Panels** | Spectrolab UTJ Triple-Junction GaAs | 28.3% cell efficiency, 4 panels (Z+, Z-, Y+, Y-) body-mounted | EPS Analog ADC Inputs |
| **COMM** | UHF Transceiver (EnduroSat / Custom GFSK) | 437.5 MHz, 1.0W (+30 dBm) output, AX.25 9600 bps packet rate | UART / SPI to OBC |
| **ADCS** | Passive Magnetorquer Rods + 3-Axis Gyro/Mag | 3-axis air-core torquers ($0.2\text{ Am}^2$), MPU-9250 IMU + Photodiode Sun sensors | I2C / PWM |
| **Payload** | Dual OmniVision OV5640 5MP CMOS Modules | RGB + 750nm NIR longpass filter, $f=6.0\text{ mm}$, $F/2.8$ | SPI / DVP + I2C Control |
| **Structure** | Aluminum 6061-T6 Frame (PUM 1U Standard) | Hard-anodized rails, internal PC/104 stack standoff guides | Mechanical Fasteners |

---

## 6. Structural & Mechanical Integration

AgriSat-1 complies with the **CubeSat Design Specification (CDS) Rev 14**.

```
    +--------------------------------+
    | [Z+] Top Panel (Sun Sensors)   |
+---+--------------------------------+---+
|   |  [PC/104 PCB Stack Assembly]   |   |
|   |  - Top: COMM Transceiver Board |   |
|Y- |  - Mid-1: OBC Board            | Y+|
|   |  - Mid-2: EPS Board + Batteries|   |
|   |  - Bot: Payload & Camera Mount |   |
+---+--------------------------------+---+
    | [Z-] Bottom Panel (Camera Aperture)|
    +--------------------------------+
```

- **Dimensions:** $100.0 \times 100.0 \times 113.5 \text{ mm}$ (excluding rail overhangs).
- **Mass Breakdown Summary:**
  - Structure & Fasteners: $185\text{ g}$
  - EPS Board & LiFePO4 Battery Pack: $310\text{ g}$
  - OBC Board: $85\text{ g}$
  - COMM Board & Deployable Antenna Mechanism: $145\text{ g}$
  - ADCS Torque Rods & Sensor Breakout: $120\text{ g}$
  - Payload Dual Camera Module & Mount: $115\text{ g}$
  - Solar Panels & Wiring Harness: $100\text{ g}$
  - **Total Dry Mass:** $1,060\text{ g}$ ($1.06\text{ kg}$)
  - **Mass Margin Reserve (vs 1.33 kg max):** $270\text{ g}$ (**20.3% Margin**)

---

## 7. Open Engineering Items & TBDs (Pre-CDR Roadmap)

> [!NOTE]
> As part of the engineering development flow toward Critical Design Review (CDR), the following open trade items are scheduled for physical hardware testing:
> 1. **[TBD-COMM-01]** Measurement of deployable antenna RF pattern distortion caused by chassis ground plane proximity in anechoic chamber.
> 2. **[TBD-THERM-02]** Thermal vacuum chamber (TVAC) calibration of battery heater trigger thresholds ($0^\circ\text{C}$ turn-on, $+5^\circ\text{C}$ turn-off).
> 3. **[TBD-PAY-03]** Ground radiometric calibration of OV5640 CMOS sensor NIR vs RGB responsivity curve using calibrated integrating sphere.
