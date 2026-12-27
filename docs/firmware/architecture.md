# Firmware Architecture

## Scope

This document records firmware responsibilities and known interface notes. It is not a source-code specification and does not imply that all listed functions are implemented.

## Functional responsibilities

The firmware concept is expected to:
1. initialize peripherals and perform startup checks;
2. acquire chamber temperature and humidity measurements;
3. validate sensor readings and detect missing or implausible values;
4. implement the selected temperature-control strategy;
5. command heating and permitted actuators through appropriately rated hardware drivers;
6. update the user interface and show system/fault status;
7. maintain time and write selected records;
8. enter a defined safe state when a detected fault requires shutdown.

The firmware must never be the only protective layer against hazardous overheating.

## Documented implementation notes

- Arduino Nano Every used in the controller/display concept.
- DHT22/AM2302 humidity sensing explored.
- Thermistor divider input documented at A1 in one iteration.
- Heating indicator LED documented on digital pin 4.
- Three active-low buttons documented on D7, D6, and D5.
- A separate display controller/slave arrangement and ILI9488 TFT were explored.
- DS1302 real-time clock considered for periodic logging.
- PID values Kp=50, Ki=0.5, Kd=20 were recorded as trial parameters, not validated settings.

These pin assignments and parameters may belong to different firmware revisions. A version-controlled pin map and firmware release record are required before hardware integration.

## Control and fault handling

Specify the control loop period, sensor filtering, plausibility limits, actuator update rate, output limits, anti-windup strategy, startup behaviour, and behaviour after a reset. Define what happens for:
- open-circuit or short-circuit temperature sensor;
- implausible or stale sensor data;
- controller reset or watchdog timeout;
- display or RTC communication failure;
- fan disconnection or stall;
- low water level;
- over-temperature trip;
- brownout or loss and restoration of power.

For each fault, document detection method, response, alarm, logging, latching/recovery behaviour, and verification test. The final safe state must be established through hazard analysis and testing.

## Data logging

Define record format, units, timestamp source, sampling interval, storage medium, handling of invalid values, clock-loss indication, and behaviour when storage is full. Never silently substitute a plausible value for a failed sensor reading.

## Software quality practices

- Keep hardware drivers, sensor acquisition, control logic, safety-related state handling, display, and logging as separate modules.
- Use named constants and documented units.
- Avoid blocking delays in time-critical monitoring and control paths.
- Add compile-time configuration for board revision and sensor calibration.
- Record firmware version and build configuration in each test record.
- Review dependencies and pin library versions.
- Test logic with simulated sensor values and fault injection before connecting heaters or other high-energy loads.