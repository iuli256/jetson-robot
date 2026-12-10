# Jetson Robot — autonomous TRX-6 hauler

Project documentation for a walking-speed outdoor robot based on the **Traxxas TRX-6 Flatbed Hauler with winch, 88086-84**, NVIDIA Jetson Orin Nano and Teensy 4.1.

**Status: design and procurement planning. No complete hardware integration, firmware or autonomous driving has been validated.** This repository records the design discussed through 10 December 2026, including corrections to earlier proposals. It is not a tested assembly kit.

## Goals

- Drive outdoors on paths and grass at walking speed.
- Retain standard RC driving and transmitter-selected takeover independent of Jetson.
- Add RGB vision, depth sensing and LiDAR.
- Monitor motor RPM, estimated vehicle speed, actual steering angle, battery voltage, current and power.
- Control lights; later add a pan/tilt RGB camera.
- Use separate traction and computing batteries; initial complete-build budget €3,500+.

## Read before ordering

1. [Architecture and decisions](docs/architecture.md)
2. [Components and purchase links](docs/components.md)
3. [Teensy, ESC, steering and multiplexer wiring](docs/control-wiring.md)
4. [Batteries, power monitoring and lights](docs/power-and-lights.md)
5. [RPM and Hobbywing telemetry](docs/telemetry.md)
6. [Software interfaces](docs/software.md)
7. [Build stages and acceptance tests](docs/build-and-test.md)
8. [Compatibility and open issues](docs/compatibility.md)
9. [Manufacturer references](docs/references.md)
10. [Earlier concept artwork](docs/assets/README.md)

## Critical design limits

- The **Justock 21.5T HW30408012 is a bench-test candidate, not an approved final motor for the loaded TRX-6**. Hobbywing warns against heavy vehicle applications for this motor family.
- MAX10 G2 is listed for Hobbywing adapter 30850503. That does **not** establish a working Jetson/Teensy decoder. The protocol interface and RPM scaling still need bench validation.
- MAX10 G2S is not approved as an interchangeable telemetry substitute without checking its exact firmware and documentation.
- Hardware RC selection does not automatically detect frozen autonomous commands. Timeouts, watchdogs and fault tests remain necessary.
- Prices and stock are not guaranteed. Verify exact part numbers, regional radio versions, dimensions and seller checkout terms before purchase.

Documentation contains proposed wiring and interfaces, not runnable control software. No license for the repository has been selected; linked manufacturer materials remain owned by their respective owners.
