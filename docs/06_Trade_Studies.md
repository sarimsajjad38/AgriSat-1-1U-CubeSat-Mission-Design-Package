# AgriSat-1 Subsystem Trade Studies Document

**Document Identifier:** `AGRI1-SYS-TRD-006`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Trade Study Methodology

Trade studies were performed using a **Weighted Multi-Criteria Decision Matrix (MCDM)**. Each option is scored from 1 (Unacceptable / Poor) to 5 (Excellent / Ideal) across weighted criteria totaling $100\%$. The option with the highest weighted score is selected as the baseline design.

---

## 2. Trade Study 1: Battery Chemistry Selection

### 2.1 Context & Options Considered
The energy storage subsystem must supply power during the 35.1-minute eclipse phase (~15.2 times per day $\rightarrow$ ~11,000 cycles over 2 years).
- **Option A:** Lithium-Ion (Li-Ion 18650 NMC - $3.7\text{V}$, $2600\text{ mAh}$)
- **Option B:** Lithium Iron Phosphate ($\text{LiFePO}_4$ 18650 - $3.2\text{V}$, $1600\text{ mAh}$)
- **Option C:** Lithium Polymer (LiPo Pouch - $3.7\text{V}$, $2000\text{ mAh}$)

### 2.2 Decision Matrix

| Criteria | Weight | Option A: Li-Ion NMC | Option B: $\text{LiFePO}_4$ | Option C: LiPo |
| :--- | :---: | :---: | :---: | :---: |
| **Cycle Life (@ 20% DoD)** | 25% | 3 (1,200 cycles) | **5 (>3,000 cycles)** | 2 (600 cycles) |
| **Thermal & Vacuum Safety** | 20% | 3 (Thermal runaway risk) | **5 (Extremely stable)** | 1 (Outgassing/Swelling) |
| **Energy Density (Wh/kg)** | 20% | **5 (240 Wh/kg)** | 3 (120 Wh/kg) | 4 (180 Wh/kg) |
| **Space Flight Heritage** | 20% | 4 (Extensive 3U heritage) | **4 (Growing 1U heritage)** | 2 (Low satellite usage) |
| **Cost & Availability** | 15% | 5 ($10/cell) | **4 ($15/cell)** | 3 ($25/cell) |
| **Weighted Score** | **100%** | **3.90** | **4.25 (SELECTED)** | **2.35** |

### 2.3 Engineering Justification
**Selected Option B ($\text{LiFePO}_4$ 2S1P Configuration).** Although standard Li-Ion NMC offers higher gravimetric energy density, $\text{LiFePO}_4$ cells exhibit exceptional calendar life ($>3,000$ cycles at 20% DoD) and complete immunity to explosive thermal runaway in vacuum. For a 2-year 1U mission, $\text{LiFePO}_4$ eliminates the risk of cell swelling and catastrophic battery failure during extended solar radiation heating.

---

## 3. Trade Study 2: Solar Panel Cell & Deployment Configuration

### 3.1 Context & Options Considered
- **Option A:** Body-Mounted Monocrystalline Silicon Cells ($\eta = 19\%$)
- **Option B:** Body-Mounted Triple-Junction GaAs Cells ($\eta = 28.3\%$, Spectrolab UTJ)
- **Option C:** Deployable Single-Axis Triple-Junction GaAs Panels ($\eta = 28.3\%$)

### 3.2 Decision Matrix

| Criteria | Weight | Option A: Body Si | Option B: Body GaAs UTJ | Option C: Deployable GaAs |
| :--- | :---: | :---: | :---: | :---: |
| **Orbit-Average Power Generation** | 30% | 2 (1.4 W) | **4 (2.31 W)** | 5 (4.8 W) |
| **Mechanical Complexity & Risk** | 25% | 5 (Zero hinges/burnwire) | **5 (Zero hinges/burnwire)** | 1 (Mechanism deployment risk) |
| **Mass & Volume Penalty** | 20% | 4 (Lightweight) | **4 (Lightweight)** | 1 (Hinge/spring volume penalty) |
| **Radiation Hardness & Degradation** | 15% | 2 (Degrades fast in LEO) | **5 (High radiation resistance)**| 5 (High radiation resistance) |
| **Cost** | 10% | 5 ($500/panel) | **3 ($2,500/panel)** | 1 ($12,000/system) |
| **Weighted Score** | **100%** | **3.30** | **4.25 (SELECTED)** | **2.80** |

### 3.3 Engineering Justification
**Selected Option B (Body-Mounted Spectrolab UTJ Triple-Junction GaAs).** Deployable panels yield more power but introduce catastrophic deployment mechanism failure modes unacceptable for a 1U baseline. Body-mounted GaAs triple-junction cells deliver $2.31\text{ W}$ orbit-average power—exceeding our $1.82\text{ W}$ system power budget requirement while maintaining zero mechanical moving parts.

---

## 4. Trade Study 3: Communication Frequency Band

