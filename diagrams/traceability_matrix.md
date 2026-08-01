# AgriSat-1 Requirement Traceability Matrix (RTM)

**Document Identifier:** `AGRI1-SYS-RTM-002`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-SRS-002` (System Requirements Specification)  

---

## 1. Traceability Mapping Table

```
M-REQ (Tier 1 Mission)
  └── SYS-REQ (Tier 2 System)
        └── FUNC-REQ / CONS-REQ (Tier 3 Subsystem)
              └── Subsystem Hardware/Software Allocation
                    └── Verification Test Procedure
```

| Tier 1 Mission Req | Tier 2 System Req | Tier 3 Subsystem Req | Subsystem Allocation | Verification Method | Test Reference |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **M-REQ-001** (Optical EO) | **SYS-REQ-030** (Power $\ge 2.2\text{W}$) | **FUNC-EPS-202** (MPPT $\ge 92\%$) | GomSpace P31u EPS | **[A, T]** | `AGRI1-TP-EPS-010` |
| | | **FUNC-PAY-301** (Dual CMOS RGB+NIR) | OV5640 Payload Array | **[I, T]** | `AGRI1-TP-PAY-050` |
| | | **FUNC-PAY-303** (JPEG Compression) | STM32F407 OBC Software | **[D, T]** | `AGRI1-TP-PAY-052` |
| **M-REQ-002** (GSD $\le 35\text{m}$) | **SYS-REQ-020** (1U Envelope) | **FUNC-PAY-302** ($f=6.0\text{mm}$ Optics) | Optical Optics Barrel | **[A, T]** | `AGRI1-TP-PAY-051` |
| **M-REQ-003** (500km SSO Orbit)| **SYS-REQ-070** (Deorbit $< 5\text{yr}$) | **CONS-ENV-502** (Structural $f_1>90\text{Hz}$) | Aluminum 6061 Chassis | **[A, T]** | `AGRI1-TP-ENV-061` |
| **M-REQ-004** (2-Yr Lifetime) | **SYS-REQ-010** (Mass $\le 1.33\text{kg}$) | **CONS-SAF-503** (Inhibit Microswitches)| EPS Power Rail Circuit | **[I, T]** | `AGRI1-TP-SAF-070` |
| | **SYS-REQ-040** (Eclipse DoD $\le 20\%$) | **FUNC-EPS-203** (Active Heater) | LiFePO4 Battery Pack | **[A, T]** | `AGRI1-TP-EPS-013` |
| | **SYS-REQ-050** (Detumble $< 2^\circ/\text{s}$)| **FUNC-OBC-101** (FreeRTOS Watchdog)| STM32F407 OBC Firmware| **[D, T]** | `AGRI1-TP-OBC-040` |
| **M-REQ-005** (Cost $<\$45\text{k}$) | **SYS-REQ-060** (Link Margin $\ge 6\text{dB}$)| **FUNC-COM-401** (437.5MHz 1W TRX)| EnduroSat Transceiver | **[T]** | `AGRI1-TP-COM-031` |
| | | **FUNC-COM-402** (AX.25 9600 bps) | Comm Modem Firmware | **[D, T]** | `AGRI1-TP-COM-030` |
| | | **FUNC-COM-403** (30-min Timer Release)| Comm Deployer Circuit | **[D, T]** | `AGRI1-TP-COM-032` |

---

## 2. Allocation Completeness Verification

- **Total Mission Requirements (M-REQ):** 5 (100% traced down to System & Subsystem level)
- **Total System Requirements (SYS-REQ):** 7 (100% traced to physical hardware/software units)
- **Orphan Requirements Check:** Zero un-linked requirements identified.
- **Unverified Requirements Check:** Zero un-assigned verification procedures.
