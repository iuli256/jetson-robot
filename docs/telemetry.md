# Motor RPM, speed and telemetry

## What is and is not established

Hobbywing's [30850503 adapter page](https://www.hobbywing.com/en/products/telemetry-adapter) lists **EZRUN MAX10 G2** among supported ESCs and describes transmitter telemetry including current, voltage and RPM. The adapter is intended for compatible Futaba, FrSky, JETI or JR equipment; it is not a documented USB device or Jetson API.

Proposed experimental path:

```text
MAX10 G2 telemetry/program interface
  --> Hobbywing 30850503 configured for supported FrSky telemetry
  --> verified voltage conversion + half-duplex electrical interface
  --> Teensy polling / decoder
  --> USB serial --> Jetson
```

**No tested decoder, complete protected interface schematic, pin mapping or working data capture has been produced for this exact chain.** Do not wire it as an ordinary UART based only on connector appearance. Confirm adapter power, ground, bus voltage, inversion, polling, field identifiers, update frequency and error checks. Save raw frames during development. A generic FrSky library alone does not prove that the Hobbywing fields are decoded correctly.

Do not connect this adapter to the RadioMaster ER8 ELRS/CRSF telemetry port as though it were FrSky S.Port. A supported transmitter/receiver combination can be used as an independent validation reference, but that is a different integration.

## RPM interpretation

The Justock HW30408012 is a two-pole motor. If a data field is electrical RPM, mechanical RPM = electrical RPM / pole pairs, where pole pairs = poles/2. If the ESC already reports mechanical RPM, do not divide again. Determine field semantics experimentally with an optical tachometer and manufacturer settings. Do not assume that positive RPM conveys forward/reverse direction.

The Fusion Pro 2300KV 30120402 was previously considered. No manufacturer-documented external telemetry interface was established for it, so it is not the selected path for software-readable RPM.

## Vehicle speed

Estimated speed in m/s = motor_RPM × effective_tyre_circumference_m / (60 × total_reduction).

Include pinion/spur, gearbox ratio and axle/portal reductions. Recalculate for the TRX-6's selected gear. Gear state must be known, not assumed from the last command. Tyre compression and wheel slip mean motor-based speed is not ground truth.

A wheel or drivetrain magnetic encoder is a useful independent fallback. Validate mounting clearance, counts per revolution and direction sensing; its exact parts remain unselected. Compare distance over a measured course. Use visual odometry or other ground-referenced sensing to estimate slip if needed.

## Steering feedback and batteries

AS5600 is a proposed magnetic angle sensor mounted to a suitable steering linkage with a diametric magnet. Calibrate measured sensor angle against actual road-wheel angle over the usable travel; linkage motion is not necessarily linear. Allow for backlash. Motor RPM and steering commands do not measure actual wheel angle.

Independent branch voltage/current sensors remain useful even if ESC telemetry works. ESC current is not the total of both batteries and may not capture every accessory branch. See [power monitoring](power-and-lights.md).
