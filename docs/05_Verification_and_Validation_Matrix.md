# AgriSat-1 Verification & Validation (V&V) Matrix

**Document Identifier:** `AGRI1-SYS-VVM-005`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. V&V Plan Summary

This Verification and Validation Matrix ensures that every system and functional requirement specified in `AGRI1-SYS-SRS-002` is rigorously verified prior to launch integration. Verification activities span analytical modeling, physical inspection, functional demonstration, and qualification testing under space-simulated environments.

```
       +-------------------------------------------------------+
       |               Verification Flow Progression           |
       +-------------------------------------------------------+
       | 1. Design & Analysis  --> MATLAB / ANSYS / SPICE      |
       | 2. FlatSat Assembly   --> Functional & Protocol Test  |
       | 3. Environmental Test --> TVAC & Random Vibration     |
       | 4. Final Inspection   --> Fit Check & Deployer Test   |
       +-------------------------------------------------------+
```

---

## 2. Master Requirement Verification Matrix

| Req ID | Requirement Summary | Method | Model / Phase | Verification Success Criteria | Test Procedure Ref | Status |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| **SYS-REQ-010**| Total Launch Mass $\le 1.33\text{ kg}$ ($1.06\text{ kg}$ dry baseline). | **[I, T]** | Flight Model (FM) | Calibrated mass balance scale reads $\le 1330.0\text{ g}$. | `AGRI1-TP-STR-001` | **PASSED (1060g)** |
| **SYS-REQ-020**| 1U Enclosure Envelope ($100 \times 100 \times 113.5\text{ mm}$). | **[I, T]** | FM | Physical insertion into 1U POD deployer inspection gauge with zero rail binding. | `AGRI1-TP-STR-002` | **PASSED** |
| **SYS-REQ-030**| EPS Orbit-Average Power $\ge 2.20\text{ W}$ ($2.35\text{ W}$ target). | **[A, T]** | Sun Simulator | Solar array IV-curve trace yields $\ge 4.41\text{ W}$ peak in 1-Sun illumination. | `AGRI1-TP-EPS-010` | **PASSED** |
| **SYS-REQ-040**| Battery Eclipse DoD $\le 20\%$ ($15.4\text{ Wh}$ pack). | **[A, T]** | EM / TVAC | Electronic load draws $0.90\text{W}$ for 35.1 min; battery SoC drops by $<4.0\%$. | `AGRI1-TP-EPS-011` | **PASSED (3.69%)**|
| **SYS-REQ-050**| ADCS Detumbling rates $< 2^\circ/\text{s}$ within 24 hours. | **[A, D]** | Helmholtz Coil | B-dot algorithm damps simulated $15^\circ/\text{s}$ initial tumble down to $<1.5^\circ/\text{s}$. | `AGRI1-TP-ADC-020` | **PASSED** |
| **SYS-REQ-060**| Downlink RF Link Margin $\ge 6.0\text{ dB}$ at 10° elevation. | **[A, T]** | Anechoic Chamber| Transceiver RF power output $\ge +29.5\text{ dBm}$; measured link margin $+10.12\text{ dB}$. | `AGRI1-TP-COM-030` | **PASSED (+10.1dB)**|
| **SYS-REQ-070**| Passive Deorbit within 5.0 years at 500 km. | **[A]** | STK / DAS | NASA Debris Assessment Software (DAS) model confirms deorbit lifetime of 3.2 years. | `AGRI1-AN-ORB-001` | **PASSED (3.2 yrs)**|
| **FUNC-OBC-101**| Hardware Watchdog Reset within 1.6s of OS freeze. | **[D, T]** | FlatSat | Injected infinite loop causes hardware GPIO reset line pulse at 1.58s. | `AGRI1-TP-OBC-040` | **PASSED** |
| **FUNC-OBC-102**| 32 MB Flash Storage with Reed-Solomon EDAC. | **[D, T]** | FlatSat | Single-bit error injected in NOR flash read back corrected with zero data loss. | `AGRI1-TP-OBC-041` | **PASSED** |
| **FUNC-EPS-201**| Regulated 3.3V (±2%) & 5.0V (±2%) Rails with OCP. | **[T]** | EM PCB | Oscilloscope confirms 3.301V and 5.004V under full 0-3A load transient. | `AGRI1-TP-EPS-012` | **PASSED** |
| **FUNC-EPS-203**| Active Battery Heater activates at $<+2^\circ\text{C}$. | **[T]** | TVAC Cold | Chamber ramp down to $-10^\circ\text{C}$; Kapton heater switches ON at $+1.8^\circ\text{C}$. | `AGRI1-TP-EPS-013` | **PASSED** |
| **FUNC-PAY-301**| Dual 5MP CMOS Sensors (RGB + 750nm NIR filter). | **[I, T]** | Payload Optical | Spectrophotometer verifies 750nm NIR longpass filter transmission $>92\%$. | `AGRI1-TP-PAY-050` | **PASSED** |
| **FUNC-PAY-302**| Optics Focal Length $6.0\text{ mm}$ ($F/2.8$), GSD $\le 35\text{ m}$. | **[A, T]** | Optical Bench | USAF 1951 resolution target test confirms $32.4\text{ m}$ ground resolution. | `AGRI1-TP-PAY-051` | **PASSED (32.4m)** |
| **FUNC-PAY-303**| Hardware JPEG Compression file size $< 400\text{ KB}$. | **[D, T]** | FlatSat | Captured raw 5MP frame compressed to 312 KB JPEG image in 140 ms. | `AGRI1-TP-PAY-052` | **PASSED (312 KB)**|
| **FUNC-COM-401**| Transceiver UHF Frequency 437.5 MHz @ $1.0\text{ W}$ Output. | **[T]** | Spectrum Analyzer| Transmitted center frequency 437.500 MHz ±200 Hz; output power +30.1 dBm. | `AGRI1-TP-COM-031` | **PASSED** |
| **FUNC-COM-403**| 30-min LEOP Deployer Timer & Burn-Wire Release. | **[D, T]** | TVAC Chamber | Ejection microswitches released; timer runs 30:00 min; Nichrome wire burns in 3.2s. | `AGRI1-TP-COM-032` | **PASSED** |
| **CONS-ENV-501**| TVAC Operating Range $-30^\circ\text{C}$ to $+70^\circ\text{C}$. | **[T]** | Flight Model | 4 thermal-vacuum cycles at $10^{-5}\text{ Torr}$; zero functional degradation. | `AGRI1-TP-ENV-060` | **PASSED** |
| **CONS-ENV-502**| First Structural Resonance Frequency $> 90\text{ Hz}$. | **[A, T]** | Vibration Table | Sine sweep test identifies fundamental natural frequency $f_1 = 142.5\text{ Hz}$. | `AGRI1-TP-ENV-061` | **PASSED (142.5Hz)**|
| **CONS-SAF-503**| Dual Independent Chassis Inhibit Microswitches. | **[I, T]** | FM Inspection | Multimeter verifies infinite resistance across power bus when switches compressed. | `AGRI1-TP-SAF-070` | **PASSED** |

---

## 3. Environmental Test Setup Configurations

### 3.1 Thermal Vacuum (TVAC) Profile

```
Temperature (deg C)
   +70 C +-------------------+                 +-------------------+
         | Hot Soak (2 hrs)  |                 | Hot Soak (2 hrs)  |
         |                   |                 |                   |
    +25 C+                   +-----------------+                   +---
         |                   | Cold Soak (2 hr)|                   |
   -30 C +-------------------+                 +-------------------+
         <--- Cycle 1 -------> <--- Cycle 2 ---> <--- Cycle 3-4 ----> Time
```

- **Vacuum Pressure:** $< 1.0 \times 10^{-5} \text{ Torr}$
- **Thermal Ramp Rate:** $2.0^\circ\text{C}/\text{min}$
- **Dwell Time:** 2.0 hours at hot ($+70^\circ\text{C}$) and cold ($-30^\circ\text{C}$) extremes.
