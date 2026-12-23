# Relay board

The relay board is a bought module, the **Whadda WPM400**. It has four 5 V relays. Relay 1 switches the K30 and relay 2 switches the fan. Relays 3 and 4 are not used.

This KiCad project redraws the module to document its [schematic](relay_4ch_schematic.pdf), pin order and size. **It is not needed to build a chamber.** The look and exact positions differ a little from the real board.

![Relay board with labelled control pins and screw terminals](images/relay_connectors.png)

| | |
| --- | --- |
| Size | 75 × 55 × 19 mm |
| Mounting holes | 68.4 × 40 mm, measured from a photo. Check them on the module |
| Control inputs | Specified for 5 to 12 V |

The [sensor board guide](../sensor/README.md#relay-board) lists the connections, and the [main board guide](../main/README.md#relay-board) lists the cable colors on each unit. The [manufacturer manual](https://cdn.velleman.eu/downloads/25/wpm400a4v01.pdf) covers the module itself.

The module on unit 2.1:

![WPM400 relay board fitted in the field box](images/relay_unit_2.1.jpg)
