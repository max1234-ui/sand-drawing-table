# Sand Drawing Table

Here is my 3D modeled sand drawing table.

It has a custom PCB that controls the 3 stepper motors that move the magnet, which moves the steel ball across the sand in any pattern.

<img width="978" height="455" alt="Screenshot 2027-01-02 002452" src="https://github.com/user-attachments/assets/f91533ae-f7dd-4acc-802b-b31434556826" />

## PCB enclosure

The PCB is stored in its own custom enclosure:

<img width="555" height="369" alt="Screenshot 2027-01-02 002217" src="https://github.com/user-attachments/assets/cae733a3-d133-4a59-909a-863eab0d7705" />

<img width="656" height="526" alt="image" src="https://github.com/user-attachments/assets/a91fa2e1-2afe-4c41-b54f-2e9a9c7a89af" />

# Bill of Materials

## Fabricated parts

| Qty | Part | Details | Link | Price |
|---|---|---|---|---|
| 1 | PCB | Custom board | [JLCPCB](https://jlcpcb.com/) | See electronics |
| 1 | Acrylic plate | Ø342 mm, 2 mm thick | [DXF file](https://github.com/max1234-ui/sand-drawing-table/blob/main/dxf%20cut/acrylic/acrylic%20plate%202mm.DXF) | ~$15.00 |
| 1 | Base, 4 mm wood | Laser or CNC cut | [DXF file](https://github.com/max1234-ui/sand-drawing-table/blob/main/dxf%20cut/wood/base%204mm.DXF) | ~$12.00 |
| 1 | Base cover, 4 mm wood | Laser or CNC cut | [DXF file](https://github.com/max1234-ui/sand-drawing-table/blob/main/dxf%20cut/wood/base%20cover%204mm.DXF) | ~$12.00 |
| 1 | 3D printed parts | About 378 g filament, 8 h 34 min, 6 plates | [search Amazon](https://www.amazon.fr/s?k=filament+PLA+1.75mm+1kg) | $9.44 |

## Motion and electronics

| Qty | Part | Notes | Link | Price |
|---|---|---|---|---|
| 5 | Board manufacturing + PCBA | Assembled PCBs | [JLCPCB](https://jlcpcb.com/) | $178.63 |
| 3 | Creality 42-34 stepper motor | NEMA 17 | [3D Printing USA](https://3dprintingusa.com/products/official-creality-42-34-stepper-motor?country=US) | $59.97 |
| 3 | Stepper cable | Motor plug to 4-pin XH; check coil pairs | [search Amazon](https://www.amazon.fr/s?k=cable+moteur+pas+a+pas+XH2.54+4+pin+PH2.0+6+pin) | ~$9.00 |
| 2 | Neodymium disc magnet 20×10 mm | N42 | [supermagnete](https://www.supermagnete.de/eng/disc-magnets-neodymium/disc-magnet-20mm-10mm_S-20-10-N) | 9,50 EUR |
| about 2 m | Braided fishing line | Low stretch (Dyneema) | [search Amazon](https://www.amazon.fr/s?k=tresse+peche+dyneema) | ~$10.00 |
| 1 | 12 V power supply, 3 A | Wires into J1 | [search Amazon](https://www.amazon.fr/s?k=alimentation+12V+3A) | ~$12.00 |
| 1 | USB to serial adapter, 3.3 V | For programming through J5 | [search Amazon](https://www.amazon.fr/s?k=adaptateur+USB+TTL+CP2102+3.3V) | ~$5.00 |
| 6 | Female jumper wires | J5 to adapter (5 used, 1 spare) | [search Amazon](https://www.amazon.fr/s?k=cable+dupont+femelle+femelle) | ~$3.00 |
| 1 | Steel ball | Draws in the sand | [search Amazon](https://www.amazon.fr/s?k=bille+acier+10mm) | ~$5.00 |
| 1 bag | Fine sand | Drawing surface | [search Amazon](https://www.amazon.fr/s?k=sable+fin+blanc+decoratif) | ~$5.00 |

## Hardware

| Qty | Part | Link | Price |
|---|---|---|---|
| 12 | M3 × 34 mm screw | [search Amazon](https://www.amazon.fr/s?k=vis+M3x35) | ~$6.00 |
| 9 | M3 × 15 mm screw | [search Amazon](https://www.amazon.fr/s?k=vis+M3x15) | ~$5.00 |

Links marked *search* open a results page: match the value and size before buying.

## Totals

| Item | Price |
|---|---|
| Board manufacturing + PCBA | $178.63 |
| Everything else | ~$179.41 |
| **Total** | **~$358.04** |

Prices are line totals in USD unless marked otherwise. Prices marked ~ are estimates. Shipping is not included.

# PCB

## Schematic

<img width="1535" height="695" alt="image" src="https://github.com/user-attachments/assets/ac4cd833-3959-42b3-88a8-a927b7564a80" />

## Layout

<img width="815" height="804" alt="image" src="https://github.com/user-attachments/assets/20bdf020-deda-44e2-a369-f1e89a64fe5b" />

# Costs

## Custom PCB ×5

<img width="1352" height="819" alt="image" src="https://github.com/user-attachments/assets/0189a91b-75e9-4bed-bbc7-c6f4e2c2bdb2" />

## 3D printing

<img width="336" height="259" alt="image" src="https://github.com/user-attachments/assets/a09aad0e-bbda-4934-b08b-05ccd38522cf" />

<img width="930" height="437" alt="image" src="https://github.com/user-attachments/assets/0cfec5ac-96fa-4001-8727-9096cfab8516" />

---

Some AI was used for the selection of PCB components, BOM creation and help with PCB connections.
