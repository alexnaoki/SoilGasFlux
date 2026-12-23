# Main PCB box with an external 12 V supply

**Sheets M and M2 · Four-node option**  
[Printable sheets](output/pdf/main-pcb-box.pdf) · [FreeCAD model](cad/Main%20PCB%20box%20-%20Assembly%203.FCStd) · [Onshape Assembly 3](https://cad.onshape.com/documents/e059a991f8eaee8aac09f415/w/9da459827afc72feef6a8ff5/e/360082e184690af02e2195e7?renderMode=0&uiState=6b26f275ff99275b1f304584) · [Parts](PARTS.md#four-node-main-pcb-box) · [PCB files and wiring](pcb/README.md) · [Chamber assembly](ASSEMBLY.md#6-connect-the-main-pcb-box)

This enclosure holds about **four nodes**. Each node controls one chamber and has its own main PCB, relay module, OLED display, step-down converter and switch. Each chamber has two connections at the wall of the box. The sensor cable plugs into a **female 8-pin M12 receptacle**. The actuator cable passes through a **cable gland**. A separate opening takes the **12 V DC feed from another box**.

| Field installation | FreeCAD layout |
| :---: | :---: |
| [![Open box with four labelled nodes, four switches and two pairs of converters](media/main-box-photo.jpg)](media/main-box-photo.jpg) | [![Reconstructed four-node installation with the 12 V feed at left and two pairs of entries on each end wall](media/main-box.png)](cad/Main%20PCB%20box%20-%20Assembly%203.FCStd) |

Orient the open box with the supply terminals on the left, as in the photo. The labels identify the chambers in this installation. Use the same ID on a node, its switch and converter, both wall entries and both ends of each cable.

| Position | Left | Right |
| --- | :---: | :---: |
| Upper end wall and carriers | **1.2** | **1.1** |
| Middle row | Two switches and two converters for the left column | Two switches and two converters for the right column |
| Lower end wall and carriers | **2.2** | **2.1** |

## 1. Lay out the enclosure

1. Disconnect the supply at the other box. Set all four switches to **OFF**. Remove the backplate if it is removable.
2. Dry-fit three rows of rails with the slots facing up. For each row, fit one rail from each side toward the center. Seat the blocks in the slotted edges of the backplate and bridge each block to its rail with a stepped end link. Leave the fixings loose.
3. Place two carriers on the upper row and two on the lower row. Turn the lower pair **180°** so all four relay modules face their nearest end wall. Reserve the middle row for the converters and switches.
4. Mark two pairs of entries on each end wall. Allow room outside to turn the M12 coupling nuts and gland caps. Inside, check locknut access, cable bends and clearance above the relay terminals. Choose a separate entry near the supply terminals for the incoming 12 V cable.

**Before drilling**, check the actual wall thickness and each fitting's panel drawing. The FreeCAD walls and openings show the arrangement only. Remove the electronics before machining, deburr the openings and clear all chips.

## 2. Fit the wall entries

| One chamber connection, viewed from outside | Fitting sequence |
| :---: | --- |
| ![Upper female M12 socket and lower gland with the actuator cable through it](media/main-box-entries.png) | Fit the M12 receptacle with its sockets facing out. Seat its gasket against the outside wall and secure the retaining nut inside. Fit the actuator gland below it with the compression cap outside. Leave the cap loose for the cable. |

Repeat for each chamber. Four nodes use **four receptacles and four actuator glands**. Fit the separate 12 V entry with strain relief matched to the supply cable. Seal any unused openings.

## 3. Mount the boards and power controls

| Carrier and rail | Populated carrier | Center row, one column |
| :---: | :---: | :---: |
| ![Slotted carrier on two rail tabs and two outer supports](media/main-box-carrier.png) | ![Green main PCB toward the center, relay board and OLED toward the end wall](media/main-box-node.png) | ![Two converters on a common tray with a two-switch bracket at left](media/main-box-power.png) |

1. Fit two tabs to the rail at the inner edge of each carrier. Support the two outer corners from the backplate. Align all four fixing holes and check that the carrier sits flat before tightening.
2. Mount the main PCB on spacers toward the center of the box, with its two green power terminals facing the converters. Keep the soldered leads clear of the carrier. Mount the relay board at the outer edge with its screw terminals facing the end wall. Fit the OLED beside it, facing up. Check access to the display, headers and screw terminals.
3. Fit one twin converter tray and one two-switch bracket to each half of the middle row. Align the four holes in each converter with its locating posts. Check that each display and adjuster remains accessible. Label the switches **ON** and **OFF**. Tighten the rail fixings.

| Board | Size | Mounting holes, center to center |
| --- | --- | --- |
| [Main PCB](pcb/main/README.md#parts) | 90 × 60 mm | 84 × 54 mm, M3 |
| [Whadda WPM400 relay board](pcb/relay/README.md) | 75 × 55 mm, 19 mm tall | 68.4 × 40 mm, measured from a photo |

**Check the relay holes before tightening.** The carrier in the CAD has its relay holes 70 mm apart, about 0.8 mm wider at each side than the relay board drawing. Offer up the actual module first.

## 4. Route one chamber at a time

1. **Sensor.** Test the male-to-male cable on [sheets K and K2](output/pdf/m12-cable-preparation.pdf). Match the keys and connect one plug to [socket 006G on the chamber lid](SENSOR_BOX.md) and the other to the same node's panel socket. Route its internal leads to `P1`, `P2` and the relay board, as listed under [Board connections](#board-connections). Identify each lead by continuity, not by color.
2. **Actuator.** Feed the three-wire cable from housing **032** through the matching gland before fitting ferrules. Clamp the intact jacket. Follow [sheet L](output/pdf/actuator-cable-preparation.pdf) to mark and test **A** and **B** and insulate the spare at both ends. Join A and B to the pair that goes to `Motor_1` on that node's main PCB. Swapping A and B reverses the movement.
3. **Internal leads.** Connect the OLED harness to `RelayInput1` and the relay harness to `J6` on the same main PCB. The name `RelayInput1` is misleading: it is the display connector. Leave enough slack to unplug them without pulling on the headers. Secure the bundles clear of the switch levers, lid seal and mounting screws.
4. **Supply.** With the source still disconnected, bring the 12 V cable through its own entry to the distribution terminals. Trace each switched branch to its converter input. Run two pairs from each converter output, one for `J2` and one for `Motor_Input1`. Leave them disconnected from the boards for the voltage checks.

Sheets K and L call the far end the “PCB and battery box”. In this option both chamber cables terminate at the **main PCB box**. Only the supply cable runs to the separate power box.

### Board connections

![Main PCB seen from the connector side with every connector and pin labelled](pcb/main/images/main_connectors.png)

The diagram numbers the pins of each connector. Repeat these connections for every node.

| Main PCB | Connects to | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
| --- | --- | --- | --- | --- | --- |
| `J2` | Converter output, electronics | GND | +5 V | | |
| `Motor_Input1` | Converter output, motor driver | GND | +5 V | | |
| `J1` | Jumper | VBUS | +5 V | | |
| `P1` | Sensor socket | 5 V | Limit switch, not used | SDA | SCL |
| `P2` | Sensor socket | 3.3 V | Empty | Empty | GND |
| `J6` | Relay board | VCC | GND | IN1, K30 | IN2, fan |
| `RelayInput1` | OLED display | 5 V | GND | SDA | SCL |
| `Motor_1` | Actuator | Motor A+ | Motor A− | | |

- **Power terminals.** `J2` and `Motor_Input1` are mirrored. Seen as in the diagram, GND is on the right of `J2` and on the left of `Motor_Input1`. Check both before connecting.
- **Jumper `J1`.** Fit it for field use. Without it the sensors, display, relay board and actuator have no power. **Remove it before connecting USB**, then put it back.
- **Relay board.** Fit the jumper between COM and GND beside the control pins. Relay 1 switches the K30 and relay 2 switches the fan. On each, 5 V enters at **NO** and the lead to the sensor socket leaves from **COM**. **NC** stays empty.
- **Lead colors.** They differ between units. Go by pin position and check the [cable tables](pcb/main/README.md#cables) for the colors seen in the photographed box.

The [sensor and relay board guide](pcb/sensor/README.md#sensor-cable-8-wires) lists all eight sensor leads from end to end. The M12 pin number of each signal is not recorded there. Trace each lead from the sensor PCB to the box socket and write the pin numbers down before connecting power.

## 5. Check before closing

- [ ] With power disconnected, trace each pair of chamber cables and each switch to the matching node ID. Confirm the supply polarity and check for loose strands or exposed spare wires.
- [ ] Set each converter for the **+5 V** marked at `J2` and `Motor_Input1`. **12 V is the incoming supply** and must not reach either terminal. The exact setting used in the photographed box is unconfirmed.
- [ ] Check that the `J1` jumper and the COM–GND jumper on the relay board are fitted. Disconnect USB.
- [ ] With the boards still disconnected, power one branch at a time and measure voltage and polarity at the converter output. An [adjustable DFR0379](https://www.dfrobot.com/product-1552.html) can display either input or output. Verify the output at the ends of both pairs, before they reach `J2` and `Motor_Input1`.
- [ ] Disconnect the source again before connecting the verified outputs. Test one node at a time. Check the OLED, confirm that readings come from the labelled chamber and verify that only its actuator responds. Keep hands clear of the linkage.
- [ ] Switch off and disconnect the supply before dressing the cables. Check the gland seals, cable grip and lid clearance. Close the lid evenly without trapping wires.

## Inspect the FreeCAD model

**M · Four-node layout** opens in the assembled position. Select **Top** to compare it with the photo. Hide **04 · Cable paths** to see the boards. To inspect the source, hide **M**, show **R · Assembly 3** and fit the view. R retains all 19 original solids in their exported positions, including the loose washer.

Assembly 3 supplies two carriers, two converters and a partial set of supports. M repeats and repositions those parts using the photo. The main and relay boards are exported from the [KiCad projects](pcb/README.md), without the RJ45 socket and buttons that are left off the main PCB. The OLED comes from `OLEDDisplayPCB` in the same Onshape document. R keeps the earlier Onshape boards for reference. The panel sockets use the [006G and 006H](SENSOR_BOX.md) model as an example. Check the enclosure, entry locations, fasteners, spacer heights and cable routes on the actual build. Cables in the model end at the connectors listed under [Board connections](#board-connections), except the OLED and relay harnesses, which are not modeled. Their routes and colors are illustrative.
