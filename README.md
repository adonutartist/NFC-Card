# NFC Card

## 3D View

| Front | Back |
|:---:|:---:|
| ![Front 3D](NFC-business-card-PCB/Pics/3dfront.png) | ![Back 3D](NFC-business-card-PCB/Pics/3dback.png) |

## About

A custom PCB business card with an NFC interface. The board uses an NXP NT3H2111 NFC tag with an integrated 25 x 48 mm antenna etched into the PCB copper.

An NFC-capable phone or reader can read the tag after NFC data has been written to it. The NT3H2111 also provides an I2C interface.

## Schematic

![NFC card schematic](NFC-business-card-PCB/Pics/sch.png)

## PCB Layout

![PCB editor view](NFC-business-card-PCB/Pics/pcbeditor.png)

## Bill of Materials

The full component list and fabrication estimate are in [bom.csv](bom.csv).

| Reference | Qty | Part | Package / details |
|:--|--:|:--|:--|
| U1 | 1 | NXP NT3H2111W0FHKH | XQFN-8, 1.6 x 1.6 mm |
| R1 | 1 | 47 Ω resistor | 0603 SMD |
| C1 | 1 | 220 nF capacitor | 0603 SMD |
| D1 | 1 | LED | 0805 SMD |
| AE1 | 1 | NFC antenna | 25 x 48 mm, etched into PCB copper |

The antenna is part of the PCB layout and is not a separately purchased component. The schematic does not specify exact manufacturer part numbers for R1, C1 or D1, so those fields are left unspecified in the BOM.

### Made for Advent YSWS by Nemo :D