### 4.1 Context & Options Considered
- **Option A:** VHF Uplink / UHF Downlink (145 MHz UL / 437 MHz DL)
- **Option B:** S-Band Transceiver (2.4 GHz UL / DL)
- **Option C:** X-Band Transceiver (8.2 GHz DL)

### 4.2 Decision Matrix

| Criteria | Weight | Option A: VHF/UHF | Option B: S-Band | Option C: X-Band |
| :--- | :---: | :---: | :---: | :---: |
| **Power Consumption & Efficiency** | 25% | **5 (1.0W RF / 3.2W DC)** | 3 (2.5W RF / 8.0W DC) | 1 (5.0W RF / 18.0W DC) |
| **Ground Station Accessibility** | 25% | **5 (Global SatNOGS / University)**| 3 (Specialized parabolic dish) | 1 (Dedicated deep space dish) |
| **Data Rate Capacity** | 20% | 2 (9.6 kbps - 38.4 kbps) | 4 (1 Mbps - 2 Mbps) | 5 (>10 Mbps) |
| **Pointing Accuracy Requirement** | 15% | **5 (Omnidirectional / Low ADCS req)**| 2 (Requires ±15° pointing) | 1 (Requires <±2° pointing) |
| **System Mass & Cost** | 15% | **5 (145g / $2,500)** | 3 (300g / $15,000) | 1 (500g / $45,000) |
| **Weighted Score** | **100%** | **4.40 (SELECTED)** | **3.05** | **1.90** |

### 4.3 Engineering Justification
**Selected Option A (VHF Uplink / UHF Downlink at 437.5 MHz).** High-speed S-band/X-band transceivers exceed the power budget of a 1U satellite ($>8\text{W}$ DC draw) and demand active 3-axis reaction wheel pointing ($<\pm 2^\circ$). UHF at 9600 bps allows image compression downlinks ($<400\text{ KB}$ per image) over university dipoles with low power draw ($3.30\text{ W}$ DC peak).

---

## 5. Trade Study 4: Antenna Architecture Selection

### 5.1 Context & Options Considered
- **Option A:** Deployable Steel Tape-Measure Dipole Antenna
- **Option B:** Body-Mounted Patch Antenna
- **Option C:** Deployable Turnstile Antenna (Circular Polarization)

### 5.2 Decision Matrix

| Criteria | Weight | Option A: Tape Dipole | Option B: Body Patch | Option C: Turnstile |
| :--- | :---: | :---: | :---: | :---: |
| **Radiation Pattern Omindirectionality** | 30% | 4 (Near omni, 2.15 dBi gain) | 1 (High gain back-lobe nulls) | **5 (Exceptional circular omni)** |
| **Deployment Reliability** | 25% | **4 (Simple burn wire)** | 5 (Zero deployment) | 2 (4 independent elements) |
| **UHF Frequency Physical Size** | 25% | **4 (Fits in 1U rail groove)** | 1 (Patch physical size too big @ 437 MHz) | 2 (Complex deployment housing) |
| **Cost & Fabrication** | 20% | **5 (In-house $150)** | 3 ($1,500 COTS) | 2 ($4,500 COTS) |
| **Weighted Score** | **100%** | **4.20 (SELECTED)** | **2.30** | **2.80** |

### 5.3 Engineering Justification
**Selected Option A (Deployable Steel Tape-Measure Dipole Antenna).** UHF patch antennas at 437 MHz are physically too large for a $100 \times 100\text{ mm}$ 1U face. The spring-loaded steel tape-measure dipole stows into the satellite rail grooves during launch and deploys via a thermal Nichrome burn-wire resistor, providing high reliability and an omnidirectional radiation pattern.

---

## 6. Trade Study 5: On-Board Computer (OBC) Processor

### 6.1 Context & Options Considered
- **Option A:** Microchip ATmega328P (8-bit AVR @ 16 MHz)
- **Option B:** STMicroelectronics STM32F407VG (32-bit ARM Cortex-M4 @ 168 MHz)
- **Option C:** Raspberry Pi Zero W (Broadcom BCM2835 ARM11 @ 1 GHz - Linux)
- **Option D:** Espressif ESP32 (Xtensa Dual-Core @ 240 MHz)

### 6.2 Decision Matrix

| Criteria | Weight | Option A: ATmega328P | Option B: STM32F407 | Option C: RPi Zero | Option D: ESP32 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Power Consumption (Active)** | 25% | **5 (50 mW)** | **4 (380 mW)** | 1 (800 mW) | 3 (500 mW) |
| **Processing Power & Hardware JPEG** | 25% | 1 (No HW Math/JPEG) | **5 (FPU + JPEG Engine)**| 5 (High Linux power) | 4 (Dual-Core) |
| **Radiation Tolerance & SEU Recovery**| 20% | 4 (Simple architecture) | **4 (Proven LEO heritage)**| 1 (High SEU/SEL lockup rate)| 2 (Unproven space heritage) |
| **I/O Peripherals (SPI/I2C/UART/CAN)**| 15% | 1 (Very limited) | **5 (Dual CAN, 3xSPI, 3xI2C)**| 3 (Limited hardware buses) | 4 (Good peripheral set) |
| **FreeRTOS Compatibility** | 15% | 2 (Constrained RAM) | **5 (Native FreeRTOS support)**| 2 (Linux OS overhead) | 4 (FreeRTOS native) |
| **Weighted Score** | **100%** | **2.70** | **4.55 (SELECTED)** | **2.40** | **3.35** |

