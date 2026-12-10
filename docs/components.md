# Components and purchase links

This list distinguishes the proposed architecture from validated purchases. Prices, stock and shipping are not guaranteed. A link is not proof of complete system compatibility. Read [open issues](compatibility.md) before ordering. Quantity is one unless stated otherwise.

## Chassis and drivetrain

| Component | Purpose and selection reason | Purchase / product link | Status |
|---|---|---|---|
| Traxxas TRX-6 Flatbed Hauler with winch 88086-84 | Six-wheel crawler platform with a deck for electronics | [Traxxas](https://traxxas.com/trx-6-flatbed-hauler-wwinch-88086-84) | Target vehicle; inspect included electronics before replacing parts |
| Hobbywing MAX10 G2 80A HW30102604 | Standard RC control and manufacturer-listed 30850503 compatibility | [Modellbau Bochum](https://www.modellbau-bochum.de/Hobbywing-HW30102604-Ezrun-MAX10-G2-Regler-80-Amp-2-3s-LiPo-BEC-5A) | Proposed ESC; 2–3S; final motor pairing pending |
| Justock G2.1 21.5T 2050KV HW30408012 | Conventional sensored motor considered for low-speed bench work | [Robitronic](https://shop.robitronic.com/en/hobbywing-xerun-justock-215-turn-hw30408012) | **Hold for final vehicle: heavy-load concern** |
| HW30810004 sensor converter | MAX-series sensor connection to conventional motor sensor interface | [Robitronic](https://shop.robitronic.com/en/hobbywing-sensor-convertor-cable-hw30810004) | Required for this proposed Justock/G2 sensor pairing |
| HW30850102 200 mm sensor harness | Six-pin motor sensor link | [Robitronic](https://shop.robitronic.com/en/hobbywing-sensor-harness-200mm-hw30850102) | Buy only if needed beyond package contents |
| 12AWG flexible copper silicone wire, 1 m total | Three short motor phase leads | [EuroRC / Team Corally C-50111](https://www.eurorc.com/product/27454/team-corally-ultra-v-silicone-wire-super-flexible-black-12awg-1731--005-strands-od-45mm-1m) | Label A/B/C; solder to motor tabs |
| HW86070010 4 mm bullet set, 3 pairs | Three male motor connectors mate with ESC female outputs | [RC Team](https://www.rcteam.com/en/products/hobbywing-o4mm-pk-connectors-with-sheaths-x3-pairs-hw86070010) | Includes insulating sleeves |
| Pinion and mounting hardware | Match shaft, gearing and TRX-6 transmission | No exact part selected | Hold until final motor and reduction selected |
| Steering servo | Existing steering actuator where suitable | Inspect stock vehicle first | Verify voltage, torque, stall current and travel |

## Control and RC takeover

| Component | Purpose and reason | Purchase / product link | Notes |
|---|---|---|---|
| Teensy 4.1 with headers | Real-time actuator and sensor controller | [Kiwi Electronics](https://www.kiwi-electronics.com/nl/teensy-4-1-met-gesoldeerde-headers-20861) | 3.3 V GPIO |
| Pololu 2806 assembled mux | Hardware transmitter-selected manual/auto control | [OpenCircuit](https://opencircuit.be/product/4-kanaals-rc-servo-multiplexer-assembled) | One handles throttle and steering; additional stock functions require planning |
| USB-A to Micro-B data cable | Jetson-to-Teensy serial and initial power | Choose a reputable data-capable cable | Match the Jetson USB port; secure against vibration |
| Female/female RC servo patch leads | Receiver to M1, M2 and SEL | [Pololu servo cables](https://www.pololu.com/category/113/servo-cables) | Quantity 3; verify length and connector fit |
| Signal wiring, headers, enclosure and strain relief | Secure Teensy and sensor connections | Choose to fit the installed layout | Avoid loose breadboard jumpers in the moving vehicle |
| RadioMaster MT12 ELRS, EU-LBT | Optional radio with spare channels for takeover/accessories | [DroneFPV](https://dronefpv.nl/products/oppervlakteradio-mt12-elrs-2-4g-radiomaster/) | Verify EU version and exact receiver bundle |
| RadioMaster ER8 ELRS receiver | Optional eight PWM outputs | [SpeedDrones](https://www.speeddrones.nl/er8-8-kanaals-receiver-24g-elrs.html) | Match ELRS region/version; not a FrSky S.Port receiver |

The stock radio may be retained if it provides an accessible spare mode channel while preserving needed factory functions. Do not purchase a replacement radio until that channel plan is settled.

## Telemetry and sensing

| Component | Purpose and reason | Purchase / product link | Status |
|---|---|---|---|
| Hobbywing 30850503 telemetry adapter | Manufacturer-supported MAX10 G2 telemetry bridge to supported RC protocols | [Wetronic](https://wetronic.nl/hobbywing-HW30850503-telemetrie-adapter_nl) | Experimental Teensy integration |
| Hobbywing LCD Program Box Pro HW30502002 | ESC/adapter setup where supported | [Robitronic](https://shop.robitronic.com/de/hobbywing-lcd-programmierbox-hw30502002) | Confirm exact model and firmware support before buying |
| Protected telemetry bus interface | Electrical conversion between adapter and Teensy | Not yet selected | Must be designed from measured/documented bus requirements |
| Adafruit INA260 #4226 | Computing battery voltage/current/power | [Adafruit](https://www.adafruit.com/product/4226) | One for computing branch; not traction |
| Pololu #5273 ACS72981 ±100 A, 3.3 V | Low-resistance traction current sensing | [TME](https://www.tme.eu/en/details/pololu-5273/other-sensors/pololu/5273/) | Requires engineered high-current wiring |
| Adafruit ADS1115 #1085 | External ADC for current output and voltage divider | [OpenCircuit](https://opencircuit.nl/product/ads1115-16-bits-adc-4-kanaals-programmeerbare) | Run at 3.3 V |
| 47 kΩ + 10 kΩ precision resistors | Proposed 3S voltage divider | Buy through a reputable electronics supplier | Add filtering/protection; final circuit pending |
| AS5600 breakout with suitable magnet | Actual steering linkage position | [OpenCircuit](https://opencircuit.shop/product/adafruit-as5600-magnetic-angle-sensor) | Mechanical mount and calibration pending |
| Wheel/drivetrain encoder | Independent speed measurement fallback | Not yet selected | Resolve mounting and direction requirements |

## Computing and power

| Component | Purpose and reason | Purchase / product link | Notes |
|---|---|---|---|
| NVIDIA Jetson Orin Nano Super developer kit | Main perception/planning computer | [Kiwi Electronics](https://www.kiwi-electronics.com/nl/single-board-computers-390/nvidia-jetson-orin-nano-super-developer-kit-11461) | Confirm exact carrier and power input |
| WD Blue SN580 1 TB NVMe | Logs, software and recordings | [OpenCircuit](https://opencircuit.shop/product/western-digital-blue-sn580-1tb-nvme-ssd-m.2) | Candidate; verify slot and mounting |
| Mean Well RSD-60G-12 | Proposed computing battery to regulated 12 V conversion | [TME](https://www.tme.eu/nl/details/rsd-60g-12/dc-dc-converters/mean-well/) | Size for full load, cooling and startup |
| Pololu D36V50F5 #4091 | Proposed supporting 5 V rail | [Pololu](https://www.pololu.com/product/4091) | Verify derating; prevent USB backfeed |
| Gens Ace 3S 5000 mAh XT60 short pack B-50C-5000-3S1P-XT60-S | Traction battery candidate | [MonsterHopups](https://www.monsterhopups.de/Gens-Ace-B-50C-5000-3S1P-XT60-S-5000mAh-111V-3S-50C-3S1P-Lipo-Battery-Short) | Verify tray dimensions and connector; computing pack separate |
| Computing battery | Separate power for Jetson/peripherals | Exact pack not selected | Choose after measured runtime and converter requirements |
| SkyRC S100neo charger | Balance-charging candidate | [TopRC](https://www.toprc.nl/skyrc-s100neo-lader.html) | Confirm charge leads, mains version and pack support |
| Fuses, holders, disconnects, connectors, wiring and mounting | Protected distribution | Exact items pending load/layout | Select against measured current and cable capacity |

## Lights and future perception

| Component | Purpose and reason | Purchase / product link | Status |
|---|---|---|---|
| Adafruit MOSFET driver #5648 | Switch independent new light groups from 3.3 V logic | [Adafruit](https://www.adafruit.com/product/5648) | Up to 4 groups initially; check each load |
| Pololu relay #2804 | Optional whole-module light power switching | [Pololu](https://www.pololu.com/product/2804) | Not a factory LED dimmer |
| Factory regulated lighting module | Preserve compatible Traxxas lamps | Inspect vehicle equipment / Traxxas documentation | Do not feed raw battery voltage to LEDs |
| RGB camera, outdoor depth camera, LiDAR | Perception | Exact models not selected | Check JetPack/ARM64 drivers, sunlight, range, bandwidth and power |
| Pan/tilt mount, servos and camera cable | Future movable RGB view | Exact models not selected | Payload and stall current require measurement |

## First purchase/test group

Prioritize control bench parts: Teensy, USB data cable, mux, three servo patch cables, a suitable RC system and test servo. Add ESC/motor only after deciding whether this is a bench experiment or the final vehicle drivetrain. Add telemetry adapter as an experiment, not as a guaranteed plug-and-play Jetson solution. Defer perception and pan/tilt purchases until the software and power compatibility checks are complete.
