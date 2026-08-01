# AgriSat-1 Risk Register & Mitigation Analysis

**Document Identifier:** `AGRI1-SYS-RSK-004`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Risk Assessment Methodology

Risks are categorized according to NASA Systems Engineering Handbook guidelines using a **5x5 Risk Matrix**:
- **Likelihood (L):** 1 (Very Unlikely, $<5\%$) to 5 (Almost Certain, $>70\%$)
- **Impact (I):** 1 (Negligible) to 5 (Catastrophic / Loss of Mission)
- **Risk Score ($R$):** $R = L \times I$
  - **Low Risk ($1-6$):** Green (Acceptable with standard monitoring)
  - **Medium Risk ($8-12$):** Yellow (Requires engineering mitigation)
  - **High Risk ($15-25$):** Red (Unacceptable; mandatory redesign)

---

## 2. 5x5 Risk Matrix Layout

```
    Impact (I) --->
L   +-----------------+-----------------+-----------------+-----------------+-----------------+
i   | 1: Negligible   | 2: Minor        | 3: Moderate     | 4: Critical     | 5: Catastrophic |
k   +-----------------+-----------------+-----------------+-----------------+-----------------+
e 5 |                 |                 | RSK-07 (Ground) |                 |                 |
l 4 |                 |                 |                 | RSK-03 (SEU)    |                 |
i 3 |                 |                 | RSK-05 (Thermal)| RSK-02 (Antenna)| RSK-01 (Battery)|
h 2 |                 | RSK-09 (License)|                 | RSK-04 (ADCS)   | RSK-08 (Vibe)   |
o 1 |                 |                 |                 | RSK-06 (Sw Lock)|                 |
o   +-----------------+-----------------+-----------------+-----------------+-----------------+
d
```

---

## 3. Comprehensive Risk Item Registry

| Risk ID | Risk Title & Description | Pre-L | Pre-I | Pre-Score | Mitigation Strategy | Post-L | Post-I | Post-Score | Status |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| **RSK-01** | **Battery Degradation / Cold Failure:** Battery drops below $0^\circ\text{C}$ in eclipse or degrades prematurely. | 3 | 5 | **15 (HIGH)** | Selected $\text{LiFePO}_4$ chemistry ($>3000$ cycle life); added active Kapton film heaters with automatic hardware thermostat switches. | 1 | 4 | **4 (LOW)** | **MITIGATED** |
| **RSK-02** | **Antenna Deployment Failure:** Burn-wire fails to release deployable UHF dipole antenna. | 3 | 4 | **12 (MED)** | Dual redundant Nichrome burn wires; backup spring-loaded mechanical release; deployment tested 50x in TVAC cold conditions. | 1 | 4 | **4 (LOW)** | **MITIGATED** |
| **RSK-03** | **Radiation SEU / Latchup:** Cosmic ray heavy ion causes bit-flip in RAM or single-event latchup in MCU. | 4 | 4 | **16 (HIGH)** | External hardware watchdog timer; EDAC memory correction on NOR flash; software auto-refresh of critical registers every 1s. | 2 | 2 | **4 (LOW)** | **MITIGATED** |
| **RSK-04** | **ADCS Detumbling Failure:** Satellite fails to damp B-dot tumble rates, preventing payload nadir lock. | 2 | 4 | **8 (MED)** | Over-dimensioned air-core magnetorquers ($0.2\text{ Am}^2$); dual 3-axis IMUs (MPU-9250); software detumbling backup mode. | 1 | 3 | **3 (LOW)** | **MITIGATED** |
| **RSK-05** | **Thermal Overheating in Direct Sun:** UHF power amplifier or OBC exceeds $+70^\circ\text{C}$ during 10-min downlink. | 3 | 3 | **9 (MED)** | Thermally coupled PA IC to aluminum frame via Bergquist Gap Pad; thermal cut-off software limit at $+60^\circ\text{C}$. | 1 | 3 | **3 (LOW)** | **MITIGATED** |
| **RSK-06** | **Software Deadlock / RTOS Lockup:** FreeRTOS task starvation or infinite loop halts flight software. | 1 | 4 | **4 (LOW)** | Independent hardware supervisor IC forcing hard reset if heartbeat toggle missed for $>1.6\text{ seconds}$. | 1 | 2 | **2 (LOW)** | **MITIGATED** |
| **RSK-07** | **Ground Station RF Interference:** Local terrestrial noise at 437.5 MHz degrades downlink SNR. | 5 | 3 | **15 (HIGH)** | GFSK modulation with FEC framing; ground station notch filters; multi-station SatNOGS network fallback. | 2 | 2 | **4 (LOW)** | **MITIGATED** |
| **RSK-08** | **Launch Vehicle Vibration Damage:** Rocket launch vibration damages solder joints or standoff threads. | 2 | 5 | **10 (MED)** | FEA structural modal analysis ($f_1 = 142\text{ Hz} > 90\text{ Hz}$ limit); Loctite 242 on all threaded standoffs; GEVS vibration table qualification. | 1 | 4 | **4 (LOW)** | **MITIGATED** |
| **RSK-09** | **Regulatory Licensing Delay:** IARU frequency coordination or FCC license approval delayed past launch. | 2 | 2 | **4 (LOW)** | Submitted IARU amateur satellite frequency request 14 months prior to launch integration date. | 1 | 2 | **2 (LOW)** | **MITIGATED** |

---

## 4. Operational Contingency Procedures

```
                       +-----------------------------+
                       |   Anomalous Telemetry Event |
                       +--------------+--------------+
                                      |
                         Is Battery Temp < 0 C or
                         Is Voltage < 6.0 V?
                       /                             \
                YES   /                               \  NO
                     v                                 v
       +---------------------------+     +---------------------------+
       | EXECUTE CONTINGENCY C-01  |     | EXECUTE CONTINGENCY C-02  |
       | - Force Safe Mode         |     | - Command Hardware Reset  |
       | - Turn OFF Payload & COMM |     | - Reload Golden Image     |
       | - Enable Emergency Heater |     |   from NOR Flash Bank 2   |
       +---------------------------+     +---------------------------+
```

### 4.1 Contingency C-01: Low Power / Cold Battery Event
- **Trigger:** EPS reports battery state of charge $< 20\%$ or battery temperature $< 0^\circ\text{C}$.
- **Automatic Flight Software Action:**
  1. Immediately shed non-essential loads (Payload power gate OFF, Transceiver TX OFF).
  2. Force satellite into **Safe / Detumble Mode**.
  3. Direct all available solar power to battery charging and Kapton heater line.
  4. Resume nominal operations only after battery SoC exceeds $>80\%$ and temperature exceeds $>+5^\circ\text{C}$ for two consecutive orbits.

### 4.2 Contingency C-02: Flash Corruption / SEU Lockup Event
- **Trigger:** OBC misses 3 consecutive ground station handshake frames or hardware watchdog trip counter increments twice in 1 hour.
- **Automatic Flight Software Action:**
  1. Bootloader falls back to secondary **Golden Firmware Image** stored in write-protected Flash Sector 0.
  2. Clear RAM telemetry queues and re-initialize I2C/SPI bus controllers.
  3. Broadcast emergency beacon status code over UHF.
