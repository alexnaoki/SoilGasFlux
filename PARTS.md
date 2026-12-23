# SoilGasFlux chamber parts list

## Mechanical build under review

Use the [numbered assembly drawings](output/pdf/chamber-exploded-assembly.pdf), [single-sheet poster](output/pdf/chamber-numbered-poster.pdf) and [parts key](media/chamber-parts-key.csv) to identify each part. The drawings assign a three-digit number to each of 101 mechanical items, including all 29 screws. The linear actuator and rod share number **029**. Both leaves of the supplied hinge share **055**, shown on sheets E and F.

Quantities are for one chamber. Part numbers in this section refer to the named Onshape Part Studio. Dimensions marked **approximate** need checking on the physical build before ordering or cutting stock.

| Assembly | Parts per chamber | Fit and source |
| --- | --- | --- |
| Soil ring interface | 1 continuous base and 4 retaining blocks | Use Part 5 as one piece with Parts 1–4 from `SoilRing_Chamber_interface Copy 2`. This replaces the four separate base segments in the earlier assembly. |
| Base O-ring | 1 continuous O-ring, item 003 | Seat it in the groove on top of base 002 beneath acrylic tube 004. The groove is 3 mm wide and 1.3 mm deep on a 196 mm centerline diameter. Measure the free inside diameter and cord thickness of the O-ring before ordering. |
| Actuator-side housing | 1 housing and 1 cover | Parts 8 and 9 from the same studio. These sit beside the linear actuator at the base. |
| Cable entry | 1 cable gland with an outer sealing washer and an inner locknut | The sloped side of the actuator housing has a Ø16 mm opening through a 2 mm wall. Confirm the gland thread and cable diameter before ordering. |
| Lid arms | 1 left arm, 1 right arm and 2 short wedges | 3D print Parts 1 and 2 from `Arms Copy 2 Copy 1 Copy 1` and two copies of Part 5. The studio is in `ALUMINIUM_Parts`. Omit the long tapered Parts 3 and 4. |
| Sensor enclosure | 1 assembly, item 006 | Use the body, lower cover and three-piece cable gland from [latest Copy 1](https://cad.onshape.com/documents/3bfeef8b93b782312a7e82cd/w/b8e123a836e62b9ac3a96e09/e/4d9d14b4509e1978b014161c). See [sheet J](SENSOR_BOX.md) for the boards, sensor seals, cover O-ring and M12 socket, and sheet G for the four shared screws. |
| Lid seal | 1 continuous strip of adhesive neoprene foam tape, item 007 | Follow the circumference on the underside of the lid. The tape is **approximately** 10 mm wide and 4 mm thick before compression. |
| Lever tube | 1 hollow tube, 2 threaded inserts and 2 M3 screws | The outside diameter is **approximately** 6 mm. Each screw projects **approximately** 10 mm into its end of the tube after tightening. Verify the tube bore, cut length and screw lengths on the build. |
| Linkage | 1 link and 1 mirrored link | Use Part 14 and its mirror, Part 15, from `connector_connector Copy 1`. The pair shares the lever tube and the guide-plate pivot. |
| Guide shafts | 2 round 8 mm shafts and 2 M8 nuts | Cut external M8 threads on the shaft ends. The nuts replace the two shaft collars. Confirm the threaded length and pitch against the hardware. |
| Guide plates | 2 compression springs, 2 M4 screws and 2 M4 nuts | Place one spring on each outer screw between the upper and lower plates. The CAD gap is 10 mm and the screw centers are 68 mm apart. Measure the free spring length, diameter, wire size and screw length separately. |
| Actuator tip | 1 adapter, 1 M4 through-screw and 1 M4 nut | Fit Part 4 from `new_interface Copy 1` over the flat end of the actuator. This horizontal screw is separate from the two vertical spring screws. |

### M4 mounting screws and nuts

The seven joints below use **24 M4 screws, 24 retaining nuts and 3 spacer nuts** per chamber. Count the two spring screws and the actuator tip screw separately. Lengths are measured from under the head. The model shows one length per location for review.

| Joint | Screws | Length shown | Other length to check | M4 nuts |
| --- | ---: | ---: | --- | --- |
| [Four base blocks](media/base-block.png) | 8 | 25 mm | 20 mm is too short for the modeled base | 8 |
| [Printed arms to flat bar through short wedges](media/arm-wedge.png) | 4 | 20 mm | 25 mm | 4 |
| [Printed arms, lid and sensor tabs](media/lid-mount.png) | 4 | 16 mm | 12 mm falls short of the modeled nut | 4 |
| [Top collar to bracket, between the guide shafts](media/collar-mount.png) | 1 | 12 mm | 16 mm | 1 |
| [Fixed hinge leaf to upright bracket](media/collar-mount.png) | 3 | 12 mm | 16 mm | 3 |
| [Moving hinge leaf to flat bar](media/hinge-spacers.png) | 3 | 12 mm | 16 mm | 3 retaining + 3 spacers |
| [Lower actuator pivot through both base tabs](media/lower-pivot.png) | 1 | 35 mm assumed | Measure on the chamber | 1 |

**Check the base screws before ordering.** Each screw passes through a 5 mm flange and 17 mm of the base ring. A 25 mm screw leaves 3 mm for the nut, just short of the 3.2 mm thickness used in the model. Measure the actual parts and confirm thread engagement. At the lower actuator pivot, the two outer faces are 30 mm apart.

Fit one spacer nut between the moving hinge leaf and the flat bar on each of the three screws. The spacer nuts, shown in gold, fill the 3 mm gap. Fit the three retaining nuts on the far side of the flat bar.

![Three gold spacer nuts between the hinge leaf and the flat bar, with three retaining nuts above](media/hinge-spacers.png)

### Sensor enclosure under the lid

[Sensor box and PCBs](SENSOR_BOX.md) lists subparts **006A–006K**. The cover uses one continuous O-ring **006C** of unconfirmed free size. The M12 panel receptacle **006G** uses its own gasket and retaining nut **006H**. Check the PG9 cutout against the [manufacturer drawing](https://tensility.s3.us-west-2.amazonaws.com/imports/product_spec_sheets/10-04040.pdf) before fabrication.

| Sensor seal | Quantity per box | Specification |
| --- | ---: | --- |
| 006I and 006J | 2 | One round O-ring per port facing the sensor PCB **006D**. Free sizes unconfirmed. |
| 006K | 1 | Ø1 mm round cord following the K30 opening in the lower cover. |

See the [seated views on J2](output/pdf/sensor-box.pdf#page=2). The three sensor seals are separate from **006C** and the receptacle gasket.

Keep the Ø207 mm lid **008** with its Ø15 mm center opening. Align the four tabs of **006** with the four holes in the lid. The FreeCAD model lowers the enclosure 1 mm relative to the source assembly to seat the tabs flush against the lid.

Pass each M4 screw **076–079** through an arm, the lid and a 3 mm tab. Fit nuts **080–083** below the tabs. The modeled stack measures 9 mm before the nut. A 16 mm screw extends 3.8 mm beyond the modeled 3.2 mm nut. Check the actual length on the chamber.

| Item 006 with its boards and cover seal | Nuts underneath the mounting tabs |
| --- | --- |
| ![Sensor box with both boards, M12 receptacle and orange seal](media/sensor-enclosure.png) | ![Two retaining nuts under the near tabs](media/lid-mount.png) |

**Check the sensor cable gland before printing.** The three gland pieces overlap the enclosure wall in the source CAD. The drawing retains that geometry for comparison with the fitted part.

### Cable gland beside the actuator

The model shows the compression cap on the outside of the housing. The sealing washer sits between the gland shoulder and the sloped wall. The locknut bears against the inside face. The gland profile and 8 mm cable opening are illustrative.

| Housing exterior | Section through the gland |
| --- | --- |
| ![Gland in the sloped wall of the actuator housing](media/cable-gland.png) | ![Locknut inside the housing, sealing washer in gold outside and compression cap on the right](media/gland-section.png) |

### Printed arm holes and lid adjustment

The **Ø4.50 mm** holes pass through the mounting flange. The **Ø3.85 mm** side hole passes through the upright rib, 10 mm from the end. It takes the insert for the M3 screw. The tube spans the gap between the two ribs, which measures 81 mm in the CAD assembly.

![Top and side projections of the printed arms showing the mounting hole and the side hole](media/printed-arm-holes.svg)

Fit one short wedge between each arm and the hinge crosspiece. The source wedge is 25 mm long with a 2° taper. Adjust the two wedges together to change how the lid meets the seal. Check the foam contact around the full circumference on the assembled chamber.

### Lever tube and mirrored links

Slide the tube through the upper holes of both links. Position it between the arm ribs. Each M3 screw threads through an insert in its arm and extends into the adjacent end of the tube. The 10 mm estimate refers to the portion inside the tube after tightening. Measure the complete screw length separately.

![Section showing two M3 screws, their inserts, the hollow tube and the mirrored links](media/lever-tube-section.svg)

### Actuator connection to the lower guide plate

Slide the flat end of the actuator into the 7 mm slot in Part 4. Place the adapter between the two lugs under the lower guide plate. Align the holes and pass one M4 screw through the first lug, both adapter walls and the actuator eye between them, then through the second lug. Fit the M4 nut on the opposite side.

![Section along the horizontal M4 screw through both guide plate lugs, Part 4 and the flat actuator end](media/actuator-tip-section.svg)

The adapter measures 18 × 14.5 × 10 mm in the CAD model. Its two holes and the plate lug holes are Ø4.5 mm. Check the screw head and nut against the rounded lug roots. Measure the flat end and the required screw length on the build before choosing hardware.

## Four-node main PCB box

Quantities cover one fully populated [main PCB box with a separate 12 V supply](MAIN_BOX.md). The terminal and cable counts below exclude the fittings at the chambers.

| Assembly | Per node | Four-node box |
| --- | --- | --- |
| Electronics | 1 [main PCB](pcb/main/README.md), 1 [relay module](pcb/relay/README.md), 1 OLED, 1 step-down converter and 1 switch | 4 of each, with matching harnesses |
| Carrier | 1 plate, 2 rail tabs and 2 outer supports | 4 plates, 8 tabs and 8 supports, plus board spacers and fixings |
| Sensor entry | 1 female 8-pin M12 panel receptacle with gasket and nut | 4 box receptacles in addition to the four chamber sockets **006G** |
| Actuator entry | 1 cable gland with seal and locknut | 4 box glands sized to the [actuator cable](#cables-terminals-and-ferrules) |
| Shared mounting hardware | One pair of nodes per column | 1 enclosure and backplate, 6 rail sections with end links and blocks, 2 twin converter trays and 2 switch brackets |
| Incoming power | One switched branch per node | 1 separate 12 V cable entry with strain relief, supply cable and distribution terminals |

The [FreeCAD layout](cad/Main%20PCB%20box%20-%20Assembly%203.FCStd) uses **140 × 120 × 5 mm** carriers and **150 × 16 × 8.5 mm** rail sections from Assembly 3. The converter model has **61 × 31 mm** mounting centers. Verify the mounting pattern on the installed modules and check the wall fittings before drilling.

## Sensors, controller and display

| Part | Description | Supplier |
| --- | --- | --- |
| Senseair K30 (030-8-0006) | CO₂ sensor | [DigiKey](https://www.digikey.ch/en/products/detail/senseair/030-8-0006/10416533) |
| Silicon Labs SI7021-A20-IMR | Relative humidity and temperature sensor | [DigiKey](https://www.digikey.ch/en/products/detail/silicon-labs/SI7021-A20-IMR/5048940) |
| Raspberry Pi Pico W (SC0918) | Microcontroller board with Wi-Fi | [DigiKey](https://www.digikey.ch/en/products/detail/raspberry-pi/SC0918/16608263) |
| Seeed Studio 104020208 | 0.96-inch I²C OLED display, 128 × 64 pixels | [DigiKey](https://www.digikey.ch/en/products/detail/seeed-technology-co-ltd/104020208/10667534) |

**Check the CO₂ sensor before ordering.** The [README](README.md) names the [K30 FR](https://senseair.com/product/k30-fr/) (030-8-0010), but its supplier link points to the standard [K30](https://senseair.com/product/k30/) (030-8-0006) listed above.

### Parts on the printed circuit boards

One set per chamber, taken from the [KiCad projects](pcb/README.md). The K30, Pico W and connectors have their own rows elsewhere on this page. Resistors and capacitors are listed in the KiCad files.

| Board | Reference | Part | Job |
| --- | --- | --- | --- |
| [Main](pcb/main/README.md) | `U1` | Toshiba TB6612FNG | Motor driver |
| Main | `U2` | Texas Instruments CD74HC4050M96 | Level shifter for the SD card |
| Main | `U3` | TF-001B | microSD card slot |
| Main | `U4`, `Y1` | DS1307ZN+ with a 32.768 kHz crystal | Real-time clock |
| Main | `BT1` | MY-1220-03 holder with a CR1220 cell | Clock battery |
| Main | `U5` | LP2985-3.3 | 3.3 V regulator for the SD card |
| [Sensor](pcb/sensor/README.md) | `BMP280` | Bosch BMP280 | Pressure sensor |
| Sensor | `Si7021` | Silicon Labs Si7021-A20 | Humidity and temperature sensor |
| Sensor | `U2` | AP2112K-3.3 | 3.3 V regulator |
| Sensor | `Q1`, `Q2` | BSS138 | Level shifters for SCL and SDA |

The RJ45 sockets, buttons `B1`–`B3` and limit switch connector `J3` are in the design but not used.

## Actuator, fan and power controls

| Part | Description | Supplier |
| --- | --- | --- |
| DFRobot FIT0805 | 6 V linear actuator, 50 mm stroke | [DigiKey](https://www.digikey.ch/en/products/detail/dfrobot/FIT0805/14824999) |
| Mechatronics G4020M05B-RSR-EM | 5 V axial fan, 40 × 40 × 20 mm | [DigiKey](https://www.digikey.ch/en/products/detail/mechatronics-fan-group/G4020M05B-RSR-EM/5424930) |
| DFRobot DFR0379 | LM2596 DC–DC step-down converter | [DigiKey](https://www.digikey.ch/en/products/detail/dfrobot/DFR0379/7087190) |
| Whadda WPM400 | Relay module with four 5 V relays, 75 × 55 × 19 mm. Relays 1 and 2 are used. | [Conrad](https://www.conrad.ch/fr/p/whadda-wpm400-module-relais-1-pc-s-2330789.html) |
| Goobay miniature toggle switch | Panel switch | [Galaxus](https://www.galaxus.ch/en/s4/product/goobay-kippschalter-miniatur-buttons-switches-20867424) |

**Check the actuator voltage before ordering.** The FIT0805 is a 6 V part and the main PCB feeds the motor driver from **+5 V**. The model and voltage of the actuator in the field are [still to be confirmed](pcb/main/README.md#still-to-confirm).

## JST EH connectors

Match each cable housing to the board header in the same row. All three pairs have a 2.5 mm pitch. The part numbers link to DigiKey.

| Positions | Cable housing | PCB header |
| ---: | --- | --- |
| 2 | [EHR-2](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/EHR-2/527224) | [B2B-EH-A](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/B2B-EH-A/926520) |
| 4 | [EHR-4](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/EHR-4/527226) | [B4B-EH-A](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/B4B-EH-A/758748) |
| 5 | [EHR-5](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/EHR-5/527227) | [B5B-EH-A](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/B5B-EH-A/926522) |

| Positions | Main PCB | Sensor PCB | Housings per chamber |
| ---: | --- | --- | ---: |
| 2 | `Motor_1` (`Motor_2` unused) | `J1` (`J3` unused) | 2 |
| 4 | `P1`, `P2`, `J6`, `RelayInput1` | `J4`, `J6` | 6 |
| 5 | | `J5` | 1 |

The housing count covers the connectors in use at the board end of each cable.

Use one [JST SEH-001T-P0.6 crimp contact](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/SEH-001T-P0-6/527267) per populated housing position.
The [original supplier link](https://www.digikey.ch/en/products/detail/te-connectivity-amp-connectors/440134-1/4569872) references TE Connectivity 440134-1. Compatibility with the JST EH housings is unconfirmed.

## Cables, terminals and ferrules

For the [actuator cable on sheet L](output/pdf/actuator-cable-preparation.pdf), allow about **5 m of three-wire cable**, **four single ferrules** and **two insulating end caps** for the spare wire. Match each ferrule to the conductor size and terminal depth. Check that both the [housing gland](#cable-gland-beside-the-actuator) and the second gland at the controller fit the cable's outer diameter.

| Part | Description | Supplier |
| --- | --- | --- |
| Tensility 10-03839 | 8-pin M12 plug with shielded cable, 5 m | [DigiKey](https://www.digikey.ch/en/products/detail/tensility-international-corp/10-03839/13548395) |
| NorComp 858FA08-103RAU1 | 8-pin M12 plug with screw terminals | [DigiKey](https://www.digikey.ch/en/products/detail/norcomp-inc/858FA08-103RAU1/16633408) |
| [Tensility 10-04040 · 006G](SENSOR_BOX.md) | 8-socket M12 panel receptacle with 305 mm leads | [DigiKey](https://www.digikey.ch/en/products/detail/tensility-international-corp/10-04040/14292256) |
| Würth Elektronik 691137710002 | 2-position PCB terminal block, 5 mm pitch | [DigiKey](https://www.digikey.ch/en/products/detail/w%C3%BCrth-elektronik/691137710002/6644051) |
| American Electrical 1382015 | Twin ferrule, 2 × 1.5 mm² | [DigiKey](https://www.digikey.ch/en/products/detail/american-electrical-inc/1382015/2233585) |
| American Electrical 1182015 | Single ferrule, 1.5 mm² | [DigiKey](https://www.digikey.ch/en/products/detail/american-electrical-inc/1182015/266422) |
| American Electrical 1181050 | Single ferrule, 0.5 mm² | [DigiKey](https://www.digikey.ch/en/products/detail/american-electrical-inc/1181050/266373) |

## Chamber body, seal and fasteners

| Part | Specification | Supplier |
| --- | --- | --- |
| PLEXIGLAS® XT tube | 300 mm × 200 mm | [POLYVANTIS](https://www.polyvantis-shop.com/en-de/products/ro0a070gt.html) |
| RS PRO 2309661 O-ring cord | EPDM rubber, 2 mm diameter, 10 m roll | [Distrelec](https://www.distrelec.ch/en/ring-cord-2mm-10m-15-shore-epdm-rubber-black-rs-pro-2309661/p/30418997) |
| Alfer aluminium round bar | 8 mm diameter, 1 m length | [Jumbo](https://www.jumbo.ch/fr/gros-outillage-atelier/ferrures-accessoires/profils/profiles-en-aluminium/alfer-barre-ronde-en-aluminium---8-mm--1-m/p/3198043) |
| Brass heat-set inserts | M3 × 5 mm, pack of 100 | [Bastelgarage](https://www.bastelgarage.ch/m3-5mm-gewindeeinsatze-messing-heat-insert-100stk) |
