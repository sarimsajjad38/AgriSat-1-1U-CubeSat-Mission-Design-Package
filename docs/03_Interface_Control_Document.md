# AgriSat-1 Interface Control Document (ICD)

**Document Identifier:** `AGRI1-SYS-ICD-003`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Electrical & Data Interface Topology

```
                   +---------------------------------------+
                   |           On-Board Computer           |
                   |             (STM32F407)               |
                   +----+-------------+---------------+----+
                        |             |               |
           +------------+             |               +------------+
           | I2C Bus 1                | SPI Bus 1                  | UART 1
           v (100kHz)                 v (10MHz)                    v (115200 bps)
+-----------------------+   +-------------------+   +-----------------------+
|  EPS (GomSpace P31u)  |   | Payload OV5640 &  |   | UHF Transceiver       |
|  - Telemetry & Rails  |   | External Flash    |   |  - Telemetry / Downlink|
+-----------------------+   +-------------------+   +-----------------------+
```

---

## 2. PC/104 Standard Header Pinout Allocations

AgriSat-1 uses a standard 104-pin stackable header system (H1 and H2 headers) for subsystem interconnection.

### 2.1 H1 Header Allocation (Power & System Control)

| Pin # | Signal Name | Bus Voltage | Max Current | Source | Destination | Function Description |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **H1-1** | `SYS_3V3` | 3.3 V | 3.0 A | EPS | OBC, COMM, ADCS | Main 3.3V System Regulated Rail |
| **H1-2** | `SYS_5V` | 5.0 V | 2.5 A | EPS | Payload, COMM | Main 5.0V Regulated Rail |
| **H1-3** | `SYS_VBAT` | 6.0V - 7.2V| 4.0 A | EPS Battery | COMM PA, Heaters | Unregulated Battery Bus |
| **H1-4** | `GND` | 0 V | - | System | All Boards | Main System Ground Reference |
| **H1-5** | `EPS_I2C_SDA`| 3.3 V | 10 mA | Bidirectional| OBC / EPS | I2C Bus 1 Data Line (10 k$\Omega$ pullup) |
| **H1-6** | `EPS_I2C_SCL`| 3.3 V | 10 mA | OBC | EPS | I2C Bus 1 Clock Line (100 kHz) |
| **H1-7** | `COM_UART_TX`| 3.3 V | 5 mA | OBC | COMM Transceiver| Telemetry Packet Output (115200 baud)|
| **H1-8** | `COM_UART_RX`| 3.3 V | 5 mA | COMM Transceiver| OBC | Command Packet Input (115200 baud) |
| **H1-9** | `PAY_EN` | 3.3 V | 2 mA | OBC | EPS Power Switch| Payload Power Enable Gate Line |
| **H1-10**| `WDOG_RESET` | 3.3 V | 5 mA | OBC | EPS Supervisor | Hardware External Watchdog Pulse |

---

## 3. Communication Protocols & Packet Framing

### 3.1 Downlink Telemetry Packet (AX.25 UI Frame Format)

All telemetry and payload chunks are framed using standard **AX.25 Unnumbered Information (UI)** link-layer packets.

```
+------------+------------+------------+---------------+-------------------+------------+------------+
| Flag (1B)  | Dest Call  | Src Call   | Control (1B)  | Payload / Telem   | FCS (2B)   | Flag (1B)  |
| 0x7E       | AGRI1  (7B)| GS1   (7B) | 0x03 (UI)     | Binary Struct     | CRC-16     | 0x7E       |
+------------+------------+------------+---------------+-------------------+------------+------------+
```

### 3.2 Binary Housekeeping Telemetry Structure (64 Bytes Total)

```c
typedef struct __attribute__((packed)) {
    uint32_t timestamp_sec;      // Unix timestamp from OBC RTC
    uint16_t vbat_mv;            // Battery Voltage in mV (e.g. 6800 = 6.80V)
    int16_t  ibat_ma;            // Battery Current in mA (+ charging, - discharging)
    uint16_t temp_batt_c;        // Battery Temp in 0.1 deg C (e.g. 254 = 25.4 C)
    uint16_t temp_obc_c;         // OBC MCU Temp in 0.1 deg C
    uint8_t  eps_status_flags;   // Bit 0: MPPT state, Bit 1: Heater active, Bit 2: OCP event
    uint8_t  obc_mode;           // 0: LEOP, 1: Detumble, 2: Standby, 3: Payload, 4: Downlink
    int16_t  gyro_dps[3];        // 3-Axis Gyro (X, Y, Z) in 0.1 deg/sec
    int16_t  mag_ut[3];          // 3-Axis Magnetometer (X, Y, Z) in 0.1 uT
    uint16_t payload_img_count;  // Total captured image frame count
    uint32_t free_flash_kb;      // Remaining NOR flash storage in KB
    uint16_t reboot_count;       // Total OBC boot counter
    uint8_t  reserved[16];       // Padding for alignment
} agrisat_telemetry_t;
```

---

## 4. Mechanical Stack Interface Specification

```
+-------------------------------------------------------------------+
| Top Rail Plate (Z = 113.5 mm)                                     |
|                                                                   |
| [H1/H2 Header] == Standoff Spacing: 15.0 mm                       |
|  -> COMM Transceiver Board (Thickness: 1.6 mm)                   |
|                                                                   |
| [H1/H2 Header] == Standoff Spacing: 15.0 mm                       |
|  -> OBC Main Board (Thickness: 1.6 mm)                            |
|                                                                   |
| [H1/H2 Header] == Standoff Spacing: 25.0 mm                       |
|  -> EPS Power Board & Battery Enclosure (Thickness: 20.0 mm)      |
|                                                                   |
| [Mounting Brackets] == Standoff Spacing: 15.0 mm                  |
|  -> Payload Camera Optics Mount & Sensor Board (Z = 15.0 mm)      |
|                                                                   |
| Bottom Rail Plate (Z = 0.0 mm - Camera Aperture)                  |
+-------------------------------------------------------------------+
```

- **Standoff Material:** M3 Brass Standoffs with Stainless Steel M3 Threaded Fasteners (Torqued to $0.6 \text{ N}\cdot\text{m}$).
- **Vibration Interlock:** All screws secured with **Loctite 242** threadlocker to prevent loosening under rocket launch vibration.
