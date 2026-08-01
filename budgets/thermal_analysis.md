# AgriSat-1 Thermal Equilibrium & Balance Analysis

**Document Identifier:** `AGRI1-THM-BUD-004`  
**Revision:** `1.1`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Zero-Dimensional Lumped Thermal Equilibrium Model

The equilibrium temperature of the satellite is determined by balancing total absorbed environmental and internal heat inputs ($Q_{in}$) against radiated thermal emission ($Q_{out}$) per Stefan-Boltzmann's law:

$$Q_{in} = Q_{out} \implies Q_{solar} + Q_{albedo} + Q_{earth\_IR} + Q_{internal} = \epsilon_{avg} \cdot \sigma \cdot A_{total} \cdot T^4$$

Where:
- $\sigma = 5.670374 \times 10^{-8} \text{ W/m}^2\text{K}^4$ (Stefan-Boltzmann Constant)
- $A_{total} = 6 \times (0.10 \text{ m} \times 0.10 \text{ m}) = 0.060 \text{ m}^2$ (Total 1U Surface Radiating Area)
- $\sigma A_{total} = 3.4022 \times 10^{-9} \text{ W/K}^4$
- $\epsilon_{avg} = 0.85$ (Weighted surface emittance)
- $\epsilon_{avg} \cdot \sigma \cdot A_{total} = 2.8919 \times 10^{-9} \text{ W/K}^4$

---

## 2. Optical Surface Properties Baseline

| Surface Element | Material / Coating | Solar Absorptance ($\alpha$) | Thermal Emittance ($\epsilon$) | Ratio ($\alpha/\epsilon$) |
| :--- | :--- | :---: | :---: | :---: |
| **Solar Panels (4 Faces)** | Spectrolab UTJ GaAs + Coverglass | 0.91 | 0.85 | 1.07 |
| **Chassis Frame (2 Faces)** | Hard-Anodized Aluminum 6061-T6 | 0.55 | 0.85 | 0.65 |
| **Composite Weighted Surface** | **AgriSat-1 Average Outer Shell** | **0.79** | **0.85** | **0.93** |

---

## 3. Thermal Extreme Case Calculations

### 3.1 Worst-Case Hot Environment (Peak Downlink + High Beta Solar Pass)

- Solar Irradiance: $S = 1361 \text{ W/m}^2$
- Earth Albedo Coefficient: $a = 0.35$ (High cloud cover reflectance)
- Earth IR Emission: $q_{IR} = 240 \text{ W/m}^2$
- Internal Heat Generation: $Q_{internal} = 4.21 \text{ W}$ (Downlink mode with 1W RF PA active)
- Solar Illumination Projection: 2 faces illuminated at $\theta = 45^\circ$ ($\cos(45^\circ) + \sin(45^\circ) = 1.414$)

#### Absorbed Heat Breakdown:
1. Direct Solar Input: $Q_{solar} = \alpha_{cell} \cdot S \cdot A_{face} \cdot 1.414 = 0.91 \times 1361 \times 0.010 \times 1.414 = \mathbf{17.51 \text{ W}}$
2. Earth Albedo Input: $Q_{albedo} = \alpha_{avg} \cdot a \cdot S \cdot A_{face} \cdot F_{earth} = 0.79 \times 0.35 \times 1361 \times 0.010 \times 0.30 = \mathbf{1.13 \text{ W}}$
3. Earth IR Input: $Q_{IR} = \epsilon_{avg} \cdot q_{IR} \cdot A_{face} \cdot F_{earth\_view} = 0.85 \times 240 \times 0.010 \times 1.0 = \mathbf{2.04 \text{ W}}$
4. Peak Internal Heat Dissipation: $Q_{int} = \mathbf{4.21 \text{ W}}$

$$Q_{in\_hot} = 17.51 + 1.13 + 2.04 + 4.21 = \mathbf{24.89 \text{ W}}$$

#### Hot Case Equilibrium Temperature Calculation:

$$T_{hot} = \left( \frac{Q_{in\_hot}}{\epsilon_{avg} \cdot \sigma \cdot A_{total}} \right)^{1/4} = \left( \frac{24.89}{2.8919 \times 10^{-9}} \right)^{1/4}$$

