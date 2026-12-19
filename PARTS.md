# SoilGasFlux chamber parts list

## Sensors, controller and display

| Part | Description | Supplier |
| --- | --- | --- |
| Senseair K30 (030-8-0006) | CO₂ sensor | [DigiKey](https://www.digikey.ch/en/products/detail/senseair/030-8-0006/10416533) |
| Silicon Labs SI7021-A20-IMR | Relative humidity and temperature sensor | [DigiKey](https://www.digikey.ch/en/products/detail/silicon-labs/SI7021-A20-IMR/5048940) |
| Raspberry Pi Pico W (SC0918) | Microcontroller board with Wi-Fi | [DigiKey](https://www.digikey.ch/en/products/detail/raspberry-pi/SC0918/16608263) |
| Seeed Studio 104020208 | 0.96-inch I²C OLED display, 128 × 64 pixels | [DigiKey](https://www.digikey.ch/en/products/detail/seeed-technology-co-ltd/104020208/10667534) |

**Check the CO₂ sensor before ordering.** The [README](README.md) names the [K30 FR](https://senseair.com/product/k30-fr/) (030-8-0010), but its supplier link points to the standard [K30](https://senseair.com/product/k30/) (030-8-0006) listed above.

## Actuator, fan and power controls

| Part | Description | Supplier |
| --- | --- | --- |
| DFRobot FIT0805 | 6 V linear actuator, 50 mm stroke | [DigiKey](https://www.digikey.ch/en/products/detail/dfrobot/FIT0805/14824999) |
| Mechatronics G4020M05B-RSR-EM | 5 V axial fan, 40 × 40 × 20 mm | [DigiKey](https://www.digikey.ch/en/products/detail/mechatronics-fan-group/G4020M05B-RSR-EM/5424930) |
| DFRobot DFR0379 | LM2596 DC–DC step-down converter | [DigiKey](https://www.digikey.ch/en/products/detail/dfrobot/DFR0379/7087190) |
| Whadda WPM400 | Relay module | [Conrad](https://www.conrad.ch/fr/p/whadda-wpm400-module-relais-1-pc-s-2330789.html) |
| Goobay miniature toggle switch | Panel switch | [Galaxus](https://www.galaxus.ch/en/s4/product/goobay-kippschalter-miniatur-buttons-switches-20867424) |

## JST EH connectors

Match each cable housing to the board header in the same row. All three pairs have a 2.5 mm pitch. The part numbers link to DigiKey.

| Positions | Cable housing | PCB header |
| ---: | --- | --- |
| 2 | [EHR-2](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/EHR-2/527224) | [B2B-EH-A](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/B2B-EH-A/926520) |
| 4 | [EHR-4](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/EHR-4/527226) | [B4B-EH-A](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/B4B-EH-A/758748) |
| 5 | [EHR-5](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/EHR-5/527227) | [B5B-EH-A](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/B5B-EH-A/926522) |

Use one [JST SEH-001T-P0.6 crimp contact](https://www.digikey.ch/en/products/detail/jst-sales-america-inc/SEH-001T-P0-6/527267) per populated housing position.
The [original supplier link](https://www.digikey.ch/en/products/detail/te-connectivity-amp-connectors/440134-1/4569872) references TE Connectivity 440134-1. Compatibility with the JST EH housings is unconfirmed.

## Cables, terminals and ferrules

| Part | Description | Supplier |
| --- | --- | --- |
| Tensility 10-03839 | 8-pin M12 plug with shielded cable, 5 m | [DigiKey](https://www.digikey.ch/en/products/detail/tensility-international-corp/10-03839/13548395) |
| NorComp 858FA08-103RAU1 | 8-pin M12 plug with screw terminals | [DigiKey](https://www.digikey.ch/en/products/detail/norcomp-inc/858FA08-103RAU1/16633408) |
| Tensility 10-04040 | 8-socket M12 panel receptacle with 305 mm leads | [DigiKey](https://www.digikey.ch/en/products/detail/tensility-international-corp/10-04040/14292256) |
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
