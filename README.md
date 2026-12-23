# SoilGasFlux

Hub regarding all content (design, FCS, microcontroller codes, etc)

[![DOI](https://zenodo.org/badge/904940201.svg)](https://doi.org/10.5281/zenodo.14748701)

## Table of Contents

1. [Overview](#1-overview)
2. [Parametric Chamber Design](#2-parametric-chamber-design)
   - [Mechanical assembly manual (draft)](ASSEMBLY.md)
3. [Electronics Components](#3-electronics-components)
   - [PCB files and wiring](pcb/README.md)
   - [Four-node main PCB box](MAIN_BOX.md)
4. [Code Sequence Protocol](#4-code-sequence-protocol)
5. [Software Usage](#5-software-usage)
   - [5.1 Basic Usage](#51-basic-usage)
   - [5.2 Chamber Design Optimization](#52-chamber-design-optimization)
   - [5.3 Chamber Concentration Estimation](#53-chamber-concentration-estimation)
   - [5.4 Key Functions](#54-key-functions)

## 1. Overview

The SoilGasFlux project is a comprehensive system for measuring soil gas flux using automated chamber methods. This repository contains the design files, component specifications, software implementation, and usage documentation for building and operating a soil gas flux measurement system.

Key features:
- Parametric chamber design with optimization tools
- Automated sensor control and data collection
- Real-time CO₂ concentration monitoring
- Minimum detectable flux calculations
- Environmental condition monitoring (temperature, pressure, humidity)

## 2. Parametric Chamber Design
You can find the open parametric chamber design in the following [Onshape](https://cad.onshape.com/documents/81d348b54346ea1719aa28fc/w/b6c933126d12ebbc0499649b/e/b6b78fd96ae35c486c05966b?renderMode=0&uiState=68cd3d69b71714451e669da5) file.

The chamber design is fully parametric, allowing for optimization based on:
- Expected soil gas flux ranges
- Environmental conditions (temperature, pressure)
- Sensor specifications and accuracy requirements
- Measurement duration constraints

<img src="https://github.com/alexnaoki/SoilGasFlux/blob/main/media/chamber_open.png" width=50% height=50%>

### FreeCAD assembly for the manual

The [mechanical assembly manual](ASSEMBLY.md) shows how the chamber fits together and which FreeCAD sheets to use at each stage.

Use the [numbered chamber model](cad/Chamber%20-%20Exploded.FCStd) for assembly manual updates. It contains 101 mechanical items, including 29 screws. Keep the three-digit item numbers consistent across revisions. This copy is independent of the parametric Onshape design.

Open the model in FreeCAD and run [Chamber_explode.FCMacro](cad/Chamber_explode.FCMacro) from the same folder. Choose a sheet from A to J to see its part numbers, or select **Overview** for the whole chamber. **Assembled** and **Exploded** change the view. The saved geometry stays in the exploded position.

[Sheet J · Sensor box and PCBs](SENSOR_BOX.md) expands item 006 into eleven references. The [standalone FreeCAD model](cad/Sensor%20box%20-%20006.FCStd) includes the two boards, three sensor seals, cover O-ring and M12 panel connector. [Sheet J2](output/pdf/sensor-box.pdf#page=2) shows the seals with the boards removed.

## 3. Electronics Components

The [four-node main PCB box](MAIN_BOX.md) groups four chamber controllers in one enclosure with a separate 12 V supply. Use the [FreeCAD model](cad/Main%20PCB%20box%20-%20Assembly%203.FCStd) to inspect the layout and [sheets M and M2](output/pdf/main-pcb-box.pdf) to assemble and check each node.

The [KiCad projects](pcb/README.md) hold the current circuit boards, each with its connector diagram:

| Board | Location | Job |
| --- | --- | --- |
| [Main PCB](pcb/main/README.md) | Main PCB box | Controls one chamber, reads the sensors and saves the data |
| [Sensor PCB](pcb/sensor/README.md) | Sensor box under the lid | Measures pressure, temperature and humidity. Connects the K30 and the fan |
| [Relay board](pcb/relay/README.md) | Main PCB box | Bought module, Whadda WPM400. Switches the K30 and the fan |

The following table lists the electronic components used in the soil gas flux measurement system:

| Component | Manufacturer | Description | Estimated Price (CHF) | References |
|-----------|--------------|-------------|----------------------|------------|
| K30 FR | Senseair | CO₂ concentration sensor | 40 - 60 | https://www.digikey.ch/en/products/detail/senseair/030-8-0006/10416533 |
| BMP280 | BOSCH | Atmospheric pressure and temperature sensor | 4-10 | https://www.mouser.ch/ProductDetail/Seeed-Studio/101020192?qs=024T18Co8YdGd5l6wDffag%3D%3D|
| SI7021 | Silicon Labs | Humidity and temperature sensor | 8-15 | https://www.mouser.ch/ProductDetail/Silicon-Labs/SI7015-A20-GM?qs=p9T7GgSe1IGDY%2FrAbLv4xw%3D%3D|
| Raspberry Pi Pico W | Raspberry Pi | Microcontroller with WiFi | 5-12 |https://www.digikey.ch/en/products/detail/raspberry-pi/SC0918/16608263 |
| TB6612FNG | Toshiba | Dual motor driver | 1-5 | https://www.mouser.ch/ProductDetail/Toshiba/TB6612FNGC8EL?qs=rsevcuukUAy2UalRuv4E%2FQ%3D%3D|
| DS1307 | Maxim/Analog | Real-time clock | 3-6 | https://www.mouser.ch/ProductDetail/Analog-Devices-Maxim-Integrated/DS1307ZN%2bTR?qs=0Y9aZN%252BMVCXXDgd6v9FkqQ%3D%3D|
| CD74HC4050 | Texas Instruments | Hex high-to-low level shifter | 1-3 | https://www.mouser.ch/ProductDetail/Texas-Instruments/CD74HC4050NSR?qs=xFfolx0DHx0NphgBW5EqrA%3D%3D|


*Note: Prices are estimated in Swiss Francs and may vary by supplier, quantity, and market conditions. For current pricing and availability, please check the respective Swiss distributor websites. Some components may be available as breakout boards or development modules from distributors like Distrelec.ch as well.*

## 4. Code Sequence Protocol

The measurement protocol follows a structured sequence for automated soil gas flux measurements. You can find the complete microcontroller implementation in the following [repository](https://github.com/alexnaoki/SoilGasFlux-RaspberryPi).

The protocol includes:
- Chamber deployment and sealing
- Sensor initialization and calibration
- Continuous data logging during measurement period
- Data transmission and storage
- Chamber opening and system reset

<img src="https://github.com/alexnaoki/SoilGasFlux/blob/main/media/code_sequence_protocol.png" width=100% height=100%>

## 5. Software Usage

The `src/chamber_design.py` module provides tools for calculating minimum detectable flux (MDF) and optimizing chamber dimensions based on sensor specifications and environmental conditions.

### 5.1 Basic Usage

```python
from src.chamber_design import ChamberDesign, mdf_nickerson2016

# Calculate minimum detectable flux for a specific chamber configuration
mdf = mdf_nickerson2016(
    Aa=30000,      # analytical accuracy [ppb]
    tc=120,        # closure time [s]
    freq=1,        # measurement frequency [Hz]
    V=0.00628,     # chamber volume [m³] (π × 0.2² / 4 × 0.2)
    A=0.0314,      # chamber surface area [m²] (π × 0.2² / 4)
    P=101325,      # atmospheric pressure [Pa]
    T=298.15       # temperature [K]
)
print(f"Minimum detectable flux: {mdf:.2f} nmol m⁻² s⁻¹")
```

### 5.2 Chamber Design Optimization

```python
# Initialize chamber design with expected conditions
chamber = ChamberDesign(
    expected_flux_range=(500, 8000),    # expected flux range [nmol m⁻² s⁻¹]
    temperature_range=(280, 300),       # temperature range [K]
    pressure_range=(100000, 110000),    # pressure range [Pa]
    sensors_frequency=1,                # sensor frequency [Hz]
    sensors_accuracy=30000,             # sensor accuracy [ppb]
    measurement_time=120                # measurement duration [s]
)

# Calculate minimal height for a given diameter
chamber.minimal_height(diameter=0.25)  # diameter in meters

# Estimate maximum chamber concentration during measurement
chamber.estimate_max_chamber_concentration(diameter=0.2, height=0.2)
```

### 5.3 Chamber Concentration Estimation

You can also estimate the maximum CO₂ concentration that will be reached during a measurement:

```python
# Estimate concentration change for specific chamber dimensions
chamber.estimate_max_chamber_concentration(
    diameter=0.2,  # chamber diameter [m]
    height=0.2     # chamber height [m]
)
```

### Output Example
```
Minimal height of the chamber:
height <= 0.XX m
ratio:   X.XX cm

Chamber volume: XXX.X cm3
Chamber surface area: XX.X cm2
Estimated final concentration during the measurement: XXX.X ppm
```

### 5.4 Key Functions

- `mdf_nickerson2016()`: Calculate minimum detectable flux based on Nickerson et al. (2016) methodology
- `ChamberDesign.minimal_height()`: Determine optimal chamber height for given diameter and flux requirements
- `ChamberDesign.estimate_max_chamber_concentration()`: Estimate maximum CO₂ concentration during measurement
- `ChamberDesign.ratio_area_perimeter()`: Calculate area-to-perimeter ratio for chamber optimization
- `dcdt_from_soilgasflux()`: Calculate concentration change rate from soil gas flux
- `mole_fraction_water_vapor()`: Calculate water vapor mole fraction for humidity corrections

