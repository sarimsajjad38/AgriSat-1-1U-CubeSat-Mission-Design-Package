# AgriSat-1 Master Project Schedule & Lifecycle Plan

**Document Identifier:** `AGRI1-MGT-SCH-001`  
**Revision:** `1.0`  
**Release Date:** `2026-08-02`  
**Classification:** `Public / Academic Portfolio`  
**Author:** Systems Engineering Intern, Space Systems Group  
**Parent Document:** `AGRI1-SYS-MDD-001` (Mission Design Document)  

---

## 1. Project Lifecycle Timeline (Mermaid Gantt Chart)

```mermaid
gantt
    title AgriSat-1 1U CubeSat Mission Lifecycle Schedule (Phases A-E)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Phase A: Concept
    Mission Definition & Stakeholder Needs :done, a1, 2026-01-05, 2026-02-15
    Feasibility Analysis & Payload Baseline :done, a2, 2026-02-16, 2026-03-31
    Mission Concept Review (MCR)           :done, a3, 2026-03-25, 2026-03-31

    section Phase B: Preliminary Design
    System Requirements Specification (SRS):done, b1, 2026-04-01, 2026-05-15
    Subsystem Trade Studies (7 MCDMs)      :done, b2, 2026-05-16, 2026-06-30
    Budgets Formulation (Power, Link, Mass):done, b3, 2026-06-15, 2026-07-20
    Preliminary Design Review (PDR)        :active, b4, 2026-07-21, 2026-08-05

    section Phase C: Detailed Design & Fab
    Detailed Schematic & PCB Stack Design  : c1, 2026-08-06, 2026-10-15
    FlatSat Prototype Bench Testing        : c2, 2026-09-15, 2026-11-30
    Flight Software (FreeRTOS) Code Lock   : c3, 2026-10-01, 2026-12-20
    Critical Design Review (CDR)           : c4, 2026-12-15, 2026-12-22

    section Phase D: Integration & Test
    Flight Model Hardware Procurement      : d1, 2027-01-05, 2027-02-28
    Satellite Assembly & Integration (AIT) : d2, 2027-03-01, 2027-04-15
    Thermal Vacuum (TVAC) Testing          : d3, 2027-04-16, 2027-05-15
    Random Vibration & Shock Qualification : d4, 2027-05-16, 2027-06-15
    Test Readiness Review (TRR)            : d5, 2027-06-10, 2027-06-20

    section Phase E: Launch & Operations
    Pod Deployer Fit-Check & Handover      : e1, 2027-07-01, 2027-07-20
    Rideshare Rocket Launch & LEOP         : e2, 2027-08-15, 2027-08-20
    Commissioning & In-Orbit Calibration   : e3, 2027-08-21, 2027-09-30
    Nominal Science Operations (2 Years)   : e4, 2027-10-01, 2029-09-30
```

---

## 2. Key Project Milestones & Reviews

| Milestone Code | Milestone Title | Target Date | Success Criteria | Status |
| :--- | :--- | :---: | :--- | :---: |
| **MCR** | Mission Concept Review | 2026-03-31 | Stakeholder approval of 1U optical EO mission concept. | **COMPLETED** |
| **PDR** | Preliminary Design Review | 2026-08-05 | System baselines, budgets, and trade studies approved by board. | **IN REVIEW** |
| **CDR** | Critical Design Review | 2026-12-22 | Finalized PCB schematics, CAD models, and ICD approval. | **PLANNED** |
| **TRR** | Test Readiness Review | 2027-06-20 | Qualification tests (TVAC, vibration) procedures signed off. | **PLANNED** |
| **FRR** | Flight Readiness Review | 2027-07-20 | Full functional test pass; sign-off for launch vehicle integration. | **PLANNED** |
| **LAUNCH** | Ejection into 500 km SSO | 2027-08-15 | Ejection from POD deployer; LEOP beacon signal received. | **PLANNED** |

---

## 3. Work Breakdown Structure (WBS) Level 2

```
1.0 AgriSat-1 Project Management
    1.1 Systems Engineering & Requirements (SE)
    1.2 Risk & Safety Management
    1.3 Subsystem Integration & Test (AIT)
2.0 Space Segment Hardware
    2.1 On-Board Computer Subsystem (OBC)
    2.2 Electrical Power Subsystem (EPS & Battery)
    2.3 Communications Subsystem (COMM)
    2.4 Attitude Determination & Control (ADCS)
    2.5 Payload Subsystem (Optical Imager)
    2.6 Mechanical Structure & Thermal Control
3.0 Ground Segment & Software
    3.1 Ground Station RF Hardware (Yagi & TNC)
    3.2 Ground Control Software (SatNOGS / GPredict)
    3.3 Flight Software Development (FreeRTOS)
```
