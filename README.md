# MOMS — Maternal-Oriented Monitoring System for Neonates

MOMS is a student-led biomedical engineering project developing a low-cost, maintainable neonatal incubator prototype for resource-constrained healthcare environments.

**Project status:** Engineering prototype under development. This repository documents the design, implementation decisions, and planned verification work. It does not demonstrate clinical safety, regulatory approval, or conformity with an incubator standard.

> **Safety notice:** This prototype is not approved for clinical use and must not be used to provide care to an infant. Neonatal incubators are life-supporting medical devices. Any future clinical evaluation requires qualified clinical and biomedical engineering oversight, formal risk management, electrical and performance testing, and applicable regulatory authorization.

## 1. Project purpose

The project explores whether an incubator can be designed around locally maintainable construction, accessible components, modular electronics, and documented engineering verification. The work is motivated by the practical challenges of maintaining medical equipment where specialist parts, service support, and replacement devices may be difficult to obtain.

The project is not intended to replace established, certified neonatal incubators.

## 2. Design goals

The current engineering goals include:

- Controlled thermal environment with a nominal chamber temperature target in the 36.5–37.5 °C range.
- Forced-air circulation designed to reduce temperature gradients within the chamber.
- Humidity monitoring and a controlled humidification concept.
- Temperature sensing, display, alarms/protective functions, and time-stamped data logging.
- Modular electronics that separate low-voltage control electronics from 12 V loads and power distribution.
- Construction and maintenance using components and fabrication methods that can be sourced or serviced locally where practical.
- A documented verification process, including temperature stability, spatial uniformity, fault response, and electrical safety.

These are design goals, not verified performance claims. The temperature range is not a clinical prescription and does not establish suitability for any infant.

## 3. Current design snapshot

The design has evolved through several iterations. The following reflects the project notes available at the time this repository was created; individual items may change as the design is verified.

| Subsystem | Current design direction / documented work |
|---|---|
| Chamber | Approximately 25 L concept; glass viewing panel and a framed enclosure are being explored. |
| Heating | Earlier bulb-heater iteration; later coil-heater concept. Final installed heater and power rating must be confirmed. |
| Temperature control | PID control has been explored, with recorded trial parameters Kp=50, Ki=0.5, Kd=20. These are not validated settings. |
| Temperature sensing | Thermistor-based sensing has been explored. A skin-temperature thermistor input was also documented; chamber-control and patient-skin measurements must remain distinct. |
| Humidity | DHT22/AM2302 humidity sensing and a fan-assisted humidification concept have been explored. |
| Air circulation | 12 V fan, ducting, plenum, and baffle concepts intended to distribute warmed air. |
| User interface | Arduino Nano Every controller/display arrangement with a 3.5-inch ILI9488 TFT concept and active-low buttons. |
| Data logging | DS1302 real-time clock concept; a four-hour logging interval was documented. |
| Independent protection | An LM393/NTC over-temperature trip with a latching relay and manual reset has been considered. Independence and fail-safe behaviour remain to be demonstrated. |
| Electronics packaging | Modular PCB concept: controller, 12 V/power and analogue-control board, display, buttons, and water-level sensing. |

Do not treat this table as a final bill of materials or as proof that every subsystem is currently assembled and operational.

## 4. Repository map

- `docs/system-overview.md` — system purpose, boundaries, and operating concept.
- `docs/requirements-and-design-targets.md` — design targets and verification status.
- `docs/hardware/electronics.md` — controller, sensors, power, protection, and PCB partitioning.
- `docs/mechanical/airflow-and-chamber.md` — chamber, airflow, ducting, and humidification design notes.
- `docs/firmware/architecture.md` — firmware responsibilities and documented interfaces.
- `docs/testing/verification-plan.md` — proposed engineering verification plan.
- `docs/testing/test-record-template.md` — blank test-record template; no results are pre-filled.
- `docs/safety-risk-management.md` — preliminary hazards and risk-control topics.
- `docs/references.md` — standards and technical references.
- `CONTRIBUTING.md` — documentation and engineering contribution guidance.

## 5. Development approach

The project should progress through controlled engineering stages:

1. Freeze and document the current system architecture and component selections.
2. Review requirements, interfaces, wiring, power distribution, and failure modes.
3. Complete subsystem bench testing.
4. Complete chamber-level thermal and humidity characterization using calibrated instruments.
5. Verify alarms, independent protective cut-outs, and fault responses.
6. Complete electrical safety and applicable standards-based assessment with competent specialists.
7. Only after the above, consider a properly governed clinical evaluation pathway.

Every test record should identify the test article and revision, instruments and calibration status, environmental conditions, method, raw observations, pass/fail criteria, deviations, and reviewer.

## 6. Standards and regulatory position

IEC 60601-2-19, including applicable amendments, is a key reference for infant incubators. Listing or studying a standard does not mean this prototype complies with it. The applicable edition, national adoption, general collateral standards, essential performance, risk-management requirements, and regulatory pathway must be confirmed with qualified specialists and the relevant authority.

## 7. Project principles

- **Evidence over claims:** distinguish measured results from targets, estimates, and design intentions.
- **Safety before features:** protective functions and failure behaviour take priority over interface polish.
- **Maintainability:** document connectors, test points, replacement procedures, and locally serviceable parts.
- **Traceability:** link each requirement to its design implementation and verification evidence.
- **Version control:** record hardware revisions, firmware versions, and test configurations.

## 8. Contributions and contact

Engineering feedback, peer review, and suggestions for verification are welcome through GitHub Issues. Please do not submit patient-identifiable information or clinical data to this public repository.

**Project lead:** Nazarious Naphiyo  
**Institution:** Malawi University of Business and Applied Sciences (MUBAS)  