### 6.3 Engineering Justification
**Selected Option B (STM32F407VG ARM Cortex-M4).** The Raspberry Pi Zero was rejected despite Linux development convenience because its $800\text{ mW}$ idle power consumption violates our eclipse energy budget and its DRAM is prone to Single Event Latchup (SEL). The STM32F407VG provides hardware floating-point math for ADCS B-dot algorithms, hardware image compression, dual CAN/SPI interfaces, and a low active power draw ($380\text{ mW}$).

---

## 7. Trade Study 6: Optical Payload Camera Sensor

### 7.1 Context & Options Considered
- **Option A:** Dual COTS OmniVision OV5640 5MP CMOS Modules (RGB + 750nm NIR filter)
- **Option B:** Custom Multispectral InGaAs Sensor Array
- **Option C:** Commercial CubeSat Hyperspectral Imager (COTS $35,000)

### 7.2 Decision Matrix

| Criteria | Weight | Option A: Dual OV5640 COTS | Option B: Custom InGaAs | Option C: COTS Hyperspectral |
| :--- | :---: | :---: | :---: | :---: |
| **Mass & Volume Envelope** | 30% | **5 (115g / <0.2U volume)** | 2 (400g / 0.6U volume) | 1 (650g / 0.9U volume) |
| **Power Consumption** | 25% | **5 (280 mW active)** | 2 (2.5 W active) | 1 (4.5 W active) |
| **NDVI Band Separation (NIR/RGB)** | 25% | **4 (Clean 750-900nm cutoff)** | 5 (High spectral precision) | 5 (Ultra-high 50+ bands) |
| **Cost & Availability** | 20% | **5 ($40 / module)** | 1 ($15,000 custom fab) | 1 ($35,000 COTS) |
| **Weighted Score** | **100%** | **4.75 (SELECTED)** | **2.60** | **2.15** |

### 7.3 Engineering Justification
**Selected Option A (Dual COTS OV5640 5MP CMOS Modules).** Commercial hyperspectral imagers consume nearly the entire 1U volume and budget. Dual OV5640 modules modified with a 750nm NIR longpass filter on channel 2 provide the exact spectral reflectance bands needed for NDVI calculation ($NDVI = \frac{NIR - RED}{NIR + RED}$) at a tiny fraction of the cost, volume ($<0.2\text{U}$), and power ($280\text{ mW}$).

---

## 8. Trade Study 7: Structure Frame Material

### 8.1 Context & Options Considered
- **Option A:** Aluminum 6061-T6 (Hard-Anodized)
- **Option B:** Aluminum 7075-T6
- **Option C:** Carbon Fiber Reinforced Polymer (CFRP) Composite
- **Option D:** 3D Printed Aluminum Alloy (AlSi10Mg via DMLS)

### 8.2 Decision Matrix

| Criteria | Weight | Option A: Al 6061-T6 | Option B: Al 7075-T6 | Option C: CFRP | Option D: 3D AlSi10Mg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Machinability & Manufacturability** | 25% | **5 (Standard CNC)** | 4 (Harder to machine) | 1 (Delamination risk) | 3 (Post-processing req) |
| **Thermal Expansion Compatibility (CTE)**| 25% | **5 (Matches PC/104 standoffs)**| 5 (Matches standoffs) | 1 (CTE mismatch causes warp)| 4 (Near Al 6061 CTE) |
| **Strength-to-Weight Ratio** | 20% | 4 (Yield Strength 276 MPa) | **5 (Yield Strength 503 MPa)**| 5 (Ultra-light) | 3 (Variable grain density) |
| **CDS Compliance & Cold-Welding Immunity**| 20% | **5 (Hard-anodized PTFE rails)**| 5 (Hard-anodized) | 2 (Outgassing test req)| 3 (Rough rail friction) |
| **Cost** | 10% | **5 ($300 stock)** | 4 ($450 stock) | 1 ($3,500 custom) | 2 ($1,800 print) |
| **Weighted Score** | **100%** | **4.80 (SELECTED)** | **4.60** | **2.00** | **3.10** |

### 8.3 Engineering Justification
**Selected Option A (Aluminum 6061-T6 Hard-Anodized).** Al 6061-T6 is the gold standard for CubeSat structures. Hard-anodization treatment on the rails prevents vacuum cold-welding against deployer rails, and its CTE ($23.4 \times 10^{-6}/\text{K}$) matches standard brass/stainless steel PC/104 standoffs, preventing PCB stack warping under thermal cycling.
