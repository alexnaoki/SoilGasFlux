# Main PCB box with an external 12 V supply

**Sheets M and M2 · Four-node option**  
[Printable sheets](output/pdf/main-pcb-box.pdf) · [FreeCAD model](cad/Main%20PCB%20box%20-%20Assembly%203.FCStd) · [Onshape Assembly 3](https://cad.onshape.com/documents/e059a991f8eaee8aac09f415/w/9da459827afc72feef6a8ff5/e/360082e184690af02e2195e7?renderMode=0&uiState=6b26f275ff99275b1f304584) · [Parts](PARTS.md#four-node-main-pcb-box) · [Chamber assembly](ASSEMBLY.md#6-connect-the-main-pcb-box)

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
2. Mount the main PCB on spacers toward the center of the box. Keep the soldered leads clear of the carrier. Mount the relay board at the outer edge with the OLED beside it, facing up. Check access to the display, headers and screw terminals.
3. Fit one twin converter tray and one two-switch bracket to each half of the middle row. Align the four holes in each converter with its locating posts. Check that each display and adjuster remains accessible. Label the switches **ON** and **OFF**. Tighten the rail fixings.

## 4. Route one chamber at a time

1. **Sensor.** Test the male-to-male cable on [sheets K and K2](output/pdf/m12-cable-preparation.pdf). Match the keys and connect one plug to [socket 006G on the chamber lid](SENSOR_BOX.md) and the other to the same node's panel socket. Route its internal leads to that node's sensor connection. Use the connector markings and board wiring diagram to identify the leads.
2. **Actuator.** Feed the three-wire cable from housing **032** through the matching gland before fitting ferrules. Clamp the intact jacket. Follow [sheet L](output/pdf/actuator-cable-preparation.pdf) to mark and test **A** and **B** and insulate the spare at both ends. Land A and B on the assigned actuator terminals for that node.
3. **Internal leads.** Connect the OLED and relay harnesses to the same main PCB. Leave enough slack to unplug them without pulling on the headers. Secure the bundles clear of the switch levers, lid seal and mounting screws.
4. **Supply.** With the source still disconnected, bring the 12 V cable through its own entry to the distribution terminals. Trace each switched branch to its converter input. Leave the converter outputs disconnected from the boards for the voltage checks.

Sheets K and L call the far end the “PCB and battery box”. In this option both chamber cables terminate at the **main PCB box**. Only the supply cable runs to the separate power box.

## 5. Check before closing

- [ ] With power disconnected, trace each pair of chamber cables and each switch to the matching node ID. Confirm the supply polarity and check for loose strands or exposed spare wires.
- [ ] Confirm the required input voltage for the installed main PCB revision. **12 V is the incoming supply.** The converter output setting and PCB terminal assignments must come from the board documentation. Leave the boards disconnected if either is unknown.
- [ ] With the boards still disconnected, power one branch at a time and measure voltage and polarity at the converter output. An [adjustable DFR0379](https://www.dfrobot.com/product-1552.html) can display either input or output. Verify the output at the terminals.
- [ ] Disconnect the source again before connecting the verified outputs. Test one node at a time. Check the OLED, confirm that readings come from the labelled chamber and verify that only its actuator responds. Keep hands clear of the linkage.
- [ ] Switch off and disconnect the supply before dressing the cables. Check the gland seals, cable grip and lid clearance. Close the lid evenly without trapping wires.

## Inspect the FreeCAD model

**M · Four-node layout** opens in the assembled position. Select **Top** to compare it with the photo. Hide **04 · Cable paths** to see the boards. To inspect the source, hide **M**, show **R · Assembly 3** and fit the view. R retains all 19 original solids in their exported positions, including the loose washer.

Assembly 3 supplies two carriers, two converters and a partial set of supports. M repeats and repositions those parts using the photo. The boards come from `main 1`, `RelayPCB` and `OLEDDisplayPCB` in the same Onshape document. The panel sockets use the [006G and 006H](SENSOR_BOX.md) model as an example. Check the enclosure, entry locations, fasteners, spacer heights and cable routes on the actual build. Cable colors and endpoints in the model are illustrative.
