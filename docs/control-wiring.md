# Control wiring: Teensy, MAX10 G2 and Pololu 2806

Assumptions: Teensy 4.1, Pololu assembled multiplexer #2806, MAX10 G2 80A HW30102604, a conventional three-wire steering servo, and an RC receiver with an available mode-switch PWM channel.

## Connection diagram

This shows connections, not the physical arrangement of header rows.

```text
Jetson -- USB data/power --> Teensy 4.1
                              pin 2 ----------------> S1 signal
                              pin 3 ----------------> S2 signal
                              GND ------------------> S1 GND

RC receiver throttle (usually CH2) -- 3 wires -------> M1
RC receiver steering (usually CH1) -- 3 wires -------> M2
RC receiver spare mode-switch channel -- 3 wires ---> SEL

                        POLOLU 2806
                        OUT1 -- 3 wires --> MAX10 G2 throttle plug
                        OUT2 -- 3 wires --> Steering servo

Traction battery --> MAX10 G2 --> A/B/C power leads --> Motor
```

| Port | Ground pin | Middle power pin | Signal pin |
|---|---|---|---|
| M1 | Receiver GND | Receiver positive rail | Receiver throttle |
| M2 | Receiver GND | Receiver positive rail | Receiver steering |
| SEL | Receiver GND | Receiver positive rail | Receiver mode switch |
| S1 | Teensy GND | **Leave empty** | Teensy pin 2 |
| S2 | Common ground already connected at S1 | **Leave empty** | Teensy pin 3 |
| OUT1 | ESC throttle ground | ESC BEC output | ESC throttle signal |
| OUT2 | Servo ground | Servo supply | Servo signal |

On each channel, GND is the row toward the board edge, positive is the middle row, and signal is toward the inside. Follow the board markings and [official pinout](https://www.pololu.com/docs/0J60/all#7.1), not an assumed connector orientation.

The M, SEL and OUT positive pins share the VM rail. S positive pins share a separate VS rail. All grounds are common. The multiplexer regenerates output logic at approximately 5 V when VM is above 5 V; **do not wire these outputs back to Teensy inputs without voltage conversion**. Confirm reliable 3.3 V input operation with the exact installed hardware during bench testing.

## Power

Set the ESC BEC to **6.0 V only after verifying every attached receiver and servo supports it**. The ESC red throttle wire at OUT1 powers VM, the receiver and the steering servo. Do not add a competing supply to this rail. If using an external servo BEC later, disconnect and insulate the ESC red wire and redesign power distribution for the measured servo current.

Power Teensy through Jetson USB for the initial test. Connect Teensy GND to multiplexer GND. Never connect VM/BEC 6 V or 7.4 V to Teensy GPIO or VIN. Teensy GPIO is 3.3 V only. If later using external regulated 5 V at VIN together with USB, separate VIN from VUSB as specified by PJRC to prevent backfeeding. Do not carry servo current through Teensy, breadboards or thin jumper leads.

## Selection and faults

With default settings, a mode pulse near 1000 microseconds selects M1/M2 (manual); near 2000 selects S1/S2 (autonomous). SEL comes from the receiver, not Teensy. Manual takeover is by the assigned transmitter switch; steering the transmitter alone does not automatically change modes.

Leave LEARN open in normal operation. With FAILMODE open, missing/invalid SEL selects master inputs. Receiver failsafe must provide neutral throttle and manual selection on radio loss. A receiver that holds its last auto-selection pulse will not trigger SEL-loss detection. Test the actual receiver behavior. FAILMODE closed instead suppresses output pulses on invalid SEL; verify the ESC response before choosing this alternative.

Add a Teensy command timeout, MCU watchdog and an autonomous arming sequence. A mux alone cannot detect frozen Teensy pulses or stale Jetson commands.

## Command pulses

Use Servo or PWMServo with `writeMicroseconds()`, initially at 50 Hz. Approximately 1500 microseconds is neutral/centre; actual values and endpoints must be calibrated. Avoid ordinary analogWrite duty-cycle control. Match autonomous endpoints to the calibrated RC endpoints. Steering endpoints must stop before mechanical binding. Pulse width is not a measured road-wheel angle.

## Motor wiring for Justock bench test

- Three short 12AWG flexible silicone copper leads, approximately 15–20 cm each as packaging allows.
- Solder motor ends to A/B/C tabs. Fit 4 mm male bullets at the ESC end to mate with its female outputs; insulate each connection.
- Match ESC A to motor A, B to B, C to C in sensored mode. Correct rotation in ESC configuration.
- Connect the MAX10 sensor lead through HW30810004 to a standard six-pin motor harness such as HW30850102 (200 mm). Check package contents before ordering a duplicate harness.
- Adapter operation does not provide motor thermal protection. This harness is not a Jetson telemetry connection.

The Justock motor is not approved for the final loaded vehicle; see [compatibility](compatibility.md).
