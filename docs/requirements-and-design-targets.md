# Requirements and Design Targets

## Purpose

This document records current engineering targets and the evidence needed to verify them. Values below are project design targets or historical notes, not established clinical requirements and not verified performance.

## Requirements register

| ID | Requirement / target | Current evidence status | Verification evidence required |
|---|---|---|---|
| TH-01 | Chamber temperature design target: 36.5–37.5 °C | Target documented; performance not established here | Calibrated multi-point temperature logging under defined ambient and load conditions |
| TH-02 | Investigate a 38 °C high-temperature threshold | Threshold concept documented; safety suitability unverified | Risk review, independent trip testing, uncertainty analysis, and standards review |
| TH-03 | Investigate chamber warm-up to 36.5 °C within 5 minutes | Aspirational target from project notes | Defined starting temperature, ambient, load, sensor placement, and repeatable timed test |
| TH-04 | Characterize spatial temperature uniformity | Planned | Simultaneous calibrated measurements at a documented chamber grid |
| CT-01 | Detect sensor open/short and implausible readings | Not demonstrated | Inject open, short, disconnected, and out-of-range sensor faults |
| CT-02 | Heating must enter a safe state on detected control fault | Not demonstrated | Fault-injection tests and independent review |
| CT-03 | Independent over-temperature protection | Comparator/NTC and latching relay concept | Demonstrate independence from main controller, trip point tolerance, latching, reset conditions, and failure modes |
| AF-01 | Provide forced-air circulation and characterize distribution | Duct/fan concept documented | Airflow measurement and thermal mapping |
| HU-01 | Monitor chamber humidity | DHT22/AM2302 concept documented | Compare readings against a calibrated reference over relevant conditions |
| HU-02 | Prevent unsafe humidifier operation at low water level | Low-water cut-off concept | Empty/low-water fault test and actuator shutdown verification |
| UI-01 | Display measured values and system status | TFT interface concept documented | Functional and usability test; verify displayed values against logged/reference data |
| LG-01 | Record time-stamped measurements | DS1302 concept; four-hour interval previously noted | Timekeeping, timestamp, missing-record, power interruption, and data integrity tests |
| PW-01 | Separate control electronics from higher-current loads | Modular board architecture proposed | Schematic/PCB review, current/thermal checks, wiring inspection, and electrical safety assessment |
| MA-01 | Support maintainable service and replacement | Design goal | Serviceability review, connector documentation, parts list, and repair procedure |

## Requirements discipline

For each requirement:
- Assign an owner and a revision-controlled identifier.
- Define a measurable acceptance criterion before testing.
- Identify the instrument, calibration status, and measurement uncertainty.
- Record the exact hardware and firmware revisions.
- Link the test record and any corrective action.
- Do not mark a requirement verified solely because the feature appears to work once.

## Important interpretation

The chamber temperature range and warm-up time are engineering targets recorded by the project. They do not establish safe neonatal thermoregulation. Appropriate operating ranges, alarms, and essential performance must be determined through standards review and qualified clinical and regulatory input.