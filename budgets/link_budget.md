# AgriSat-1 Communication Link Budget Analysis

**Document Identifier:** `AGRI1-COM-BUD-002`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Orbital Slant Range & Geometry

The communication link budget evaluates the worst-case slant range $d_{max}$ when the satellite passes over the ground station at a low elevation angle of $\epsilon = 10^\circ$.

```
           AgriSat-1 (Altitude h = 500 km)
               *
              / \
  Slant      /   \
  Range     /     \
 d_max     /       \ Earth Center (R_E = 6371 km)
  1680 km /         \
         /           \
        v             \
   Ground Station (Elev = 10 deg)
```

$$\sin(\gamma) = \frac{R_E}{R_E + h} \cos(\epsilon) = \frac{6371}{6871} \cos(10^\circ) = 0.9131 \implies \gamma = 65.94^\circ$$

$$\eta = 90^\circ - \epsilon - \gamma = 90^\circ - 10^\circ - 65.94^\circ = 14.06^\circ$$

$$d_{max} = (R_E + h) \sin(\eta) / \sin(90^\circ - \epsilon) = 6871 \times \frac{\sin(14.06^\circ)}{\cos(10^\circ)} = \mathbf{1,680.4 \text{ km}}$$

---

## 2. UHF Downlink Link Budget (437.5 MHz @ 9600 bps GFSK)

### 2.1 Free Space Path Loss (FSPL) Formula

$$L_{fs} = 20 \log_{10}(d_{meters}) + 20 \log_{10}(f_{Hz}) + 20 \log_{10}\left(\frac{4\pi}{c}\right)$$

$$L_{fs} = 20 \log_{10}(1,680,400) + 20 \log_{10}(437,500,000) - 147.55 = \mathbf{149.78 \text{ dB}}$$

### 2.2 Detailed Downlink Budget Table

| Parameter | Symbol | Value | Unit | Engineering Commentary / Source |
| :--- | :---: | :---: | :---: | :--- |
| **Transmitter RF Output Power** | $P_{tx}$ | $+30.00$ | dBm | $1.0\text{ W}$ EnduroSat UHF Transceiver Output |
| **TX Transceiver Cable & Connector Loss**| $L_{tx}$ | $-0.50$ | dB | Micro-coaxial impedance mismatch |
| **Transmitter Antenna Gain** | $G_{tx}$ | $+2.15$ | dBi | Quarter-wave deployable dipole |
| **Equivalent Isotropically Radiated Power**| **EIRP**| **$+31.65$** | **dBm** | **$EIRP = P_{tx} - L_{tx} + G_{tx}$** |
| **Free Space Path Loss (1,680 km)** | $L_{fs}$ | $-149.78$ | dB | Worst-case $10^\circ$ elevation angle slant range |
| **Atmospheric Absorption Loss** | $L_{atm}$ | $-0.50$ | dB | ITU-R P.676 model at 437 MHz |
| **Ionospheric Scintillation Loss** | $L_{iono}$ | $-0.30$ | dB | Faraday rotation & TEC fluctuations |
| **Polarization Mismatch Loss** | $L_{pol}$ | $-3.00$ | dB | Linear-to-Circular polarization mismatch |
| **Ground Station Pointing Loss** | $L_{point}$ | $-0.50$ | dB | Ground station tracker offset ($\pm 2^\circ$) |
| **Total Path Losses** | $L_{total}$ | **$-154.08$** | **dB** | Sum of all space propagation attenuations |
| **Ground Station Receiver Antenna Gain**| $G_{rx}$ | $+12.00$ | dBi | 10-element UHF Yagi-Uda Antenna array |
| **RX Cable & LNA Feed Line Loss** | $L_{rx}$ | $-1.00$ | dB | Low-loss LMR-400 coaxial cable feed |
| **Total Received Signal Power** | **$S_{rx}$** | **$-111.43$** | **dBm** | **$S_{rx} = EIRP + L_{total} + G_{rx} - L_{rx}$** |

---

## 3. Thermal Noise & Link Margin Calculation

### 3.1 Receiver Thermal Noise Floor

$$N_0 = k \cdot T_{sys} \cdot B$$

Where:
- $k = 1.3806 \times 10^{-23} \text{ J/K}$ (Boltzmann's Constant) $\rightarrow -228.60 \text{ dBW/Hz-K}$
- $T_{sys} = 290 \text{ K}$ (Ground Station Noise Temperature) $\rightarrow +24.62 \text{ dB-K}$
- $B = 15,000 \text{ Hz}$ (Receiver Noise Bandwidth for 9.6 kbps GFSK) $\rightarrow +41.76 \text{ dB-Hz}$

$$\text{Noise Floor } N = -228.60 + 24.62 + 41.76 = -162.22 \text{ dBW} = \mathbf{-132.22 \text{ dBm}}$$

### 3.2 Signal-to-Noise Ratio (SNR) & $E_b/N_0$ Achieved

$$\text{Carrier-to-Noise Ratio (CNR)} = S_{rx} - N = -111.43 \text{ dBm} - (-132.22 \text{ dBm}) = \mathbf{20.79 \text{ dB}}$$

$$E_b/N_0 \text{ Achieved} = \text{CNR} + 10 \log_{10}\left(\frac{\text{Bandwidth}}{\text{Bit Rate}}\right) = 20.79 + 10 \log_{10}\left(\frac{15000}{9600}\right) = \mathbf{22.72 \text{ dB}}$$

### 3.3 Required $E_b/N_0$ & Link Margin

For GFSK modulation achieving a Bit Error Rate (BER) of $10^{-5}$:
- **Required $E_b/N_0$ (Theoretical):** $9.60 \text{ dB}$
- **Implementation Loss / Demodulator Margin:** $3.00 \text{ dB}$
- **Total Required $E_b/N_0$:** **$12.60 \text{ dB}$**

$$\text{Link Margin} = (E_b/N_0 \text{ Achieved}) - (E_b/N_0 \text{ Required})$$

$$\text{Link Margin} = 22.72 \text{ dB} - 12.60 \text{ dB} = \mathbf{+10.12 \text{ dB (PASSED - Exceeds +6.0 dB Margin Standard)}}$$

---

## 4. VHF Uplink Link Budget Summary (145.98 MHz @ 1200 bps AFSK)

| Parameter | Value | Unit |
| :--- | :---: | :---: |
| **Ground Station TX Power** | $+43.00$ (20.0 W) | dBm |
| **Ground Station Antenna Gain** | $+10.00$ | dBi |
| **VHF Path Loss (145.98 MHz @ 1,680 km)**| $-140.24$ | dB |
| **CubeSat RX Dipole Gain** | $+2.15$ | dBi |
| **Received Power at CubeSat** | $-87.09$ | dBm |
| **CubeSat RX Sensitivity Threshold** | $-116.00$ | dBm |
| **Uplink Link Margin** | **$+28.91$** | **dB (EXCELLENT)** |
