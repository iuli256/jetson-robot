# Proposed software interfaces

No firmware or Jetson control application is implemented in this repository yet.

## Jetson

Select a JetPack release supported by the exact Orin Nano kit, then choose a compatible Ubuntu/ROS 2 combination. Verify each camera and LiDAR driver's ARM64 support and dependencies against that release before purchase. Plan nodes or services for perception, localization, path planning, command arbitration, serial transport, data logging and a local dashboard. Use stable device identifiers and recover from USB reconnection.

## Teensy

Responsibilities:

1. Start disarmed with neutral throttle; generate bounded RC pulses on pins 2 and 3.
2. Parse complete, validated Jetson commands without blocking the control loop.
3. Reject out-of-range values and stale commands; require explicit arming after faults.
4. Command neutral after a proposed 200 ms communication timeout, then require rearming. Tune this timeout against measured stop distance and latency.
5. Run a hardware watchdog; test the MCU's actual output behavior through reset and hangs.
6. Sample battery and steering sensors; report validity, units and timestamps.
7. Add the ESC telemetry decoder only after bench validation.

The receiver owns the physical mux selection. Teensy does not need receiver signals to make manual takeover work. If software needs receiver/mode observation, add verified voltage conversion before any Teensy input and document the added circuit.

## Suggested USB serial messages

These JSON lines are an interface proposal, not an existing API:

```json
{"type":"command","seq":42,"armed":false,"throttle_us":1500,"steering_us":1500}
```

```json
{"type":"telemetry","uptime_ms":125000,"last_command_seq":42,"armed":false,"traction_v":11.8,"traction_a":2.1,"compute_v":11.7,"compute_a":3.4,"motor_rpm":null,"wheel_angle_deg":null,"faults":["rpm_unavailable"]}
```

Use a bounded line length, explicit units, monotonically increasing sequence numbers, a local receipt timestamp for the timeout, and message-version negotiation. Distinguish invalid/unavailable readings from zero. Add integrity checking appropriate to the final framing. Use desired speed/angle at the Jetson level only after a calibrated mapping or feedback controller exists; raw microsecond commands are for initial actuator testing.

## Logging and autonomy

Log command source, command age, arm state, battery data, fault transitions and sensor validity. Do not infer actual mux mode solely from requested mode. Establish fixed sensor transforms and timestamp synchronization. Begin with recording and teleoperation, then supervised low-speed autonomy in a clear area. Manual takeover remains available at every stage.
