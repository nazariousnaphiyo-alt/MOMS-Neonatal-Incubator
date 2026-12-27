# Engineering Verification Plan

## Purpose and limitations

This is a proposed bench-verification plan for the MOMS prototype. It contains no test results. Testing must be performed without an infant and under controlled conditions by people competent in the relevant engineering discipline.

Define acceptance criteria before running each test. Use calibrated instruments and retain raw data.

## Test matrix

| Test ID | Test | Method outline | Evidence to retain |
|---|---|---|---|
| V-01 | Temperature sensor calibration | Compare each sensor against a calibrated reference at multiple stable points across the intended test range | Reference instrument details, calibration status, raw readings, error curve |
| V-02 | Chamber warm-up | Define ambient temperature, initial chamber state, load, sensor positions, and start/stop criteria; log continuously | Time series, conditions, repeated runs |
| V-03 | Temperature stability | Operate under defined conditions and quantify variation over time | Time series, mean, range, standard deviation |
| V-04 | Spatial uniformity | Place calibrated sensors at a documented grid of chamber locations; record simultaneously | Sensor map, raw data, maximum/minimum and gradients |
| V-05 | Overshoot and recovery | Measure response to setpoint changes and defined door-opening disturbances | Time series, overshoot, settling/recovery metrics |
| V-06 | Independent over-temperature trip | Raise temperature in a controlled test setup and verify trip, latching, manual reset, and independence from main firmware | Trip temperature, response time, circuit state, repeatability |
| V-07 | Temperature sensor faults | Inject open, short, disconnected, and implausible sensor conditions | Fault detected, actuator response, alarm and log |
| V-08 | Fan failure/airflow obstruction | Disconnect or obstruct fan under safe bench conditions and verify detection/response | Detection time, temperatures, alarm, shutdown response |
| V-09 | Humidity measurement | Compare humidity sensor with a calibrated reference across relevant test conditions | Reference and DUT readings, error, response |
| V-10 | Humidifier low-water response | Simulate low/empty water condition and verify actuator shutdown and alarm | Water level, response, repeatability |
| V-11 | Power interruption/restart | Interrupt and restore power under controlled conditions | State on restart, default outputs, data integrity |
| V-12 | Logging and RTC | Verify timestamp accuracy, interval, rollover, missing data, and clock backup | Log files, reference time comparison |
| V-13 | UI and alarm behaviour | Verify display accuracy, button operation, alarm visibility, and fault-state indication | Test script, observations, screenshots/photos |
| V-14 | Electrical safety assessment | Specialist assessment of protective earthing, leakage, insulation, dielectric strength, wiring, temperature rise, and applicable requirements | Formal test reports and instrument records |

## General test procedure

For every test:
1. Assign a unique test ID and revision.
2. State the objective and linked requirement.
3. Define setup, test load, ambient conditions, and hazards.
4. List instruments, serial/model identifiers, range, resolution, and calibration status.
5. Define steps and acceptance criteria before testing.
6. Record raw observations without editing.
7. Calculate results and uncertainty where appropriate.
8. Record deviations, failures, corrective actions, and retest status.
9. Obtain independent review for safety-critical tests.

## Test controls

- Do not use an infant or any patient as a test load.
- Do not leave an energized heater unattended.
- Use suitable overcurrent protection and an appropriate test environment.
- A software-controlled heater test is not sufficient to verify independent protection.
- Do not claim compliance from a limited set of bench tests.
- Stop testing if wiring, insulation, temperature rise, unexpected actuation, or equipment condition becomes unsafe.

## Release gate

No clinical or patient-facing use is permitted on the basis of this plan. Any future clinical evaluation requires completed design controls, formal risk management, applicable standards-based testing, regulatory authorization, and clinical governance.