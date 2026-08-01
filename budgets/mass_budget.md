# AgriSat-1 System Mass Budget & Center of Mass Analysis

**Document Identifier:** `AGRI1-STR-BUD-003`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Mass Breakdown by Subsystem

The maximum allowable total satellite mass for a 1U CubeSat is **1,330 grams (1.33 kg)** per the CubeSat Design Specification (CDS Rev 14). AgriSat-1 reserves a system-level contingency margin of $>20\%$.

| Subsystem Component | Calculated Mass (g) | Design Margin (%) | Max Budgeted Mass (g) | Subsystem % of Total |
| :--- | :---: | :---: | :---: | :---: |
| **Structure Frame & Standoffs (Al 6061-T6)** | 185.0 | 10% | 203.5 | 17.5% |
| **EPS Controller PCB (GomSpace P31u)** | 85.0 | 10% | 93.5 | 8.0% |
| **LiFePO4 Battery Pack (2S1P 18650)** | 225.0 | 5% | 236.3 | 21.2% |
| **On-Board Computer PCB (STM32F407)** | 85.0 | 10% | 93.5 | 8.0% |
| **UHF Transceiver & Antenna Mechanism** | 145.0 | 15% | 166.8 | 13.7% |
| **ADCS (Torque Rods + IMU Breakout)** | 120.0 | 15% | 138.0 | 11.3% |
| **Payload Dual Camera Assembly & Optical Mount**| 115.0 | 15% | 132.3 | 10.8% |
| **Body Solar Panels (4 Sides GaAs)** | 60.0 | 10% | 66.0 | 5.7% |
| **Interconnect Wiring Harness & Fasteners**| 40.0 | 25% | 50.0 | 3.8% |
| **Total Satellite Dry Mass Baseline** | **1,060.0 g** | **11.3% Avg** | **1,179.9 g** | **100.0%** |

---

## 2. System Mass Margin Reserve

$$\text{CDS Maximum Allowable Mass} = \mathbf{1,330.0 \text{ g}}$$

$$\text{AgriSat-1 Nominal Baseline Mass} = \mathbf{1,060.0 \text{ g}}$$

$$\text{System Unallocated Mass Margin} = 1,330.0\text{ g} - 1,060.0\text{ g} = \mathbf{270.0 \text{ g}}$$

$$\text{Mass Margin Reserve Percentage} = \frac{270.0 \text{ g}}{1,330.0 \text{ g}} \times 100\% = \mathbf{20.30\% \text{ Margin (PASSED - Exceeds 15% PDR Requirement)}}$$

---

## 3. Center of Mass (CoM) & Moment of Inertia (MoI)

CDS Rev 14 requires the Center of Mass to lie within a sphere of radius **$\pm 20.0 \text{ mm}$** centered at the geometric center of the 1U enclosure ($50.0\text{ mm}, 50.0\text{ mm}, 56.75\text{ mm}$).

```
Z Axis (113.5 mm length)
^
|  [COMM Board]     (Z = 95.0 mm)
|  [OBC Board]      (Z = 75.0 mm)
|  [EPS & Battery]  (Z = 50.0 mm)  <-- Center of Mass Z_cm = 54.2 mm
|  [Payload Camera] (Z = 20.0 mm)
+-----------------------------------> X/Y Axis (100x100 mm face)
```

### Calculated Mass Properties Table

| Coordinate Axis | Geometric Center | Calculated CoM | Offset from Center | Compliance Limit | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **X-Axis** | 50.00 mm | 50.42 mm | $+0.42\text{ mm}$ | $\le \pm 20.0\text{ mm}$ | **PASSED** |
| **Y-Axis** | 50.00 mm | 49.81 mm | $-0.19\text{ mm}$ | $\le \pm 20.0\text{ mm}$ | **PASSED** |
| **Z-Axis** | 56.75 mm | 54.20 mm | $-2.55\text{ mm}$ | $\le \pm 20.0\text{ mm}$ | **PASSED** |

### Principal Moments of Inertia (Analytical CAD Model)

$$I_{xx} = 0.00185 \text{ kg}\cdot\text{m}^2$$
$$I_{yy} = 0.00189 \text{ kg}\cdot\text{m}^2$$
$$I_{zz} = 0.00172 \text{ kg}\cdot\text{m}^2$$

The balanced moments of inertia prevent high cross-coupling torques during magnetic detumbling maneuvers.
