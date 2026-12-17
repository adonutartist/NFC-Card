# NFC Card

## 3D View

| Front | Back |
|:---:|:---:|
| ![3D viewer: front](<img width="1159" height="645" alt="Screenshot_2026-12-18_03-05-41" src="https://github.com/user-attachments/assets/758a1f58-7118-44aa-97d7-d2a53662473c" />) | ![3D viewer: back](<img width="1135" height="603" alt="Screenshot_2026-12-18_03-06-00" src="https://github.com/user-attachments/assets/acccedf4-f84c-416b-a3c9-77f5fee1d17f" />) |

## About

A custom PCB introduction card with an NFC interface. The board uses an NXP NT3H2111 NFC tag with an integrated 25 x 48 mm antenna etched into the PCB copper.

An NFC-capable phone or reader can read the tag after NFC data has been written to it. The NT3H2111 also provides an I2C interface.

## Schematic

![NFC card schematic](<img width="477" height="502" alt="Screenshot_2026-12-18_03-19-14" src="https://github.com/user-attachments/assets/1dc80aa2-9b57-420a-8bb2-d57dfcae9a65" />)

## PCB Layout

![PCB editor view](<img width="1113" height="591" alt="Screenshot_2026-12-18_03-05-21" src="https://github.com/user-attachments/assets/f6971d0c-a8e7-4e61-97a1-c32ea93277cb" />)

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

### PCB fabrication estimate

The board outline is **97.63 x 50.01 mm**. The KiCad board is **2-layer FR-4**, **1.6 mm** thick.

Price reference: [CircuitForge — 5-board PCB prototype offer](https://circuitforge.in/product/pcb-prototype-offer-5-boards-up-to-100-x-100-mm/).

Component prices are left blank where an exact orderable part number and verified price are not available. The PCB fabrication estimate is separate from the component subtotal.