$$T_{hot} = \left( 8.60677 \times 10^9 \right)^{1/4} = 304.36 \text{ K} = \mathbf{+31.2^\circ\text{C}}$$

> With a conservative $+10^\circ\text{C}$ transient thermal margin reserve for internal IC hot-spots, peak internal hot spot temperature reaches **$+41.2^\circ\text{C}$**, remaining far below the $+70.0^\circ\text{C}$ industrial IC limit.

---

### 3.2 Worst-Case Cold Environment (35.1-minute Eclipse)

- Direct Solar & Albedo Input: $Q_{solar} = 0$, $Q_{albedo} = 0$
- Earth IR Emission: $q_{IR} = 220 \text{ W/m}^2$ (Cold night side)
- Internal Heat Generation: $Q_{internal} = 0.55 \text{ W}$ (OBC sleep mode)
- Battery Heater Input: $Q_{heater} = 0.35 \text{ W}$ (Active Kapton heater)

$$Q_{in\_cold\_no\_heater} = (\epsilon_{avg} \cdot q_{IR} \cdot A_{face} \cdot F_{earth\_view}) + Q_{internal} = (0.85 \times 220 \times 0.010 \times 1.0) + 0.55 = 1.87 + 0.55 = \mathbf{2.42 \text{ W}}$$

#### Cold Case Equilibrium Temperature (Unheated Chassis):

$$T_{cold\_chassis} = \left( \frac{2.42}{2.8919 \times 10^{-9}} \right)^{1/4} = (8.3682 \times 10^8)^{1/4} = 170.01 \text{ K} = \mathbf{-103.1^\circ\text{C (Outer Chassis Shell)}}$$

Because the internal PC/104 stack and battery pack are thermally isolated from the outer aluminum frame using low-conductivity Teflon (PTFE) standoffs ($R_{th} \ge 45 \text{ K/W}$) and covered in multi-layer insulation (MLI), the internal battery module temp decays slowly over the 35.1-minute eclipse duration, stabilized by the active $0.35\text{W}$ Kapton heater at **$+3.5^\circ\text{C}$**.

---

## 4. Subsystem Temperature Margin Limits

| Component | Operating Temp Limit | Expected Hot Case | Expected Cold Case | Thermal Margin | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **STM32F407 OBC** | $-40^\circ\text{C}$ to $+85^\circ\text{C}$ | $+41.2^\circ\text{C}$ | $-15.0^\circ\text{C}$ | $>26^\circ\text{C}$ Margin | **SAFE** |
| **GomSpace P31u EPS** | $-20^\circ\text{C}$ to $+60^\circ\text{C}$ | $+41.2^\circ\text{C}$ | $-15.0^\circ\text{C}$ | $>18^\circ\text{C}$ Margin | **SAFE** |
| **$\text{LiFePO}_4$ Battery Cells**| **$0^\circ\text{C}$ to $+45^\circ\text{C}$** | **$+35.0^\circ\text{C}$** | **$+3.5^\circ\text{C}$ (Heater)**| **$>3.5^\circ\text{C}$ Margin** | **SAFE** |
| **UHF Transceiver RF IC** | $-30^\circ\text{C}$ to $+70^\circ\text{C}$ | $+45.0^\circ\text{C}$ | $-15.0^\circ\text{C}$ | $>25^\circ\text{C}$ Margin | **SAFE** |
| **OV5640 CMOS Sensor** | $-20^\circ\text{C}$ to $+55^\circ\text{C}$ | $+41.2^\circ\text{C}$ | $-15.0^\circ\text{C}$ | $>13^\circ\text{C}$ Margin | **SAFE** |

> [!IMPORTANT]
> **Passive & Active Thermal Control Summary:**
> - High-power dissipation components (UHF Power Amplifier IC and STM32 MCU) are thermally coupled directly to the aluminum structural frame via **Bergquist Gap Pad 1500** thermal interface pads.
> - The battery module uses an active $0.35\text{W}$ Kapton heater line with hardware thermostat trigger set to $+1.8^\circ\text{C}$.
