# Sensor box and PCBs

**Sheets J and J2 · Chamber item 006**  
[Printable drawing](output/pdf/sensor-box.pdf) · [Standalone FreeCAD model](cad/Sensor%20box%20-%20006.FCStd) · [Parts key](media/sensor-box-key.csv) · [PCB files and wiring](pcb/sensor/README.md) · [Chamber assembly](ASSEMBLY.md#4-attach-the-lid-and-arms)

The sensor box mounts under acrylic lid **008**. The two circuit boards sit at right angles inside it. The M12 socket faces up through the lid. The cable gland sits in the side wall.

![Exploded sensor box with the two boards, sensor seals, perimeter O-ring, M12 socket, nut and side gland](media/sensor-box-exploded.png)

| Reference | Part | Position |
| --- | --- | --- |
| 006A | Housing | Four tabs against the underside of the Ø207 mm chamber lid |
| 006B | Lower cover | Removable face under the K30 module |
| 006C | Perimeter O-ring | Seated between the housing and lower cover |
| 006D | [Sensor PCB](pcb/sensor/README.md), 60 × 30 mm | Upright along the side wall |
| 006E | K30 CO₂ sensor module | Flat against the shaped seat on the lower cover |
| 006F | Three-piece cable gland | Side port in the housing |
| 006G | [Tensility 10-04040](https://www.tensility.com/products/10-04040) | Eight-socket M12 receptacle with its own gasket outside the lid |
| 006H | Retaining nut supplied with 006G | Inside the box, below the panel opening |
| 006I | Round O-ring 1 | Right port when viewed from inside the box as on J2 |
| 006J | Round O-ring 2 | Left port in the same view |
| 006K | K30 edge seal | Ø1 mm round cord along the shaped opening in 006B |

## Check the fit before assembly

| Through the acrylic lid | Inside the sensor box |
| --- | --- |
| ![Eight sockets facing out of the lid](media/sensor-m12.png) | ![Boards at right angles inside the translucent housing](media/sensor-box-inside.png) |

**Panel cutout.** The [Tensility installation drawing](https://tensility.s3.us-west-2.amazonaws.com/imports/product_spec_sheets/10-04040.pdf) shows a PG9 cutout with flats, Ø15.3 mm by 13.5 mm across the flats. Check the drawing for tolerances. The chamber CAD retains both round Ø15 mm holes. They lack the flats and leave no nominal clearance at the thread crests. Check the actual openings and thread engagement before machining or tightening. The acrylic is 3 mm thick and the housing adds 1 mm at the opening, within the specified 4.5 mm panel limit.

**Internal clearance.** The [Onshape assembly](https://cad.onshape.com/documents/3bfeef8b93b782312a7e82cd/w/b8e123a836e62b9ac3a96e09/e/4d9d14b4509e1978b014161c) shows local overlaps between the wall, the side gland and some small components on 006D. Check these against the actual parts before printing. The model shows the lead ends only. The supplied 305 mm leads still need a routing plan.

**Solder joints on 006D.** Trim the pins of `J4` and `J6` on the sensor side. In the model they clear the housing around the ports by less than 0.1 mm. A tall solder joint can hold the board off **006I** and **006J**. Check that the board sits flat before fitting the seals.

## Fit the boards and close the box

1. Align the housing tabs and center opening under lid **008**. The model already includes the 1 mm correction that seats the tabs flush. Use the four shared [arm screws and nuts](PARTS.md#sensor-enclosure-under-the-lid).
2. With the lower cover off, insert **006G** from above the acrylic. Keep its gasket on the outside. Fit **006H** from inside the box.
3. Check the gland at the side port. With both boards out, locate the three sensor seals shown on [sheet J2](output/pdf/sensor-box.pdf#page=2).

| Housing wall viewed from inside | Inside face of the lower cover |
| --- | --- |
| ![Two round O-rings seated in the side wall](media/sensor-pcb-seals.png) | ![Round cord following the K30 opening](media/sensor-k30-seal.png) |
| **006J** on the left and **006I** on the right | **006K** around the K30 window |

4. Seat one round O-ring in each circular groove. The ports are 42 mm apart, center to center, and each groove is 1 mm deep. These are housing dimensions. **The O-ring sizes remain unconfirmed.** Align **006D** with the ports, sensors facing the wall and connectors facing into the box. Fit it upright without dislodging either ring.
5. Lay **006K** along the inside edge of the K30 opening in **006B**. The cord has a **1 mm round cross-section**. Follow the tight bend, keeping the window clear. Place **006E** over the opening and check contact along the entire seal on the physical assembly.
6. Connect the boards as listed under [Wiring](#wiring). Keep the leads clear of the cover groove. Seat **006C** around the entire housing groove. Align the matching groove in **006B** and close the cover evenly. Check that the seal stays in place along the straight runs and around all four corners.

![Orange O-ring seated in the housing groove with the cover removed](media/sensor-cover-seal.png)

The groove is 2 mm wide. Its depth is 0.75 mm in the housing and 0.50 mm in the cover. The orange section illustrates the installed seal. **Free size and material remain unconfirmed.** This seal is separate from base O-ring **003**, neoprene strip **007** and the connector gasket.

## Wiring

![Sensor PCB seen from the connector side with every connector and pin labelled](pcb/sensor/images/sensor_connectors.png)

| Sensor PCB | Connects to | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 |
| --- | --- | --- | --- | --- | --- | --- |
| `J4` | **006G**, from main PCB `P1` | 5 V | Limit switch, not used | SDA | SCL | |
| `J6` | **006G**, from main PCB `P2` and the relays | 3.3 V | Fan power | K30 power | GND | |
| `J5` | K30 **006E** | SDA | SCL | K30 power | GND | 3.3 V |
| `J1` | Fan | Fan power | GND | | | |

> **Do not swap the plugs of `J4` and `J6`.** They are identical. Swapped, 5 V reaches the 3.3 V parts and can destroy the BMP280 and Si7021. Mark both plugs.

`J3` and the RJ45 position `J2` are not used. These connections come from the KiCad design and have not been checked on a finished sensor box. The [sensor board guide](pcb/sensor/README.md) covers the K30 terminals, cable colors and known issues.

## Inspect in FreeCAD

Select **J · Sensor box and PCBs** in the [chamber view controls](README.md#freecad-assembly-for-the-manual). Select a reference and choose **Isolate** to inspect it. Sheet J omits the acrylic lid for visibility. Use the assembled chamber view to see the panel connection.

In the standalone model, select **Separation** in the tree and change its value from **0%** for assembled to **100%** for exploded. The perimeter O-ring stays with the housing. The other three seals separate from the boards. All eleven references belong to chamber item **006**. The geometry of **006D** is exported from the [KiCad project](pcb/README.md) without the RJ45 socket.
