# AgriSat-1 System Requirements Specification (SRS)

**Document Identifier:** `AGRI1-SYS-SRS-002`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Introduction & Verification Methodology

This document specifies the complete, hierarchical requirements baseline for the **AgriSat-1** 1U Earth Observation CubeSat. Requirements are uniquely identified and categorized by subsystem and tier. Each requirement is assigned a mandatory verification method in accordance with NASA Systems Engineering standards:

- **[I] Inspection:** Visual or dimensional check against drawings, physical unit, or software manifests.
- **[D] Demonstration:** Operational qualitative verification without requiring specialized instrumentation.
- **[A] Analysis:** Verification via mathematical modeling, simulation (SPICE, MATLAB, STK, ANSYS), or budget calculations.
- **[T] Test:** Quantitative measurement under controlled environment (TVAC, vibration table, RF anechoic chamber).

---

## 2. Mission Level Requirements (Tier 1)

| Requirement ID | Statement | Rationale | Verification Method |
| :--- | :--- | :--- | :---: |
| **M-REQ-001** | The satellite shall capture multispectral optical images (RGB + Near-Infrared 750-900nm) of terrestrial agricultural areas. | Fundamental payload mission objective for NDVI calculation. | **[D, T]** |
| **M-REQ-002** | The Ground Sample Distance (GSD) of payload images shall not exceed 35 meters per pixel at a 500 km orbital altitude. | Ensures adequate spatial resolution to resolve medium-to-large crop field boundaries. | **[A]** |
| **M-REQ-003** | The satellite shall operate in a 500 km (±25 km) Sun-Synchronous Orbit (SSO) with a Local Time of Descending Node (LTDN) of 10:30 AM (±15 min). | Maintains consistent solar geometry and illumination conditions for optical radiometry. | **[A, D]** |
| **M-REQ-004** | The satellite operational lifetime shall be a minimum of 2.0 years in Low Earth Orbit without catastrophic system failure. | Ensures sufficient data collection yield for multi-season crop monitoring. | **[A]** |
| **M-REQ-005** | The mission total project hardware budget shall not exceed $45,000 USD. | Financial constraint for university space grant sponsorship. | **[I]** |

---

## 3. System Level Requirements (Tier 2)

| Requirement ID | Statement | Parent Req | Verification Method |
| :--- | :--- | :--- | :---: |
| **SYS-REQ-010** | The satellite total launch mass shall not exceed 1.33 kg, with a nominal dry mass baseline of 1.06 kg (20% mass margin). | M-REQ-004 | **[I, T]** |
| **SYS-REQ-020** | The satellite external envelope shall strictly conform to the 1U CubeSat form factor ($100.0 \times 100.0 \times 113.5\text{ mm}$ ±0.1mm) as defined in CDS Rev 14. | M-REQ-004 | **[I, T]** |
| **SYS-REQ-030** | The satellite Electrical Power System (EPS) shall generate a minimum orbit-average power of 2.20 W in Sun-Synchronous Orbit under worst-case solar beta angle conditions. | M-REQ-001 | **[A, T]** |
| **SYS-REQ-040** | The battery capacity shall support continuous nominal operations during a 35.1-minute eclipse with a Depth of Discharge (DoD) not exceeding 20%. | M-REQ-004 | **[A, T]** |
| **SYS-REQ-050** | The Attitude Determination and Control System (ADCS) shall reduce satellite angular rates to $< 2^\circ/\text{s}$ within 24 hours of deployer ejection. | M-REQ-001 | **[A, D]** |
| **SYS-REQ-060** | The communications downlink shall maintain a minimum RF link margin of 6.0 dB at 10° ground station elevation angle. | M-REQ-001 | **[A, T]** |
| **SYS-REQ-070** | The satellite shall naturally deorbit within 5.0 years after mission termination, complying with orbital debris mitigation guidelines. | M-REQ-004 | **[A]** |

---

## 4. Functional Subsystem Requirements (Tier 3)

### 4.1 On-Board Computer (OBC)

| Requirement ID | Statement | Parent Req | Verification Method |
| :--- | :--- | :--- | :---: |
| **FUNC-OBC-101** | The OBC shall host a real-time operating system (FreeRTOS) with watchdog timer reset functionality configured to trigger hardware reboot within 1.6 seconds of software lockup. | SYS-REQ-040 | **[D, T]** |
| **FUNC-OBC-102** | The OBC shall store up to 32 MB of payload imagery and housekeeping telemetry in non-volatile flash memory with Reed-Solomon error correction logic. | M-REQ-001 | **[D, T]** |
| **FUNC-OBC-103** | The OBC shall communicate with the EPS, ADCS, and COMM via isolated I2C and UART buses operating at a minimum clock speed of 100 kHz and 115,200 baud respectively. | SYS-REQ-030 | **[T]** |

