# AgriSat-1 System Architecture & Technical Diagrams

**Document Identifier:** `AGRI1-SYS-DIA-001`  
**Revision:** `1.1`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Top-Level System Architecture Diagram

```mermaid
flowchart TD
    subgraph Space_Segment ["Space Segment (AgriSat-1 1U CubeSat)"]
        subgraph EPS ["Electrical Power System (EPS)"]
            SP["Spectrolab UTJ Solar Panels"] -->|"Raw PV Power"| MPPT["GomSpace P31u MPPT"]
            MPPT -->|"Charge Current"| BATT["LiFePO4 2S1P Battery Pack (15.4Wh)"]
            MPPT -->|"3.3V / 5.0V / VBAT Rails"| BUS["Power Distribution Bus"]
        end

        subgraph OBC ["On-Board Computer (OBC)"]
            MCU["STM32F407 ARM Cortex-M4 (168MHz)"]
            FLASH["32MB External NOR Flash"] <-->|"SPI Bus"| MCU
            RTC["Real-Time Clock / Timers"] <--> MCU
            WDOG["Hardware Watchdog IC"] -->|"Reset Line"| MCU
        end

        subgraph PAYLOAD ["Payload Subsystem"]
            CAM1["5MP RGB CMOS Module"] -->|"DVP Parallel Bus"| MCU
            CAM2["5MP NIR CMOS Module (750nm)"] -->|"DVP Parallel Bus"| MCU
        end

        subgraph ADCS ["Attitude Control (ADCS)"]
            IMU["MPU-9250 IMU (Gyro + Mag)"] -->|"I2C Bus"| MCU
            SUN["Photodiode Sun Sensors"] -->|"ADC Inputs"| MCU
            MCU -->|"PWM Control"| TORQUE["3-Axis Magnetorquer Rods"]
        end

        subgraph COMM ["Communications (COMM)"]
            TRX["EnduroSat UHF Transceiver (1W Output)"] <-->|"UART 115200 baud"| MCU
            TRX <-->|"RF Signal 437.5 MHz"| DIPOLE["Deployable Steel Dipole Antenna"]
        end

        BUS --> OBC
        BUS --> PAYLOAD
        BUS --> ADCS
        BUS --> COMM
    end

    subgraph Ground_Segment ["Ground Segment"]
        GS_ANT["UHF Yagi-Uda Antenna Array"] <-->|"RF Link AX.25 9600bps"| DIPOLE
        TNC["Terminal Node Controller (TNC)"] <--> GS_ANT
        GS_PC["Ground Station Control PC (SatNOGS / GPredict)"] <--> TNC
    end
```

---

## 2. Functional Block Diagram (FBD)

```mermaid
flowchart LR
    subgraph INPUTS ["Environmental Energy & Data Inputs"]
        SUNLIGHT["Solar Flux (1361 W/m²)"]
        EARTH_REFLECT["Earth Surface Reflectance (RGB + NIR)"]
        MAG_FIELD["Earth Magnetic Field (B-Field)"]
        RF_UPLINK["Ground Telecommand RF Signal"]
    end

    subgraph CUBESAT ["AgriSat-1 Satellite Boundary"]
        SOLAR_CELLS["GaAs Solar Array"]
        CAMERA_OPTICS["Dual Lens Assembly"]
        IMU_SENSORS["3-Axis Gyro/Mag"]
        UHF_ANTENNA["UHF Dipole Antenna"]
        
        EPS_BOARD["EPS Charge Regulator & Battery"]
        OBC_BOARD["OBC Processing & Real-Time Clock"]
        COMM_BOARD["UHF Transceiver Modem"]
        TORQUE_RODS["Magnetic Actuators"]
    end

    subgraph OUTPUTS ["Mission Outputs"]
        DOWNLINK_PKT["Downlink AX.25 Telemetry & JPEG Image Chunks"]
        STABILIZED_ATT["Satellite Nadir-Pointed Attitude"]
        HEAT_DISS["Radiated Thermal Heat (IR)"]
    end

    SUNLIGHT --> SOLAR_CELLS --> EPS_BOARD
    EARTH_REFLECT --> CAMERA_OPTICS --> OBC_BOARD
    MAG_FIELD --> IMU_SENSORS --> OBC_BOARD
    RF_UPLINK --> UHF_ANTENNA --> COMM_BOARD --> OBC_BOARD

    OBC_BOARD --> TORQUE_RODS --> STABILIZED_ATT
    OBC_BOARD --> COMM_BOARD --> UHF_ANTENNA --> DOWNLINK_PKT
    EPS_BOARD --> HEAT_DISS
```

