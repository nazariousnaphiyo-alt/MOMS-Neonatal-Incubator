# System Overview

## Purpose

MOMS (Maternal-Oriented Monitoring System for Neonates) is an engineering prototype exploring a maintainable neonatal incubator architecture for resource-constrained settings. The system concept combines a thermally controlled enclosure, forced-air circulation, humidity monitoring, a user interface, logging, and protective functions.

This document describes the design concept, not a clinically approved operating procedure.

## System boundary

The prototype architecture can be divided into these functional subsystems:

1. **Chamber and enclosure:** provides the physical environment and access for observation and care.
2. **Heating:** adds thermal energy to the circulating air.
3. **Air circulation and distribution:** moves conditioned air through ducts/plenum and into the chamber.
4. **Sensing:** measures chamber/environmental variables. Any patient skin-temperature measurement is a separate measurement channel and must not be confused with chamber air temperature.
5. **Control:** reads sensors and commands heating and other actuators.
6. **Humidity subsystem:** monitors humidity and explores controlled moisture addition.
7. **User interface and alarms:** communicates measured values, system state, and faults.
8. **Data logging:** records selected measurements with time information.
9. **Independent protective layer:** intended to interrupt hazardous heating if the primary control system fails.

## High-level signal and energy flow

- Electrical input supplies low-voltage control electronics and higher-current loads.
- Sensors provide measurements to the controller.
- The controller compares measured conditions with configured targets and commands the heating and circulation subsystems.
- Warmed, circulated air is distributed through a plenum and chamber vents.
- The display presents measurements and system status; the logger stores time-stamped records.
- A separate over-temperature protective circuit is intended to act independently of normal firmware control.

The final electrical architecture must define isolation, grounding, fusing, wire ratings, connector ratings, and safe separation of power and signal circuits. A shared ground alone does not establish electrical safety.

## Operating concept

The intended engineering sequence is: power-on self-check; sensor plausibility checks; display of system state; controlled operation under defined test conditions; continuous monitoring; protective shutdown and fault indication when an abnormal condition is detected; and logging of relevant events.

The actual state machine, startup conditions, alarm priorities, and recovery behaviour must be specified and verified before any safety claim is made.

## Known design context

- Chamber concept documented at approximately 25 L.
- Nominal temperature design target documented as 36.5–37.5 °C.
- Forced-air architecture with a fan, duct, plenum, and baffles.
- DHT22/AM2302 humidity sensor concept.
- Thermistor-based temperature sensing.
- Arduino Nano Every-based control/display concept.
- DS1302 real-time clock logging concept.
- Independent over-temperature trip concept using an analogue comparator and latching relay.

These details are design notes and may not describe the latest physical build. Confirm the current revision before fabrication or testing.

## Critical boundaries

MOMS is not a substitute for a certified incubator. No infant should be placed in this prototype. Bench testing with suitable thermal loads and calibrated instruments is not clinical validation. Any future clinical study requires institutional review, clinical governance, regulatory authorization, and a validated device.