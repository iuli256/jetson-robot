# Architecture and design decisions

## System layout

```mermaid
flowchart TD
  J[Jetson Orin Nano] <-->|USB serial| T[Teensy 4.1]
  RGB[RGB camera - selection pending] --> J
  D[Depth camera - selection pending] --> J
  L[LiDAR - selection pending] --> J
  R[RC receiver] -->|Throttle and steering| M[Pololu 2806 multiplexer]
  R -->|Manual / Auto switch| M
  T -->|Throttle and steering pulses| M
  M --> E[MAX10 G2 ESC]
  M --> S[Steering servo]
  E --> MOTOR[Brushless motor - final choice pending]
  E -.->|30850503 + protected interface - unvalidated| T
  A[Actual steering angle sensor] --> T
  P[Battery voltage and current sensors] --> T
  T --> LIGHTS[Light drivers]
```

The Jetson handles perception, planning, logging and the dashboard. Teensy handles deterministic actuator commands, sensor sampling and command timeouts. The receiver selects manual versus autonomous inputs directly at the multiplexer.

## Why these choices

| Choice | Reason | Limit |
|---|---|---|
| TRX-6 flatbed | Low-speed off-road drivetrain and deck for computing/sensors | Loaded mass, centre of gravity and packaging require measurement |
| Jetson Orin Nano | GPU-supported perception and robotics software | Whole-system power and exact sensor/JetPack compatibility must be checked |
| Teensy 4.1 | Timer outputs, multiple serial interfaces, USB and ample I/O | GPIO is 3.3 V only; not 5 V tolerant |
| USB between Jetson and Teensy | Convenient serial data plus bench power; avoids Jetson GPIO pinmux setup | Requires robust cable retention and reconnect handling; not galvanically isolated |
| Hardware RC multiplexer | Remote takeover can bypass Jetson and Teensy command generation | Does not itself detect frozen MCU output |
| Two batteries | Computing can remain powered when traction is switched off | Additional weight; deliberate common-ground design required |
| Independent battery sensors | Measures branch consumption even if ESC telemetry is unavailable | Needs current-range, thermal and calibration checks |

An ESP32-S3 is also capable of this control role. Teensy is a project preference, not a requirement or proof that ESP32 is unsuitable. Jetson UART can replace USB with correct 3.3 V wiring, pinmux configuration and separate MCU power, but USB is simpler for the initial build.

## Mechanical layout

Place batteries low, secure the Jetson on a ventilated protected mount, and use strain relief on all cables. Mount the navigation depth camera and LiDAR rigidly to the chassis. A later moving RGB camera needs reported pan/tilt angles and changing transforms if its images are used for navigation. Keep an accessible traction disconnect. Verify body, winch, suspension and steering clearance before drilling.

Factory gearbox, differential-lock and winch functions need separate review. Do not assume one four-channel multiplexer covers every stock function. Do not infer a Jetson-compatible winch interface from its wireless remote.