---

## 3. Data Flow Diagram (Sensor to Ground Station)

```mermaid
sequenceDiagram
    autonumber
    participant Sensor as Dual OV5640 Cameras
    participant RAM as STM32 Frame Buffer (RAM)
    participant Flash as 32MB External NOR Flash
    participant OBC as Flight Software (FreeRTOS)
    participant Comm as UHF Transceiver
    participant GS as University Ground Station

    Note over Sensor, GS: Phase 1: Payload Acquisition over Agricultural Target
    OBC->>Sensor: Power Gate ON & Capture Trigger Command (I2C)
    Sensor->>RAM: Stream Dual RGB+NIR Raw Frames (DVP Interface)
    RAM->>OBC: Execute Hardware JPEG Compression Algorithm
    OBC->>Flash: Write Compressed JPEG Frames + Telemetry Header

    Note over Sensor, GS: Phase 2: Ground Station Pass & Downlink Window
    GS->>Comm: Broadcast Uplink Handshake Telecommand (145.98 MHz)
    Comm->>OBC: Pass Received Telecommand Packet (UART @ 115200)
    OBC->>Flash: Read Image Block Chunks (512 Bytes per chunk)
    OBC->>OBC: Wrap Block in AX.25 UI Frame Header + CRC-16
    OBC->>Comm: Send Formatted Packet Frame to Transceiver Buffer
    Comm->>GS: Transmit RF Downlink Signal @ 437.5 MHz (9600 bps GFSK)
    GS->>GS: Verify CRC-16 & Reconstruct Geotiff NDVI Image
```

---

## 4. Concept of Operations (ConOps) State Machine

```mermaid
stateDiagram-v2
    [*] --> LEOP_Ejection: PUM Deployer Switch Releases
    
    state LEOP_Ejection {
        [*] --> Timer_30Min: Mandatory ITU Safety Delay
        Timer_30Min --> BurnWire_Deploy: Trigger Antenna Burn Wire
        BurnWire_Deploy --> Transmit_Beacon: Antenna Deployed
    }

    LEOP_Ejection --> Detumble_Mode: Orbit 1 Entry

    state Detumble_Mode {
        [*] --> Read_IMU: Measure Angular Velocity
        Read_IMU --> Execute_Bdot: Compute Torque Vector
        Execute_Bdot --> Check_Rate: Drive Magnetorquers
        Check_Rate --> Detumbled: Rates < 2 deg/sec
    }

    Detumble_Mode --> Standby_Mode: Battery > 85% SoC

    state Standby_Mode {
        [*] --> Sun_Point: Orient Solar Panels to Sun
        Sun_Point --> Sample_Telemetry: Sample Housekeeping Every 10s
    }

    Standby_Mode --> Payload_Mode: Target Pass Schedule Reached
    Standby_Mode --> Downlink_Mode: Ground Station In Sight
    Standby_Mode --> Eclipse_Mode: Entrance to Earth Shadow

    state Payload_Mode {
        [*] --> Nadir_Lock: Align Optics to Target
        Nadir_Lock --> Capture_Burst: 5-Frame RGB+NIR Capture
        Capture_Burst --> Compress_Store: Compress JPEG to Flash
    }

    Payload_Mode --> Standby_Mode: Pass Finished

    state Downlink_Mode {
        [*] --> Boost_RF_Power: TX Power set to 1.0W
        Boost_RF_Power --> Stream_AX25: Downlink Telemetry & Images
    }

    Downlink_Mode --> Standby_Mode: Horizon Loss (Elev < 10 deg)

    state Eclipse_Mode {
        [*] --> Shed_NonEssential: Payload & COMM TX OFF
        Shed_NonEssential --> LowPower_Sleep: MCU Sleep (Draw < 120mW)
        LowPower_Sleep --> Monitor_Heater: Battery Temp Check (<2C)
    }

    Eclipse_Mode --> Standby_Mode: Exit Shadow to Sunlight
```
