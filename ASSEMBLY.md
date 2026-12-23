# SoilGasFlux chamber assembly

**Mechanical assembly · First draft**

The build order is provisional. Confirm the sequence and hardware sizes during the next physical build.

| Assembled chamber | Exploded view |
| :---: | :---: |
| ![Closed chamber with the actuator and linkage on the right](media/chamber-assembled.png) | ![Exploded chamber with the component groups labelled A through I](media/chamber-exploded.png) |

The letters in the exploded view match the sheets in the [FreeCAD model](cad/Chamber%20-%20Exploded.FCStd). Use the [view controls](README.md#freecad-assembly-for-the-manual) to look up individual parts or see where they fit.

## 1. Seat the chamber on the base

*Sheets A and B*

Fit the one-piece printed base to the soil ring. Seat the O-ring in the groove on top of the base, then lower the acrylic tube onto it. Check that the tube sits evenly before securing the four retaining blocks. Fit the top collar.

## 2. Fit the hinge and guides

*Sheets D, E and F*

Mount the hinge bracket on the collar and attach the complete hinge. Fit the flat bar to the moving leaf with a spacer nut between the leaf and the bar at each fixing.

Place one spring on each outer screw between the guide plates. Slide both plates onto the guide shafts before securing the threaded shaft ends with nuts.

## 3. Connect the actuator

*Sheets C and D*

Mount the actuator at the base pivot. Fit the adapter over the flat actuator tip. Pass the horizontal screw through the lower plate lugs, adapter and actuator eye, then secure it with a nut. Fit the cable gland in the side housing while the cover is off.

### Prepare the actuator cable

Follow [sheet L](output/pdf/actuator-cable-preparation.pdf) with the battery disconnected and cover **033** off. Lay the three-wire cable alongside the [M12 cable on sheet K](output/pdf/m12-cable-preparation.pdf) to estimate the cut length (about **5 m**). Allow enough slack to reach the terminals inside both enclosures.

1. Feed one end through gland **034–038** into housing **032** beside the actuator. Feed the other end through the matching gland at the controller. For the [four-node option](MAIN_BOX.md), use the gland paired with that chamber's M12 socket on the main PCB box. Tighten both glands on the intact outer jacket.
2. Remove the jacket inside each enclosure. Mark the same two wires **A** and **B** at both ends. Cap both ends of the spare wire and leave it unconnected.
3. Strip A and B to the ferrule manufacturer's specified length. Crimp one [single ferrule](PARTS.md#cables-terminals-and-ferrules) onto each wire at each end, **four in total**. With both ends disconnected, check continuity from A to A and B to B. Check that A and B are isolated from each other.

## 4. Attach the lid and arms

*Sheets A, G, H and J*

Apply the continuous strip of neoprene foam around the underside of the lid. Align the four tabs of sensor box **006** under lid **008**. Pass screws **076–079** through the arms, lid and tabs. Fit nuts **080–083** underneath. Fasten the other end of each arm to the flat bar with a short wedge between them.

### Sensor box and PCBs

Follow [sheet J and the standalone sensor-box instructions](SENSOR_BOX.md) to check the panel cutout, fit the eight-socket M12 receptacle and position the two boards. Before installing the boards, seat **006I** and **006J** around the two ports facing the sensor PCB and **006K** around the K30 opening, as shown on [sheet J2](output/pdf/sensor-box.pdf#page=2). Fit perimeter O-ring **006C** in the matching grooves before closing the box. Mark the two identical 4-pin plugs for [`J4` and `J6`](SENSOR_BOX.md#wiring) so they cannot be swapped.

[![Sensor box with both boards and the seated cover O-ring](media/sensor-box-inside.png)](SENSOR_BOX.md)

## 5. Connect the linkage and check closure

*Sheet I*

Pass the lever tube through the link and its mirror. Position the tube between the arms. Thread a screw through the insert in each arm so it enters the adjacent end of the tube. Join the lower ends of both links to the upper guide plate with the shared pin.

Check that the links clear the arms and the guide plates move freely. With the lid closed, look for gaps between the foam and the collar. Adjust the two wedges together until the foam contacts the collar evenly all the way around.

## 6. Connect the main PCB box

*Sheets K, K2, L, M and M2 · Four-node option*

Follow the [main PCB box procedure](MAIN_BOX.md) to mount the boards and power controls, and its [board connections](MAIN_BOX.md#board-connections) to wire each node. For each chamber, connect the [M12 cable](output/pdf/m12-cable-preparation.pdf) from **006G** to the matching female socket and route the [actuator cable](output/pdf/actuator-cable-preparation.pdf) from **032** through the paired gland. The **12 V supply from a separate box** has its own entry. Check one node at a time before closing the enclosure.
