# Printed circuit boards

KiCad projects for the electronics of one chamber. Each unit uses one of each board.

| Main PCB | Sensor PCB | Relay board |
| :---: | :---: | :---: |
| [![Main PCB with labelled connectors](main/images/main_connectors.png)](main/README.md) | [![Sensor PCB with labelled connectors](sensor/images/sensor_connectors.png)](sensor/README.md) | [![Relay board with labelled terminals](relay/images/relay_connectors.png)](relay/README.md) |

| Board | Project | Size | Mounting holes | Location |
| --- | --- | --- | --- | --- |
| Main | [main.kicad_pro](main/main.kicad_pro) | 90 × 60 mm | 84 × 54 mm, M3 | [Main PCB box](../MAIN_BOX.md) |
| Sensor | [sensor.kicad_pro](sensor/sensor.kicad_pro) | 60 × 30 mm | 54 × 24 mm, M3 | [Sensor box](../SENSOR_BOX.md) |
| Relay | [relay_4ch.kicad_pro](relay/relay_4ch.kicad_pro) | 75 × 55 mm | 68.4 × 40 mm | [Main PCB box](../MAIN_BOX.md) |

## Wiring guides

- [Main PCB](main/README.md): connectors, cables inside the box, power, Pico pins and measurement cycle
- [Sensor PCB](sensor/README.md): connectors, relay contacts, the 8-wire sensor cable and known issues
- [Relay board](relay/README.md): what the KiCad version is for

## Open the projects

The files were saved with **KiCad 10**. Open the `.kicad_pro` file of a board. The parts that are not in the standard KiCad libraries are in [libraries](libraries) and load through relative paths, so keep the folders together.

## Design rule check

| Board | Errors | Unrouted | Notes |
| --- | ---: | ---: | --- |
| Main | 0 | 2 | +5 V and +3.3 V are [separate sections on purpose](main/README.md#power-sections-on-the-board) |
| Sensor | 5 | 0 | Four come from the unused RJ45. See [known issues](sensor/README.md#known-issues) |
| Relay | 0 | 0 | |

## Source and 3D models

These are copies of the working KiCad projects, taken on 2026-12-23. Only the library paths and the links in the guides were changed. After changing a board, update its copy here and the matching board in the FreeCAD models:

| Board | FreeCAD model |
| --- | --- |
| Main and relay | [Main PCB box - Assembly 3](../cad/Main%20PCB%20box%20-%20Assembly%203.FCStd), four nodes |
| Sensor | [Sensor box - 006](../cad/Sensor%20box%20-%20006.FCStd) and [Chamber - Exploded](../cad/Chamber%20-%20Exploded.FCStd), item 006D |

For the FreeCAD models, export STEP without the parts that are not fitted: `Chamber1` and `B1`–`B3` on the main PCB, and `J2` on the sensor PCB.
