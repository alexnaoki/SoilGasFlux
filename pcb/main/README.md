# Main board: wiring and use in the field

The main board runs one automatic soil CO₂ flux chamber. It moves the chamber with a linear actuator, reads the sensors and saves the data to an SD card.

This page combines three sources, as of 2026-12-23:

- **Design:** `main.kicad_pcb` and `main.kicad_sch` in this folder
- **Code:** [SoilGasFlux-RaspberryPi, branch `v2`](https://github.com/alexnaoki/SoilGasFlux-RaspberryPi/tree/v2), commit `92abafa`
- **Photo:** the field box with units 1.1, 1.2, 2.1 and 2.2

Anything that is not certain is marked **(check)**.

![Field box with four units](images/field_box.jpg)

## Overview

One box holds four identical units. Each unit has its own switch, step-down converter, main board, relay board and display.

```text
12 V battery (other box)
  └─ screw terminal strips
       └─ toggle switch ─ step-down converter (5 V)
            ├─ J2 ............ Pico, clock, SD card
            └─ Motor_Input1 .. motor driver, and the relay contacts (check)

Main board
  ├─ P1 + P2 ........ sensor cable, 6 wires
  ├─ J6 ............. relay board ─ sensor cable, 2 wires (K30 and fan power)
  ├─ Motor_1 ........ linear actuator
  └─ RelayInput1 .... display
```

## Connectors on the main board

![Connector side with pin names](images/main_connectors.png)

- The line colours show the signal. They are the real wire colours only on `P1` and on `P2` pin 1. For the other cables, see [Cables](#cables).
- **`J2` and `Motor_Input1` are mirrored:** seen as in the picture, GND is on the right of `J2` but on the left of `Motor_Input1`. Check + and − before connecting.
- The unused connectors and buttons are left out, so only their empty holes show.

| Connector | Used for | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
|---|---|---|---|---|---|
| `J2` | 5 V for the electronics | GND | +5 V | | |
| `Motor_Input1` | 5 V for the motor driver | GND | +5 V | | |
| `J1` | Wire jumper, **must be fitted in the field** | VBUS | +5 V | | |
| `P1` | Sensor cable | VBUS (5 V) | Limit switch | SDA | SCL |
| `P2` | Sensor cable | 3.3 V | not used | not used | GND |
| `J6` | **Relay board** | VBUS (5 V) | GND | GPIO 2 | GPIO 3 |
| `RelayInput1` | **Display** (despite its name) | VBUS (5 V) | GND | GPIO 4 (SDA) | GPIO 5 (SCL) |
| `Motor_1` | Linear actuator | Motor A+ | Motor A− | | |
| `Motor_2` | Not used | Motor B+ | Motor B− | | |
| `J5` | Not used | +5 V | K30 power | | |

## Cables

### Sensor cable (8 wires)

Thin wires in a black braided sleeve, going to a round metal connector in the box wall.

| Wire | From | Signal |
|---|---|---|
| Red | `P1` pin 1 | 5 V |
| Brown | `P1` pin 2 | Limit switch (not read by the v2 code) |
| Green | `P1` pin 3 | SDA |
| Yellow | `P1` pin 4 | SCL |
| Grey | `P2` pin 1 | 3.3 V |
| White | `P2` pin 4 | GND |
| Blue | Relay 1 | K30 power |
| Pink | Relay 2 | Fan power |

Brown and green could only be read on unit 2.1 **(check)**.

### Relay board

| | K30 | Fan |
|---|---|---|
| Name in the code | `relay01` | `relay02` |
| Pico pin | GPIO 2 | GPIO 3 |
| Main board | `J6` pin 3 | `J6` pin 4 |
| Relay | 1 (next to the Power light) | 2 |
| Wire to the sensor | Blue | Pink |

- Relays 3 and 4 are not used.
- On each relay used, 5 V (red) enters the left terminal and the sensor wire leaves from the middle one, seen with the terminals towards you.
- The red wire appears to come from the + side of `Motor_Input1` **(check)**.

The cable colours are not the same on every unit, so **go by pin position, not colour**:

| Unit | `J6` pin 1 (5 V) | Pin 2 (GND) | Pin 3 (K30) | Pin 4 (fan) |
|---|---|---|---|---|
| 1.2 and 2.2 | Orange | Yellow | Purple | Green |
| 2.1 | Orange | Green | Yellow | Purple |
| 1.1 | Green | Orange | Dark brown or black **(check)** | Blue |

### Actuator

- A black 3-core cable enters through a grey cable gland. Brown and blue are used; green/yellow is cut off.
- It joins a red/white twisted pair that goes to `Motor_1`.
- The joint uses clear lever connectors (WAGO 221 type) on 1.1 and 2.1, and black screw blocks on 1.2 and 2.2.
- On 1.1 and 1.2, red joins blue and white joins brown. On 2.1 and 2.2 this is not visible **(check)**.
- Swapping the two wires reverses the movement.

### Display

A 4-wire cable to `RelayInput1`: red = pin 1, black = pin 2, white = pin 3 (SDA), yellow = pin 4 (SCL).

### Power

- **12 V input:** orange 3-core cable. Brown is +, blue is −, green/yellow is not connected.
- **To each unit:** from the terminal strips, through the toggle switch, to the converter.
- **Converter to main board:** two red/black pairs, one to `J2` and one to `Motor_Input1`.

## Power sections on the board

| Section | Fed by | Powers |
|---|---|---|
| +5 V, electronics | `J2` | Pico (VSYS), clock, SD card regulator |
| +5 V, motor | `Motor_Input1` | Motor driver output |
| VBUS | `J1` jumper, or USB | Sensor, display, relay board, motor driver logic |
| 3.3 V, Pico | Pico | Buttons, `P2` pin 1 (grey wire) |
| 3.3 V, SD card | Regulator `U5` | SD card and its level shifter |

- KiCad reports two unrouted connections, +5 V and +3.3 V. These are the separate sections above, so this is **normal**. Do not join the two 3.3 V sections: they come from different regulators.
- Without the `J1` jumper, and with no USB connected, the sensor, display, relays and actuator have no power.

> **Before connecting USB, remove the `J1` jumper.** Otherwise the computer's 5 V is tied directly to the converter's output. Put it back before leaving the unit in the field.

## Pico pins

| GPIO | Used for | Goes to | Name in the code |
|---|---|---|---|
| 0 | Sensor SDA | `P1` pin 3 | `i2c_sensor.sda` |
| 1 | Sensor SCL | `P1` pin 4 | `i2c_sensor.scl` |
| 2 | K30 power | `J6` pin 3 | `relays.relay01` |
| 3 | Fan power | `J6` pin 4 | `relays.relay02` |
| 4 | Display SDA | `RelayInput1` pin 3 | fixed in `main.py` |
| 5 | Display SCL | `RelayInput1` pin 4 | fixed in `main.py` |
| 6, 7, 8 | Buttons `B1`, `B2`, `B3` | not fitted | `buttons.button01` to `button03` |
| 9 | Bottom limit switch | no connector on this board | `limit_swiches.bottom` |
| 10 | Top limit switch | `P1` pin 2 | `limit_swiches.top` |
| 11 | Spare relay signal | RJ45 only, not fitted | not used |
| 12, 28 | Free | no connector | not used |
| 13 | Actuator direction 1 | Motor driver AI1 | `motor.ai01` |
| 14 | Actuator direction 2 | Motor driver AI2 | `motor.ai02` |
| 15 | Actuator speed | Motor driver PWMA | `motor.pwma` |
| 16 | SD card data out | SD card | `sd_card.rx` |
| 17 | SD card select | SD card | `sd_card.cs` |
| 18 | SD card clock | SD card | `sd_card.sck` |
| 19 | SD card data in | SD card | `sd_card.tx` |
| 20, 21, 22 | Second motor | `Motor_2`, not used | `motor.pwmb`, `bi02`, `bi01` |
| 26 | Clock SDA | DS1307 | `rtc.sda` |
| 27 | Clock SCL | DS1307 | `rtc.scl` |

The pins are set in `aux/create_config.py`, except for the display.

I²C addresses: BMP280 `0x76`, Si7021 `0x40`, K30 `0x68`, clock `0x68`, display `0x3C`. The K30 and the clock share an address, so they must stay on separate pins.

## What one cycle does

At power-up, the unit checks its parts, turns the K30 on and opens the chamber for 21 s. Then it repeats:

| Step | Duration | K30 | Fan |
|---|---|---|---|
| Close the chamber | 20 s | on | on |
| Take 120 samples | a little over 2 min | on | on |
| Save to the SD card | short | on | on |
| Open the chamber | 20 s | on | on |
| Wait | 2 min | on | off |
| Long wait, chamber open | 20 min by day, 60 min by night | off | off |

- Day is 06:00 to 18:00. The clock runs in UTC, so set `utc_offset_hours` for local time.
- The actuator runs for a fixed time. **The code does not read the limit switch**, so it cannot tell if the chamber did not fully open or close.
- Data: `/sd/data/YYYY-MM-DD/YYYY-MM-DD_HH-MM-SS.json`
- Logs: `/sd/heartbeat.log` and `/sd/error.log`
- If its Wi-Fi network is in range, the unit also sends a short message at start-up and after each measurement.

These times are the defaults in the code. Each unit uses the values in its own `config.json`.

## Parts

Board: 90 × 60 mm, 2 layers, 1.6 mm thick. The four mounting holes (M3) are 84 × 54 mm apart, centre to centre.

| Ref | Part | Job |
|---|---|---|
| `A1` | Raspberry Pi Pico W | Controller |
| `U1` | TB6612FNG | Motor driver |
| `U2` | CD74HC4050M96 | Level shifter for the SD card |
| `U3` | TF-001B | microSD slot |
| `U4` | DS1307 | Clock, with a CR1220 battery in `BT1` |
| `U5` | LP2985-3.3 | 3.3 V for the SD card |

**Different from the design on all four boards:**

- The RJ45 (`Chamber1`) and the buttons (`B1` to `B3`) are not fitted.
- `J1` is a 2-pin plug instead of bare pins.
- The wires enter both green terminals from the board edge. The 3D model shows `Motor_Input1` facing inwards.

## Known issues

| Issue | Where | Effect |
|---|---|---|
| Missing or damaged `config.json` | Code, `main.py` line 289 | The unit keeps restarting and measures nothing |
| Bad K30 reading after three failed checks | Code, `components/k30fr.py` line 30 | A wrong CO₂ value is saved as if it were real |
| Limit switch not read | Code | A stuck chamber is not noticed |
| No fuse visible in this box | Photo | Check that there is one close to the battery |
| Cut wire end near the relay screws on 1.2 | Photo | Insulate it |
| Loose green/yellow wire at the 12 V input | Photo | Insulate it |

## Still to confirm

- [ ] Wiring at the sensor end of the 8-wire cable
- [ ] Part number of the round 8-pin connector
- [ ] Actuator model and voltage
- [ ] Exact output voltage set on the converters (the board is labelled +5 V)
- [ ] Code version running on each unit
- [ ] Every item marked **(check)** above