### 4.2 Electrical Power System (EPS) & Solar Array

| Requirement ID | Statement | Parent Req | Verification Method |
| :--- | :--- | :--- | :---: |
| **FUNC-EPS-201** | The EPS shall provide regulated power rails at 3.3V (±2%) and 5.0V (±2%) with overcurrent protection (OCP) trip limits set to 1.5A and 2.0A respectively. | SYS-REQ-030 | **[T]** |
| **FUNC-EPS-202** | The EPS shall implement Maximum Power Point Tracking (MPPT) algorithms on all solar panel channels with a conversion efficiency $\ge 92\%$. | SYS-REQ-030 | **[A, T]** |
| **FUNC-EPS-203** | The EPS battery pack shall incorporate active Kapton film heaters configured to maintain battery temperatures between $+2^\circ\text{C}$ and $+25^\circ\text{C}$ during eclipse. | SYS-REQ-040 | **[T]** |

### 4.3 Payload Subsystem

| Requirement ID | Statement | Parent Req | Verification Method |
| :--- | :--- | :--- | :---: |
| **FUNC-PAY-301** | The optical payload shall incorporate two 5-Megapixel CMOS sensors, one equipped with a 750-900nm NIR longpass filter and one with a standard RGB Bayer filter. | M-REQ-001 | **[I, T]** |
| **FUNC-PAY-302** | The payload optical lens assembly shall have a focal length of $6.0\text{ mm}$ ($F/2.8$), achieving a minimum swath width of $30\text{ km} \times 22\text{ km}$ at 500 km altitude. | M-REQ-002 | **[A, T]** |
| **FUNC-PAY-303** | The payload processing pipeline shall execute hardware JPEG compression, reducing single-image payload file size to $< 400\text{ KB}$ prior to downlink. | M-REQ-001 | **[D, T]** |

### 4.4 Communications Subsystem (COMM)

| Requirement ID | Statement | Parent Req | Verification Method |
| :--- | :--- | :--- | :---: |
| **FUNC-COM-401** | The transceiver shall operate in the 435-438 MHz amateur satellite UHF band with an RF output power of $1.0\text{ W}$ ($+30\text{ dBm}$) into a 50 $\Omega$ load. | SYS-REQ-060 | **[T]** |
| **FUNC-COM-402** | The transceiver shall encode downlink packets using AX.25 UI frames over GFSK modulation at a selectable data rate of 9600 bps. | SYS-REQ-060 | **[D, T]** |
| **FUNC-COM-403** | The deployable UHF dipole antenna mechanism shall execute burn-wire deployment after a mandatory 30-minute timer triggered by deployer ejection switches. | SYS-REQ-020 | **[D, T]** |

---

## 5. Non-Functional & Constraint Requirements

### 5.1 Environmental & Operational Constraints

| Requirement ID | Statement | Parent Req | Verification Method |
| :--- | :--- | :--- | :---: |
| **CONS-ENV-501** | All structural and electronic components shall withstand non-operational thermal ranges from $-30^\circ\text{C}$ to $+70^\circ\text{C}$ in TVAC qualification testing. | SYS-REQ-020 | **[T]** |
| **CONS-ENV-502** | The assembled satellite structure shall exhibit a first structural natural frequency $> 90\text{ Hz}$ to avoid resonance during launch vehicle vibration environment. | SYS-REQ-020 | **[A, T]** |
| **CONS-SAF-503** | The satellite EPS shall feature two independent, series-connected physical deployment microswitches on the chassis rails to ensure zero electrical activity while containerized. | SYS-REQ-020 | **[I, T]** |

---

## 6. Requirements Verification Summary

```
Total Requirements Defined: 20
- Tier 1 Mission REQs: 5
- Tier 2 System REQs: 7
- Tier 3 Subsystem Functional REQs: 12
- Tier 4 Non-Functional / Constraints: 3

Method Breakdown:
- [A] Analysis: 8 (40%)
- [T] Test: 14 (70%)
- [D] Demonstration: 7 (35%)
- [I] Inspection: 5 (25%)
*(Note: Multiple requirements utilize dual verification methods e.g., Analysis + Test)*
```
