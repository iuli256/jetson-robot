# Batteries, power monitoring and lights

## Proposed two-battery layout

```text
TRACTION BATTERY + --> disconnect / suitable protection --> Hall current path --> ESC +
TRACTION BATTERY - -----------------------------------------------------------> ESC -
                                      ESC BEC --> RC / mux / servos

COMPUTING BATTERY + --> fuse --> INA260 VIN+ [shunt] VIN- --> DC/DC input +
COMPUTING BATTERY - ---------------------------------------> DC/DC input -
                                                   DC/DC --> Jetson / peripherals

Teensy ground ---- signal ground ---- RC / ESC ground
```

Positive terminals of the two batteries must not be joined. Nonisolated control signals require a deliberate common ground. Route heavy traction return current separately from sensor and MCU ground wires; USB can otherwise become an unintended return path. Use properly rated wiring, connectors, strain relief, fuses and an accessible battery disconnect. Final ratings depend on measured loads and wire capacity.

## Computing battery: INA260

Adafruit #4226 measures voltage, current and power over I2C using an integrated shunt. Its 0–36 V measurement range and up-to-15 A continuous rating make it a candidate for the computing battery branch, subject to board temperature and connector limits. It is **not the recommended traction-current sensor**.

Place it before the DC/DC converter to include converter losses. VIN- is the load-side positive connection, not battery negative. Supply the breakout logic from 3.3 V and keep I2C pull-ups at 3.3 V for Teensy. Connect SDA to Teensy 18, SCL to 19 and logic GND to common ground. Verify the actual board pin labels.

Example design estimate: 60 W at 11.1 V and 90% conversion efficiency draws about 6 A. Measure startup and peripheral peaks. Fit protection sized for the complete branch. The sensor is not a charger, cell balancer or automatic low-voltage cutoff.

## Traction battery: Hall sensor and ADC

Proposed sensor: **Pololu #5273, ACS72981 ±100 A, 3.3 V**. Its nominal zero point is 1.65 V and sensitivity is 13.2 mV/A. Its range does not by itself establish the safe continuous current of the whole installed assembly.

- Heavy battery positive conductor passes through the sensor's high-current path, with orientation checked for positive consumption.
- Sensor logic VCC = 3.3 V; GND = MCU ground; OUT goes to ADS1115 A0.
- ADS1115 VDD = 3.3 V; SDA/SCL share Teensy pins 18/19.
- Determine current from calibrated `(Vout - zero_offset) / sensitivity`.
- Use a 47 kΩ upper / 10 kΩ lower divider to measure a **3S maximum 12.6 V** pack on A1: approximately 2.21 V at full charge. Add appropriate filtering and input protection before vehicle use. This is a proposed ratio, not a complete transient-protected PCB design.
- Scale battery voltage by 5.7. Calibrate resistor and ADC errors.

An ADS1115 full-scale setting above 3.3 V does not make its input pins tolerant of voltages above its supply. Verify I2C addresses do not conflict (INA260 normally 0x40; ADS1115 normally 0x48). Low-rate sampled telemetry will not capture every PWM or fault-current spike.

Compute signed electrical power P = V × I and integrate Wh = sum(P × dt)/3600 and Ah = sum(I × dt)/3600. Keep computing and traction totals separate; their powers can then be added for total battery draw.

## Regulators

Mean Well RSD-60G-12 is a proposed 9–36 V input, 12 V/5 A supply for the Jetson branch. Verify the exact Jetson carrier's input requirements, barrel connector dimensions and polarity. Check peripheral startup peaks against converter capacity. Pololu D36V50F5 #4091 is a candidate 5 V regulator for supporting electronics; derate for input voltage, enclosure and temperature. A 3S pack needs a compatible charger and low-voltage management on each battery branch.

## Lighting

Use separate low-side MOSFET channels for new head, rear and indicator groups. Adafruit #5648 is a candidate 3.3 V logic driver; check its current, voltage and thermal limits against each group. It is not a constant-current LED driver: use voltage-rated lamps or properly designed LED current limiting. A GPIO drives only the module's control input, not lamp power.

Do not connect raw battery voltage to factory LEDs. Retain the appropriate Traxxas regulated lighting module (8028 where applicable). A relay such as Pololu #2804 can switch supply to a complete factory lighting module after checking its requirements; this does not establish support for dimming or individual factory lamp control. Factory light wiring and compatibility remain to be inspected.
