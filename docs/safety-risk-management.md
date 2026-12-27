# Preliminary Safety and Risk-Management Notes

## Status

This is an initial engineering hazard prompt list, not a completed risk-management file. It does not replace a formal risk-management process, clinical risk review, or assessment against applicable medical-device standards.

## Hazard topics to assess

| Hazard area | Example hazardous situation | Risk-control topics to investigate | Verification evidence |
|---|---|---|---|
| Excessive temperature | Heating continues after sensor, firmware, or switching fault | Independent over-temperature protection; suitable sensor placement; safe shutdown; alarm; latching reset | Fault injection and independent trip testing |
| Low or uneven temperature | Heater or fan underperforms; chamber gradients remain undetected | Multiple-point thermal characterization; airflow design; sensor plausibility checks | Warm-up, stability, uniformity, and fan-fault tests |
| Sensor failure | Open, short, drift, detachment, or incorrect calibration | Fault detection; calibration; secure placement; explicit invalid state | Sensor fault injection and calibration records |
| Airflow failure | Fan failure, blocked inlet/outlet, or duct obstruction | Fan monitoring; obstruction assessment; thermal response analysis | Fan and obstruction tests |
| Humidification fault | Low water, leakage, condensation, contamination, or uncontrolled moisture | Low-water shutdown; leak containment; cleanable materials; maintenance procedure | Low-water, leak, cleaning, and humidity tests |
| Electrical shock/fire | Insulation fault, inadequate wiring, short circuit, overload, or liquid ingress | Protective earthing/isolation, fusing, wire sizing, enclosure, ingress controls, thermal protection | Competent electrical safety assessment |
| Power interruption | Loss of control or unexpected restart after restoration | Defined de-energized state, restart checks, alarm and log | Power interruption/restart test |
| Incorrect user interaction | Accidental setting change or misunderstood display/alarm | Clear controls, access control for critical settings, alarm prioritization, usability evaluation | Human-factors review |
| Cleaning and infection control | Retained moisture, inaccessible surfaces, material degradation | Cleanable design, validated cleaning instructions, material compatibility | Cleaning/accessibility assessment |
| Data loss or incorrect time | Missing or misleading records | RTC monitoring, explicit fault indication, data integrity checks | Logging and power-loss tests |

## Risk-management workflow

1. Define intended use, users, use environment, and reasonably foreseeable misuse.
2. Identify hazards, hazardous situations, and sequences of events.
3. Estimate and evaluate risks using a documented method and acceptance policy.
4. Select risk controls in priority order: inherently safe design, protective measures, then information for safety.
5. Verify implementation and effectiveness of each control.
6. Evaluate residual risk and overall residual risk.
7. Review production, maintenance, and post-deployment information if the project ever advances beyond a prototype.

## Safety-critical design principles

- Do not rely on firmware as the only barrier against dangerous heating.
- A separate comparator circuit is not automatically independent; analyze shared sensors, supplies, wiring, switching elements, and common-cause failures.
- Define safe behaviour on loss of power and on restoration of power.
- Ensure alarms are detectable and meaningful; do not equate an LED indicator with an effective alarm.
- Verify the complete system, not only individual components.
- Keep a traceable record of hazards, controls, tests, and design revisions.

## Regulatory and clinical boundary

No patient use is permitted. Any clinical investigation or deployment would require formal review by qualified biomedical engineering and clinical teams, institutional and regulatory authorization, and evidence appropriate to the device's intended purpose and risk class.