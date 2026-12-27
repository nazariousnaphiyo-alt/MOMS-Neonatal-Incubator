# Hardware and Electronics

## Current architecture concept

The electronics are being developed as modular subsystems rather than a single densely integrated board. The intended partition is:

- **Main controller board:** microcontroller, sensor interfaces, control logic interfaces, and screw-terminal/header connections. The design intent is to avoid routing 12 V load power through this board.
- **12 V power and analogue-control board:** 12 V input distribution, appropriate protection, 5 V regulation for designated loads, and the proposed analogue temperature-protection/control circuitry.
- **Display board:** TFT display and its required interface.
- **Buttons board:** user input switches; documented button inputs D7, D6, and D5 were active-low in one interface iteration.
- **Water-level board:** water-level sensing interface and signal conditioning.

This is a proposed partition. The final schematic, PCB revisions, connector pinouts, and board-to-board interface definitions must be added once frozen.

## Controller and user interface

Project notes describe an Arduino Nano Every as the controller and a separate display arrangement using a 3.5-inch DFRobot ILI9488 TFT. A TFT slave/controller arrangement and serial or other inter-board communications have been explored. A previous pin note records a display slave address of 8; verify the actual firmware and bus configuration before relying on it.

A GT911 touch controller was previously not detected. Do not assume touch functionality is available; the documented button interface is the more reliable current user-input concept.

## Sensors

### Temperature

Thermistor-based sensing has been explored. One documented divider used a nominal 2 kΩ thermistor at 25 °C, a 3.3 V excitation, and a 2.36 kΩ resistor to ground, with the midpoint connected to A1. The actual thermistor type, beta/Steinhart–Hart coefficients, tolerance, excitation, ADC reference, wiring, and calibration curve must be confirmed.

A separate skin-temperature thermistor input was documented. It must be clearly distinguished from chamber-air sensing in wiring, firmware, display labels, and test records.

An MLX90614 non-contact sensor was removed from the design notes because measurements at roughly 15 cm were considered insufficiently reliable for the intended arrangement.

### Humidity

A DHT22/AM2302 sensor was considered for humidity measurement. Confirm the exact module, library, supply, pull-up arrangement, sampling interval, accuracy limits, and placement. Sensor readings must be compared with a suitable reference instrument.

### Timekeeping and logging

A DS1302 real-time clock was selected as a logging concept. A four-hour logging interval from 09:00 was previously described, alongside an 08:00 clinician sheet concept. Confirm whether this schedule remains current. Test clock drift, battery backup, timestamps, rollover, and data retention.

## Heating and actuator interfaces

Earlier versions used a bulb heater; a later iteration considered a coil heater. A 1500 W heater was mentioned as a candidate, not confirmed as installed. Do not select switching devices, wire gauges, fuses, connectors, or enclosures based on this historical note. Final heater voltage, current, power, thermal behaviour, and switching method must be established first.

The fan concept used an 80 mm, 12 V, 0.18 A fan. A 2N2222A-based control concept was explored. Confirm the actual fan startup/stall current and driver dissipation; a small signal transistor may be unsuitable for a particular motor or switching arrangement without checking its ratings and flyback/transient protection.

## Protective circuit concept

An independent over-temperature cut-off concept used an LM393 comparator, an NTC sensor, a latching relay, and manual reset. It is not yet demonstrated as an independent safety system. Review:
- whether it remains functional if the main controller, its power supply, or firmware fails;
- sensor placement and single-fault behaviour;
- comparator reference stability and trip tolerance;
- relay contact ratings and failure modes;
- reset interlock and prevention of automatic restart;
- wiring and thermal coupling;
- response time and periodic proof testing.

A software alarm alone is not an independent protective cut-off.

## Power architecture and PCB review

The planned 12 V board includes 5 V regulators and analogue circuitry, while the main controller board is intended to avoid carrying 12 V load power. Before fabrication, produce:
- complete schematics and annotated net names;
- connector pinout and cable schedule;
- current budget and regulator thermal calculations;
- fuse and reverse-polarity/transient protection strategy;
- creepage/clearance and isolation review where applicable;
- grounding and return-current plan;
- PCB design-rule and manufacturing checks;
- assembly and inspection procedures.

Never assume that separating boards or sharing a ground makes a system safe. Mains isolation, protective earthing, leakage current, accessible conductive parts, and medical electrical safety require specialist assessment.