# Component and library register

[Return to the project](../README.md)

The tables pair each schematic designator with the footprint stored in the PCB file. The visible **Comment** can differ from the library **Value**. A dash indicates an absent value field. Spelling and units follow the saved records. Use these tables to review the design before preparing a purchasing BOM.

The project includes the placed component data. The standalone library files listed here were absent from the supplied folders and their history archives. Obtain the matching originals before updating parts from a library. The library names are file references, not download links.

On the amplifier board, the repeated off-board set uses the same designators. Each part appears once below. On the supply board, C1 and C2 display `10000uF/63V` while the value fields read `220uF/450V`. Verify the capacitor selection and the bridge package before sourcing parts.

## Amplifier

The schematic contains **38 unique designators**. Referenced symbol and footprint libraries are listed below.

- `PCB(3).PcbLib`
- `PCB(6).PcbLib`
- `ThuVien_Sch.SchLib`

| Ref. | Displayed comment | Value field | Symbol reference | PCB footprint |
| --- | --- | --- | --- | --- |
| `C1` | `100uF` | `100uF/35V/50V` | `CP3` | `CP1.5/3.4` |
| `C2` | `104` | `100pF` | `CN1_5` | `CN1` |
| `C3` | `22uF` | `10uF/50V` | `CP1` | `CP1/2` |
| `C4` | `100uF` | `100uF/35V/50V` | `CP3` | `CP1.5/3.4` |
| `C5` | `104` | `100pF` | `CN1_5` | `CN1` |
| `C6` | `104` | `100pF` | `CN1_5` | `CN1` |
| `C7` | `100uF` | `100uF/35V/50V` | `CP3` | `CP1.5/3.4` |
| `D1` | `1N4007` | — | `Diode Power` | `DIODE/POW/1A` |
| `D2` | `1N4007` | — | `Diode Power` | `DIODE/POW/1A` |
| `HD1` | `Nguon` | `Header 3` | `Hed3` | `HED3` |
| `HD2` | `Jack` | `Header 2` | `Hed2` | `HED2` |
| `HD3` | `LOA` | `Header 2` | `Hed2` | `HED2` |
| `Q1` | `TIP41C` | `TIP41C` | `TIP41C` | `QTO-220` |
| `Q2` | `TIP42C` | `TIP42C` | `TIP42C` | `QTO-220` |
| `Q3` | `BC546` | `BC 546,BC 547,BC 548` | `BC 546` | `QTO-92` |
| `Q4` | `BC546` | `BC 546,BC 547,BC 548` | `BC 546` | `QTO-92` |
| `Q5` | `BC556` | `C9015` | `PNP_EBC` | `QTO-92` |
| `Q6` | `BC556` | `C9015` | `PNP_EBC` | `QTO-92` |
| `Q7` | `TIP41C` | `TIP41C` | `TIP41C` | `QTO-220` |
| `Q8` | `TIP42C` | `TIP42C` | `TIP42C` | `QTO-220` |
| `QB1` | `D718` | `D718` | `D718` | `QTO-247` |
| `QB2` | `D718` | `D718` | `D718` | `QTO-247` |
| `QB3` | `B688` | `B688` | `B688` | `QTO-247` |
| `QB4` | `B688` | `B688` | `B688` | `QTO-247` |
| `R1` | `56/3W` | — | `Res 3W` | `DIEN TRO 3W (tube)` |
| `R2` | `2.2k` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R3` | `100` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R4` | `820/3W` | — | `Res 3W` | `DIEN TRO 3W (tube)` |
| `R5` | `47k` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R6` | `33k` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R7` | `33k` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R8` | `47k` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R9` | `1.5k` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R10` | `10/5W` | — | `Res 5W` | `DIEN TRO 5W` |
| `R11` | `2.2k` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R12` | `100` | `R1/4W - 1K` | `Res` | `DIEN TRO 1/4 W` |
| `R13` | `56/3W` | — | `Res 3W` | `DIEN TRO 3W (tube)` |
| `VR1` | `50K` | `VR 10K` | `Var Resitor` | `VOL_1` |

## Split supply

The schematic contains **11 unique designators**. Referenced symbol and footprint libraries are listed below.

- `Altium Library.IntLib`
- `Cty1.PcbLib`
- `Cty1.SchLib`
- `syhaunguyen.SchLib`

| Ref. | Displayed comment | Value field | Symbol reference | PCB footprint |
| --- | --- | --- | --- | --- |
| `C1` | `10000uF/63V` | `220uF/450V` | `CP9` | `CP4.5/19` |
| `C2` | `10000uF/63V` | `220uF/450V` | `CP9` | `CP4.5/19` |
| `C3` | `104` | `104` | `CN-SEMI-DIP` | `C-SE-7,5x10x9x5x4` |
| `C4` | `104` | `104` | `CN-SEMI-DIP` | `C-SE-7,5x10x9x5x4` |
| `DB1` | `Diode Brideg` | `Cau 1A` | `DB` | `CAU 1A` |
| `HD1` | `Header 3` | `Header 3` | `Hed3` | `HED3` |
| `HD2` | `Header 3` | `Header 3` | `Hed3` | `HED3` |
| `LED1` | `LED` | `LED 3 ly Single Colour` | `LED` | `LED-3MM-YELLOW` |
| `R1` | `10k` | — | `Res` | `RES-1/2W` |
| `R2` | `10k` | — | `Res` | `RES-1/2W` |
| `R3` | `10k` | — | `Res` | `RES-1/2W` |

