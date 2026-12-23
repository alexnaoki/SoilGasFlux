# Sensor board, relay board and cables

The sensor board sits at the chamber end of the 8-wire cable. It measures pressure, temperature and humidity, and connects the K30 CO₂ sensor and the fan. The relay board, inside the field box, switches the power of the K30 and the fan.

For the main board, the display, the actuator and the 12 V supply, see the [main board README](../main/README.md).

This page combines, as of 2026-12-23:

- **Design:** `sensor.kicad_pcb` and `sensor.kicad_sch` in this folder, the main board, and the [relay board rebuilt in KiCad](../relay/relay_4ch_schematic.pdf)
- **Code:** [SoilGasFlux-RaspberryPi, branch `v2`](https://github.com/alexnaoki/SoilGasFlux-RaspberryPi/tree/v2), commit `92abafa`
- **Photo:** [the field box](../main/images/field_box.jpg) with units 1.1, 1.2, 2.1 and 2.2
- **Datasheets:** listed at the end

Anything that is not certain is marked **(check)**. The photo shows only the box, so **nothing at the sensor end has been seen yet**.

## Overview

```text
FIELD BOX                                          CHAMBER

Main board                                         Sensor board
  P1 ── 5 V, LS, SDA, SCL ───────────────────────── J4
  P2 ── 3.3 V, GND ──────────────────────────────── J6 pins 1 and 4
  J6 ── 5 V, GND, IN1, IN2 ──┐
                             │
Relay board  ◄───────────────┘
  Relay 1 ── K30 power (blue) ───────────────────── J6 pin 3 ── J5 ── K30
  Relay 2 ── fan power (pink) ───────────────────── J6 pin 2 ── J1 ── fan

               8 wires, one black braided sleeve
```

## Sensor board

### Connectors

All connectors are on the back. `J4` and `J6` have no signal names on the board, so use this picture.

![Connector side with pin names](images/sensor_connectors.png)

The line colours are the wire colours at the main board end. GND is drawn dark, but its wire is white. The unused connectors `J2` (RJ45) and `J3` ("LS") are left out, so only their empty holes show.

> **Do not swap the plugs of `J4` and `J6`.** They are identical 4-pin plugs. Swapped, 5 V goes to the 3.3 V parts and can destroy the BMP280 and the Si7021. Mark both plugs.

| Connector | Used for | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 |
|---|---|---|---|---|---|---|
| `J4` | Cable, from main `P1` | VBUS (5 V) | Limit switch | SDA | SCL | |
| `J6` | Cable, from main `P2` and the relays | 3.3 V | Fan power | K30 power | GND | |
| `J5` | K30 | SDA | SCL | K30 power | GND | 3.3 V |
| `J1` | Fan | Fan power | GND | | | |
| `J3` ("LS") | **Not used** (limit switch) | Limit switch | GND | | | |
| `J2` (RJ45) | **Not used** | | | | | |

The plugs are JST EH, 2.5 mm pitch.

### Sensors

![Sensor side](images/sensor_front.png)

| Sensor | Measures | I²C address | Supply |
|---|---|---|---|
| BMP280 | Pressure | `0x76` | 3.3 V |
| Si7021 | Temperature, humidity | `0x40` | 3.3 V |
| K30 (on `J5`) | CO₂ | `0x68` | 5 V, through relay 1 |

All three share SDA and SCL. The code runs this bus at 50 kHz.

### Power

| Section | Comes from | Powers |
|---|---|---|
| VBUS (5 V) | Red wire | Regulator `U2`, pull-ups `R3` and `R5` |
| 3.3 V | `U2`, joined to the Pico's 3.3 V (grey wire) and to the K30's own 3.3 V (`J5` pin 5) | BMP280, Si7021 |
| K30 power (5 V) | Relay 1, blue wire | K30 |
| Fan power (5 V) | Relay 2, pink wire | Fan |

### Parts

Board: 60 × 30 mm, 2 layers, 1.6 mm thick. The four mounting holes (M3) are 54 × 24 mm apart, centre to centre.

| Ref | Part | Job |
|---|---|---|
| `BMP280` | BMP280 | Pressure sensor |
| `Si7021` | Si7021-A20 | Temperature and humidity sensor |
| `U2` | AP2112K-3.3 | 3.3 V regulator |
| `Q1`, `Q2` | BSS138 | Level shifters for SCL and SDA |
| `R2`, `R4` | 10 kΩ | Pull-ups to 3.3 V, sensor side |
| `R3`, `R5` | 10 kΩ | Pull-ups to **5 V**, cable side (see known issues) |
| `C1`, `C2` | 10 µF | Regulator input and output |
| `C3`, `C4` | 0.1 µF | Supply filter for BMP280 and Si7021 |
| `R6`, `R7`, `D2` | 10 kΩ, 10 kΩ, 1N4148 | Not needed |

## Relay board

Whadda WPM400: four 5 V relays (SRD-05VDC-SL-C). Only relays 1 and 2 are used.

![Relay board with pin names](../relay/images/relay_connectors.png)

- Drawn from the KiCad version of the board, so the look and exact positions differ a little from the real one. The order of the pins and terminals is the same.
- The terminals of relays 3 and 4 are left out because they are not used. The real board has them, with nothing connected.
- At the screw terminals, the line colours are the real wire colours. At the control pins they show the signal, because the [relay cable colours](#relay-cable-4-wires) differ between units.

The real board, on unit 2.1:

![Relay board of unit 2.1](../relay/images/relay_unit_2.1.jpg)

### Control side

| Relay board pin | Main board `J6` | Signal |
|---|---|---|
| VCC | Pin 1 | VBUS (5 V) |
| GND | Pin 2 | GND |
| IN1 | Pin 3 | GPIO 2, K30 |
| IN2 | Pin 4 | GPIO 3, fan |
| IN3, IN4 | | Not used |
| COM and GND | | Joined by the green jumper, **must be fitted** |

A high signal switches the relay on, and its red light comes on.

### Contact side

Seen with the screw terminals towards you, the relays read 4, 3, 2, 1 from left to right. Each one has three terminals:

| Terminal | Name | Relay 1 (K30) | Relay 2 (fan) |
|---|---|---|---|
| Left | NO | 5 V in, red | 5 V in, red |
| Middle | COM | **Blue**, to the sensor board | **Pink**, to the sensor board |
| Right | NC | Empty | Empty |

- With the relay off, the K30 or the fan gets no power from this wire.
- The red wires appear to come from the + side of `Motor_Input1` on the main board **(check)**.

### When each relay is on

| | Relay 1, K30 | Relay 2, fan |
|---|---|---|
| Name in the code | `relay01` | `relay02` |
| Start-up | on | off |
| Chamber closing, 120 samples, chamber opening | on | on |
| Wait after opening, 2 min | on | off |
| Long wait, 20 min by day or 60 min by night | off | off |

These times are the defaults in the code. Each unit uses its own `config.json`.

## Cables

### Sensor cable (8 wires)

Thin wires in a black braided sleeve, through a round metal connector in the box wall. Colours were read at the box end.

| Wire | From, in the box | To, on the sensor board | Signal |
|---|---|---|---|
| Red | Main `P1` pin 1 | `J4` pin 1 | VBUS (5 V) |
| Brown | Main `P1` pin 2 | `J4` pin 2 | Limit switch, **not used** |
| Green | Main `P1` pin 3 | `J4` pin 3 | SDA |
| Yellow | Main `P1` pin 4 | `J4` pin 4 | SCL |
| Grey | Main `P2` pin 1 | `J6` pin 1 | 3.3 V |
| Pink | Relay 2, middle terminal | `J6` pin 2 | Fan power |
| Blue | Relay 1, middle terminal | `J6` pin 3 | K30 power |
| White | Main `P2` pin 4 | `J6` pin 4 | GND |

- The "To" column comes from the design **(check on a real unit)**.
- Brown and green could only be read on unit 2.1 **(check)**.
- Main `P2` pins 2 and 3 stay empty. They have the fan and K30 names, but the power comes from the relays.
- White is the only ground wire. It carries the return current of the K30, the fan and the sensors.

### Relay cable (4 wires)

Main `J6` to the relay board. The colours differ between units, so **go by pin position**.

| Unit | `J6` pin 1 (VCC) | Pin 2 (GND) | Pin 3 (IN1, K30) | Pin 4 (IN2, fan) |
|---|---|---|---|---|
| 1.2 and 2.2 | Orange | Yellow | Purple | Green |
| 2.1 | Orange | Green | Yellow | Purple |
| 1.1 | Green | Orange | Dark brown or black **(check)** | Blue |

### K30 cable (5 wires)

The order is the same at both ends. Colours are not known **(check)**.

| `J5` | K30, I²C terminal | Signal |
|---|---|---|
| Pin 1 | I2C_SDA | SDA |
| Pin 2 | I2C_SCL | SCL |
| Pin 3 | G+ | K30 power (5 V) |
| Pin 4 | G0 | GND |
| Pin 5 | DVCC | 3.3 V |

- The K30 has no protection against reversed power. Check pins 3 and 4 before switching on.
- DVCC is an **output** of the K30, not an input.
- **Do not simply cut the pin 5 wire.** Without it, a switched-off K30 could block SDA and SCL for the other two sensors. The code starts those two before it switches the K30 on.

### Fan cable (2 wires)

| `J1` | Fan |
|---|---|
| Pin 1 | + (fan power, 5 V) |
| Pin 2 | − (GND) |

### Other cables

The actuator, display, converter and 12 V cables do not go to the sensor board. They are in the [main board README](../main/README.md#cables).

## Known issues

These come from the design and the datasheets. **None has been measured on a real board yet.** The units do work in the field.

| # | Issue | Effect | Fix |
|---|---|---|---|
| 1 | `R3` and `R5` pull SDA and SCL up to 5 V | About 4.6 to 5 V when idle (calculated). The Pico allows 3.8 V at most, and the K30's processor does not tolerate 5 V signals | Pull up to 3.3 V instead |
| 2 | `J4` and `J6` are identical | Swapping them puts 5 V on the 3.3 V parts (limit about 4.2 V) | Mark the plugs now, use one keyed connector later |
| 3 | No large capacitor for the K30, and one thin ground wire | The K30 voltage drops during its lamp pulses | Add about 100 µF next to `J5`, and more ground wires |
| 4 | Three 3.3 V supplies are joined | They work against each other. The K30's processor probably stays on when relay 1 is off | Separate them, together with issue 1 |
| 5 | `C3` and `C4` are about 12.5 mm from their sensors | Weaker noise filtering | Place them right beside the sensors |
| 6 | The relay inputs are specified for 5 to 12 V, but the Pico gives 3.3 V | Works in the field, with less margin | Lower the input resistors if the board is remade |

The K30 needs 4.5 V at least, and 5 to 9 V is preferred. It draws 40 mA on average and up to 300 mA for 50 ms. Estimated K30 voltage during that pulse, with 0.14 mm² wire and a 100 mA fan (both assumed):

| Cable length | K30 voltage |
|---|---|
| 2 m | 4.8 V |
| 5 m | 4.6 V |
| 10 m | 4.1 V, too low |

**Design rule errors in KiCad:** there are 5. Four come from the unused RJ45 (`J2`), including a short between `Relay_01` and the fan power. It does no harm while the RJ45 is not used on the main board. The fifth is negligible (0.199 mm instead of 0.2 mm).

## Ideas for a new version

Not started.

- [ ] Run SDA and SCL at 3.3 V, and use `Q1` and `Q2` to disconnect the K30 when it is off
- [ ] Replace `J4` and `J6` with one keyed connector, with pin names on the board
- [ ] Add about 100 µF next to the K30 connector
- [ ] Use the brown and grey wires as extra grounds (also needs a change at the main board end)
- [ ] Move `C3` and `C4` next to their sensors, and remove `R6`, `R7` and `D2`
- [ ] Remove `J2` and `J3`. The 5 V track passes through a pin of `J2`, so it needs a via there

## Still to confirm

- [ ] Idle voltage from main `P1` pin 3 (SDA) to `P2` pin 4 (GND). More than 3.8 V confirms issue 1
- [ ] Wires really connected at `J4`, `J5` and `J6`, including `J5` pin 5
- [ ] Wire colours at the sensor end, and of the K30 and fan cables
- [ ] Length and wire size of the sensor cable
- [ ] Fan model and current
- [ ] Part number of the round 8-pin connector
- [ ] Every item marked **(check)** above

## Datasheets

- [Senseair K30 specification](https://mouser.com/datasheet/2/1623/PSP110-3478207.pdf) and [I²C guide](https://rmtplusstoragesenseair.blob.core.windows.net/docs/Dev/publicerat/TDE4700.pdf)
- [Si7021](https://cdn.sparkfun.com/assets/b/1/b/8/5/Si7021-A20.pdf), [BMP280](https://cdn-shop.adafruit.com/datasheets/BST-BMP280-DS001-11.pdf), [AP2112](https://cdn.sparkfun.com/assets/2/e/d/f/2/AP2112_datasheet.pdf)
- [RP2040](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf), the chip on the Pico W
- [WPM400 relay board manual](https://cdn.velleman.eu/downloads/25/wpm400a4v01.pdf) and [schematic](https://cdn.velleman.eu/downloads/29/infosheets/vma400_scheme.pdf)
