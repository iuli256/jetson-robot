# Compatibility register and unresolved decisions

“Documented” means manufacturer information supports that narrow interface, not that the whole vehicle has been tested.

| Item | Status | Required next action |
|---|---|---|
| Teensy 4.1 RC pulse generation | Documented library support | Verify pulse widths and startup behavior on the bench |
| Pololu 2806 manual/autonomous selection | Documented purpose and pinout | Test 3.3 V inputs, mode selection and fault behavior |
| MAX10 G2 standard receiver control | Documented | Calibrate endpoints and verify running mode |
| MAX10 G2 BEC 6/7.4 V | Documented | Confirm all stock TRX-6 servo/receiver ratings and current draw |
| MAX10 G2 80A + 30850503 | Listed by Hobbywing | Validate fields and exact firmware |
| 30850503 to Teensy/Jetson | Experimental | Design protected bus interface and prove decoder |
| MAX10 G2S instead of G2 | Not approved for this telemetry design | Obtain explicit model/firmware telemetry confirmation |
| Justock 21.5T HW30408012 in loaded TRX-6 | **Not approved** | Reassess torque, thermal load, reduction, shaft and mounting |
| HW30810004 conventional motor sensor adapter | Documented adapter purpose | Confirm mating harness and installed reach; no motor thermal protection |
| Fusion Pro 30120402 external telemetry | Not established | Do not buy expecting a documented software telemetry port |
| AS5600 steering feedback | Proposed | Design mechanical coupling and calibrate actual wheel angles |
| INA260 computing branch | Plausible within limits | Verify peak current, connectors and thermal performance |
| ±100 A Hall sensor traction branch | Proposed | Engineer current path, protection, ADC and calibration |
| Jetson, cameras and LiDAR together | Unselected peripherals | Verify ARM64 drivers, JetPack, bandwidth, power and outdoor performance |
| Factory lights, winch, gearbox and differential locks | Integration pending | Inspect exact vehicle equipment and preserve manual functions |

## Correction to the motor recommendation

The Justock family manual identifies crawling as an application for the high-turn variants, but also warns that these relatively low-power motors are unsuitable for heavy trucks/monster trucks because overload can burn them out. Crawler wording on a listing therefore does not prove suitability for a loaded six-wheel hauler. Earlier suggestions of this motor as a settled final drivetrain were premature. It remains useful only as a candidate for controlled bench testing until the final motor is selected.

## G2 versus G2S

These are distinct product generations, not an interchangeable spelling. Published G2 specifications and the 30850503 compatibility list cannot be automatically transferred to G2S. Bluetooth setup or historical logging on an ESC also does not prove an accessible real-time Jetson telemetry interface.

## Procurement rule

Buy by exact part number. Motor mounting diameter/length alone is insufficient: check shaft diameter, pinion bore and pitch, shaft length, motor screws, torque, cooling, sealing and low-speed ESC behavior. Do not substitute an AXE/FOC sensor system into the conventional sensor adapter path without explicit manufacturer support.
