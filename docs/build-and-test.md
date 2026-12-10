# Build stages and acceptance tests

No tests below have been recorded as passed. Keep results, firmware versions, photos and measurements in a dated test log.

## Group 1: control bench

Obtain Teensy 4.1, USB data cable, Pololu 2806, receiver/transmitter with a spare mode channel, three receiver-to-mux female/female servo leads, suitable signal wiring, MAX10 G2 and a supported power source. Use the existing vehicle servo or a suitable test servo. For motor tests, use a mechanically unloaded, secured compatible motor; resolve the final drivetrain choice before buying specifically for vehicle installation.

1. With batteries disconnected, inspect pin orientation and continuity. Confirm VM does not connect to Teensy VIN/3.3 V and S positive pins are unused.
2. Check BEC voltage and the supported ratings of every servo and receiver. Verify there is only one supply on VM.
3. Test receiver steering and throttle first, including transmitter-off failsafe.
4. Install mux master inputs and outputs. Confirm manual operation with Teensy disconnected and Jetson off.
5. Generate centred Teensy pulses, initially checking with a scope/logic analyser. Select auto only after neutral is confirmed.
6. Calibrate ESC endpoints according to the official manual; keep wheels off the ground. Avoid prolonged full-speed no-load motor operation.
7. Verify transmitter-switch takeover while software is running, stalled, disconnected and restarting.
8. Test Jetson command loss, USB unplug, receiver loss, MCU reset and simulated firmware hang. Record actual motor stopping behavior, not just displayed state.

Do not advance to ground driving while any actuator can restart unexpectedly or continue with stale commands.

## Group 2: power and telemetry

Install computing-battery INA260 and traction Hall sensor/ADC with protected wiring. Compare voltage against a multimeter and current against a suitable reference over the expected range. Calibrate zero current and verify direction. Check temperatures and voltage sag under load. Validate power and Wh integration over a timed run.

Bench-test 30850503 separately, record raw frames, verify bus voltage before connecting MCU, and compare reported RPM against a tachometer. Record unsupported/missing fields. Do not make autonomy depend on unvalidated RPM.

## Group 3: vehicle integration

Resolve motor torque/thermal suitability, pinion pitch/bore, motor mount and ESC brake/reverse behavior. Fit low-mounted batteries, insulated power distribution and weather-protected electronics. Check servo supply current, steering endpoints, suspension travel, driveline clearance and loaded centre of gravity. Calibrate angle sensor and wheel-speed estimate. Begin low-speed runs with a spotter and working remote takeover; log motor/ESC/regulator temperatures and stopping distance.

## Group 4: perception and autonomy

Validate chosen camera/depth/LiDAR models with the installed JetPack/ROS version before permanent mounting. Test outdoor sunlight, grass, thin obstacles and reflective surfaces. Measure USB bandwidth and power peaks with all sensors active. Establish localization and repeatable stop-on-obstacle behavior before waypoint driving.

## Group 5: accessories

Add lights one group at a time and verify current limits. Add pan/tilt hardware after checking payload, servo current, cable travel and camera transforms. Preserve access to batteries, body mounts and emergency disconnection.

## Test log template

| Date | Hardware / firmware | Test and expected behavior | Measured result | Pass / fail | Follow-up |
|---|---|---|---|---|---|
| Pending | Pending | Manual takeover with USB unplugged | Not run | Not run | Bench assembly |
