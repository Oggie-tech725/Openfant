<h6>(This was written by Claude, so mistakes may be present)<h6/>

  # Digifant WBX Monitor

A passive, plug-in-between engine data logger for the **VW T3 2.1 L WBX (MV, 95 PS) with the early (~1986) Digifant ECU**. It taps the signals on the 25-pin ECU plug with high-impedance inputs, converts them to engineering values on an **Arduino Nano ESP32**, and streams them over **Bluetooth Low Energy (BLE)** to a Windows app, an Android app and a small TFT display.

> **Status: design / bench-testing phase.** The architecture, signal list and first tap circuits are planned and documented here. Nothing in this repository has been validated on a running vehicle yet. Anything marked **TBD** or **verify** must be measured on your own engine before you rely on it.

---

## Table of contents

1. [Why this project](#why-this-project)
2. [How it works](#how-it-works)
3. [What can (and cannot) be read](#what-can-and-cannot-be-read)
4. [Pin map (25-pin ECU plug)](#pin-map-25-pin-ecu-plug)
5. [Signal list](#signal-list)
6. [Hardware](#hardware)
7. [Tap circuits](#tap-circuits)
8. [Wiring the ADS1115 to the Nano ESP32](#wiring-the-ads1115-to-the-nano-esp32)
9. [BLE data protocol (proposed)](#ble-data-protocol-proposed)
10. [Clients](#clients)
11. [Firmware](#firmware)
12. [Calibration](#calibration)
13. [Safety](#safety)
14. [Roadmap](#roadmap)
15. [Credits and sources](#credits-and-sources)
16. [Disclaimer](#disclaimer)
17. [License](#license)

---

## Why this project

The early Digifant in the T3 has no diagnostic data stream, no fault memory you can read with a modern tool, and very few sensors. When something goes wrong (hard starting, stalling when hot, rich or lean running, poor idle) you are left with a multimeter and guesswork.

This project aims to make the ECU's inputs and outputs **visible while the engine runs**: coolant and intake temperature, airflow signal, lambda voltage, RPM, injection time, supply voltage and ground quality, on a phone, a laptop or a dash display.

It is inspired by the "Digifanator" shown on vwbusforum.ch (see [Credits](#credits-and-sources)), rebuilt as an open design around a socketed Nano ESP32 so it is easy to build, repair and extend.

## How it works

The unit sits **between the wiring harness and the ECU**. Every one of the 25 lines passes straight through on plain wire or copper. Only a few lines get a high-impedance **tap** that branches off to the measuring electronics. If the electronics fail or the Nano is unplugged, the engine keeps running exactly as before.

```
                    passive taps (high impedance, clamped, filtered)
                                  |
 Wiring harness ---[ 25-pin pass-through ]--- Digifant ECU
                                  |
                       input conditioning
        (dividers, RC filters, clamps, optocouplers for pulses)
                                  |
              +-------------------+-------------------+
              |                                       |
        ADS1115 (I2C)                       digital / pulse inputs
        analog channels                     (RPM, injector, switches)
              |                                       |
              +------------- Arduino Nano ESP32 ------+
                                  |
                           BLE notifications (~10 Hz)
              +-------------------+-------------------+
              |                   |                   |
        Windows web app     Android web app     Display unit
        (Web Bluetooth)     (Web Bluetooth)     (ESP32 + 1.54" TFT)
```

Key design decisions:

- **BLE only.** The ESP32-S3 on the Nano ESP32 has no Bluetooth Classic / SPP. Everything uses a BLE GATT service.
- **One web app for Windows and Android.** Web Bluetooth works in Chrome and Edge on both, so a single codebase covers two of the three clients. A native app can come later.
- **Separate display unit.** A 1.54" SPI TFT cannot speak Bluetooth by itself. It needs its own small ESP32 acting as a BLE client.
- **Nano on sockets.** The Nano plugs into female headers, so it can be swapped and flashed over USB-C without opening the enclosure.
- **External ADC.** The ESP32's internal ADC is noisy and nonlinear. Analog signals go through an ADS1115 (16 bit, I2C).

## What can (and cannot) be read

**There is no data bus on this ECU.** No CAN, no K-line telemetry. This project does not "ask" the ECU for data. It measures the **electrical signals on its pins** and your firmware calculates values from them. Values such as RPM, injection pulse width and lambda state are derived by the firmware.

Not available on this engine and ECU: knock sensor, MAP/boost sensor, vehicle speed input, per-cylinder injector data (all four injectors share one pin), and the idle controller's output (the idle controller J142 is a separate unit).

## Pin map (25-pin ECU plug)

Engine: WBX 2.1 L, MV, 95 PS, Digifant 1 (non-"D"-series ECU).

| Pin | Function |
|---|---|
| 1 | Terminal 50 (starter) |
| 2 | Lambda sensor G39 (signal) |
| 3 | Fuel pump relay J17 |
| 6 | Sensor ground (Hall G40, throttle switch, coolant G18, airflow meter) |
| 8 | Hall sender supply voltage |
| 9 | Airflow meter G19 pin 1, intake air temperature |
| 10 | Coolant temperature sensor G18 |
| 11 | Throttle switch F60/F81 (also to idle controller J142) |
| 12 | Injectors N30-N33, negative-switched (all four on one pin) |
| 13 | Ground (chassis, at the ECU) |
| 14 | Digifant relay J176 pin 87 (switched +12 V supply of the ECU) |
| 17 | Airflow meter G19 pin 3 (supply/reference) |
| 18 | Hall sender signal (and idle controller) |
| 19 | Engine block ground and lambda sensor shield |
| 20 | To T1c connector in the engine bay distributor box (function unknown) |
| 21 | Airflow meter G19 pin 2 (measurement signal) |
| 23 | Power relay J176 coil (terminal 86) |
| 25 | Ignition coil terminal 1 (ECU ignition output) |

Pins 4, 5, 7, 15, 16, 22 and 24 are **not listed** in the source used here. **Verify the full table against the t3-pedia page** ([Digifant WBX Pinbelegung](https://www.t3-pedia.de/index.php?title=Digifant_WBX_Pinbelegung)) and against your own car before connecting anything.

## Signal list

Priority: **P1** build first, **P2** nice to have, **P3** advanced / optional.
Capture: **ADC** = ADS1115, **PULSE** = timer/interrupt capture, **DIG** = digital input.

### Analog sensors

| ID | Pin | Signal | Capture | Prio | Notes |
|---|---|---|---|---|---|
| A1 | 10 | Coolant temperature (NTC) | ADC | P1 | Calibrate against a thermometer |
| A2 | 9 | Intake air temperature (NTC in airflow meter) | ADC | P1 | Same method as A1 |
| A3 | 21 | Airflow meter flap potentiometer | ADC | P1 | Ratiometric to pin 17 (see D3) |
| A4 | 2 | Lambda sensor (narrowband) | ADC | P1 | About 0-1 V (TBD), high source impedance, use a buffer |

### Pulse and timing signals

| ID | Pin | Signal | Capture | Prio | Notes |
|---|---|---|---|---|---|
| B1 | 18 | Hall sender (RPM / ignition reference) | PULSE | P1 | Level TBD; expected 2 pulses per crank revolution (verify) |
| B2 | 12 | Injector pulse (all four) | PULSE | P1 | Low-side switched, flyback spike on switch-off |
| B3 | 25 | Ignition coil terminal 1 | PULSE | P3 | **Several hundred volts on kickback.** Only with a high-voltage-rated front end |

### Switches and relay states

| ID | Pin | Signal | Capture | Prio | Notes |
|---|---|---|---|---|---|
| C1 | 11 | Throttle switch (idle / full load) | DIG/ADC | P1 | Signal format TBD |
| C2 | 1 | Terminal 50 (cranking) | DIG | P2 | 12 V while cranking, divider required |
| C3 | 3 | Fuel pump relay control | DIG | P2 | ECU switches the relay coil (assumed) |
| C4 | 23 | Main relay coil | DIG | P2 | ECU switches the relay coil (assumed) |
| C5 | 20 | Unknown (to T1c) | - | P3 | Do not tap until the function is known |

### Supplies and grounds (health monitoring)

| ID | Pin | Signal | Capture | Prio | Notes |
|---|---|---|---|---|---|
| D1 | 14 | ECU supply after relay (switched 12 V) | ADC | P1 | Divider; reads 0 V with ignition off |
| D2 | 8 | Hall supply voltage | ADC | P2 | |
| D3 | 17 | Airflow meter supply/reference | ADC | P1 | Needed for the A3 ratio |
| D4 | 6 vs 13 | Sensor ground offset | ADC (differential) | P1 | Bad grounds are a known WBX fault |
| D5 | 19 vs 13 | Engine block ground offset | ADC (differential) | P1 | Includes the lambda shield/ground path |

### Calculated values (firmware)

| Value | From | Note |
|---|---|---|
| Engine speed (rpm) | B1 | pulses per second x 30 (verify against the tachometer) |
| Injection pulse width (ms), duty cycle (%) | B2 | Low time of the injector pulse |
| Coolant / intake temperature (deg C) | A1 / A2 | NTC curve via lookup table |
| Airflow ratio | A3 / D3 | Measured voltage divided by supply voltage |
| Fuel flow estimate (l/h) | B1, B2 | Needs the flow rate of your injectors |
| Lambda state, closed-loop activity | A4 | Threshold around 0.45 V (TBD), crossing rate |
| Overrun / fuel cut | C1, B1, B2 | Idle switch + RPM high + pulse width near zero |
| Ground quality alarm | D4, D5 | Offset above a threshold in millivolts |
| Supply voltage | D1 | Through the divider factor |

The full list, including unknowns to verify, is in [`docs/Digifant_WBX_MV_Signal_List.txt`](docs/Digifant_WBX_MV_Signal_List.txt).

## Hardware

**Signal unit**

| Part | Purpose |
|---|---|
| Arduino Nano ESP32 | Microcontroller with BLE, on female headers |
| ADS1115 module (x1, a second one later for 8 channels) | 16-bit ADC. Four inputs per chip, addresses 0x48 / 0x49 |
| Spare Digifant plugs (harness side and ECU side) | Pass-through; use pigtails, never force pins into the ECU cavities |
| Resistors, capacitors, clamp diodes | Tap circuits (see below) |
| 12 V to 5 V automotive-grade buck converter, fuse, reverse-polarity protection | Power from switched 12 V |
| Breadboard and dupont wires | Prototype phase only. **Not for driving.** |
| Later: custom PCB | Pass-through plus taps, Nano on sockets |

**Display unit**

| Part | Purpose |
|---|---|
| ESP32 board (any ESP32-S3/C3 with BLE) | BLE client |
| 1.54" 240x240 TFT (ST7789, SPI) | Display |

## Tap circuits

Rules that apply to every tap:

- Inputs must be **high impedance (100 kOhm or more)** so the ECU does not notice them.
- ESP32 and ADS1115 inputs are **3.3 V maximum** and are not 5 V tolerant.
- Every analog tap gets a series resistor, a small RC filter and a clamp to 3.3 V and GND.
- The pass-through path contains **no active parts**.
- Common ground: Nano GND, ADS1115 GND and ECU pin 13.



### Why each part is there

| Part | Reason |
|---|---|
| Divider | Brings 5-16 V down to the 3.3 V range |
| Series resistor | Limits current if a spike gets through |
| Capacitor | Low-pass filter against ignition noise and alternator ripple |
| Clamp diodes | Last line of defence for the ADC and ESP32 inputs |
| Decoupling caps (100 nF per IC, 10 uF on the rail) | Stable 3.3 V during BLE bursts |
| Buck converter caps | Required by the converter for stability and ripple |

## Wiring the ADS1115 to the Nano ESP32

Power the ADS1115 from **3.3 V**, not 5 V, so the I2C lines never exceed the ESP32's limit.

| Nano ESP32 | ADS1115 | Note |
|---|---|---|
| 3V3 | VDD | |
| GND | GND | Also tied to ECU pin 13 |
| A4 (SDA) | SDA | |
| A5 (SCL) | SCL | |
| GND | ADDR | Address 0x48 (VDD gives 0x49 for a second chip) |

Channel plan for the first chip: AIN0 = D1, AIN1 = A1, AIN2 = A2, AIN3 = A3. Use the +-4.096 V range. Discard the first sample after switching channels and keep the 100 nF caps at the inputs. One chip is easily fast enough for 10 Hz updates.

## BLE data protocol (proposed)

One custom GATT service with one notify characteristic that carries a compact little-endian packet at about 10 Hz. Negotiate a larger MTU (up to 247 bytes). UUIDs below are placeholders; generate your own.

| Item | Value |
|---|---|
| Service UUID | `TBD` |
| Data characteristic (notify) | `TBD` |
| Update rate | about 10 Hz |
| Byte order | little-endian |

| Offset | Type | Field | Unit / scale |
|---|---|---|---|
| 0 | u8 | protocol version | |
| 1 | u8 | status bits | cranking, pump, main relay, idle switch, full load |
| 2 | u16 | rpm | 1 rpm |
| 4 | u16 | injection pulse width | 1 us |
| 6 | i16 | coolant temperature | 0.1 deg C |
| 8 | i16 | intake air temperature | 0.1 deg C |
| 10 | u16 | airflow signal | mV |
| 12 | u16 | airflow reference (pin 17) | mV |
| 14 | u16 | lambda | mV |
| 16 | u16 | ECU supply (pin 14) | mV |
| 18 | i16 | sensor ground offset | mV |
| 20 | i16 | block ground offset | mV |
| 22 | u32 | timestamp | ms since boot |

Fields are extended as signals are added. The version byte lets clients handle older firmware.

## Clients

### Web app (Windows and Android)

A single web app using the **Web Bluetooth API**. It works in Chrome and Edge on Windows and in Chrome on Android. It must be served over HTTPS (or from `localhost`). It does not work on iOS. Planned features: connect/disconnect, live values, status indicators, min/max, CSV export, and a configurable calibration table.

### Display unit

A second ESP32 with a 1.54" ST7789 TFT acting as a **BLE client**. It auto-connects to the signal unit and shows the main values (RPM, coolant temperature, supply voltage, lambda state, warnings). Libraries under consideration: LovyanGFX, TFT_eSPI or Adafruit ST7789.

## Firmware

Planned tooling: **PlatformIO** (or Arduino IDE) targeting the Arduino Nano ESP32.

Planned libraries:

- Adafruit ADS1X15 (ADS1115)
- NimBLE-Arduino (BLE)

Planned repository layout:

```
.
|-- README.md
|-- docs/
|   |-- Digifant_WBX_MV_Signal_List.txt
|   |-- schematics/
|   `-- measurements/          your own scope / multimeter results
|-- firmware/
|   |-- signal-unit/           Nano ESP32 firmware
|   `-- display-unit/          ESP32 + TFT firmware
|-- web-app/                   Web Bluetooth client
`-- hardware/
    `-- pcb/                   KiCad project (later)
```

Firmware principles:

- Sample analog channels round-robin, discard the first sample after a channel change.
- Capture pulse edges with hardware timers or interrupts, not polling.
- Keep calibration constants (divider factors, NTC tables) in one config file.
- A USB serial debug output prints every value for bench testing.

## Calibration

1. **Supply voltage (D1):** compare with a multimeter at the pin and store a correction factor.
2. **Temperatures (A1, A2):** log the voltage at several known temperatures (for example cold, 40, 60, 80 deg C) next to a reference thermometer and build a lookup table. The pull-up value inside the ECU is unknown, so a measured table is more reliable than a formula.
3. **RPM (B1):** compare with a reliable tachometer or a workshop RPM tool to confirm the pulses per revolution.
4. **Airflow (A3):** record the ratio at idle and at known throttle positions. The curve is nonlinear.
5. **Lambda (A4):** log with a warm engine and look at the switching behaviour before choosing thresholds.

## Safety

- **Never apply 12 V to an ECU pin "to see what happens".** Replacement ECUs are rare.
- **Do not push dupont pins into the ECU or harness plug cavities.** It damages the contacts. Use your spare plugs with crimped pigtails or tap the wire.
- **Pin 25 (ignition) can carry several hundred volts** on coil kickback. Do not tap it with ordinary dividers.
- **Pin 12 (injectors)** produces a flyback spike. Clamp it.
- ESP32 inputs are **3.3 V only**.
- Fuse every power and tap wire that connects to the vehicle.
- Do not power the unit from a signal pin. Use a fused, ignition-switched supply.
- Dupont wiring is for the bench and short stationary tests. It will vibrate loose while driving.
- Keep the unit away from the coil and high-tension leads, and out of high heat.

## Roadmap

- [ ] Verify pins 4, 5, 7, 15, 16, 22, 24 and the function of pin 20
- [ ] Measure and record signal levels on the real engine (engine off and running)
- [ ] Bench test: ADS1115 and D1 voltage tap
- [ ] Bench test: A1 coolant temperature tap and calibration table
- [ ] Phase 1 firmware: A1, A2, A3, D1, D3, D4, D5
- [ ] BLE service and web app v0.1 (connect, live values)
- [ ] Phase 2: RPM (B1), injection time (B2), lambda (A4), throttle switch (C1)
- [ ] Display unit firmware
- [ ] Phase 3: starter, relays, Hall supply, extra analog and digital inputs
- [ ] Custom PCB (pass-through plus taps, Nano on sockets)
- [ ] Optional: ignition tap (B3) with a high-voltage-rated front end
- [ ] Optional: GPS speed and trip, SD card logging

## Credits and sources

- **"Digifant digitalisieren"** by *laurin08* on [vwbusforum.ch](https://vwbusforum.ch/t/digifant-digitalisieren/58527): the "Digifanator" signal unit and display unit were the inspiration for this project. This repository is an independent design and does not reuse their schematics or code.
- **t3-pedia.de**, [Digifant WBX Pinbelegung](https://www.t3-pedia.de/index.php?title=Digifant_WBX_Pinbelegung) and [Fehlersuche WBX](https://t3-pedia.de/index.php?title=Fehlersuche_WBX): pin assignments and sensor information.
- **vwt3.at** forum: J169 pin table for the 2.1 WBX Digifant (MV / SS), used for cross-checking.

## Disclaimer

This is a hobby project provided **as is, without warranty**. It interfaces with an engine control unit of a vehicle. Incorrect wiring can damage the ECU, the sensors or the electronics, and may cause the engine to run badly or stall. You are responsible for verifying every pin, voltage and circuit on your own vehicle and for working safely. The author accepts no liability for damage or injury.

## License

To be decided. A permissive license such as MIT is suggested for the firmware and web app, and a hardware license such as CERN-OHL for the PCB design. Add a `LICENSE` file before publishing.
