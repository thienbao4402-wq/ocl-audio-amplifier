# OCL Audio Amplifier and Split Supply

This Altium Designer project pairs a discrete audio amplifier with a separate rectifier and filter board. The amplifier uses a split supply and connects its output stage directly to the speaker terminal. **OCL** stands for *output capacitor-less*. A useful way to read the design is to trace the speaker node back through the feedback network.

[Amplifier schematic](hardware/amplifier/So_Do_Nguyen_Ly.SchDoc) · [Amplifier PCB](hardware/amplifier/PCB.PcbDoc) · [Supply schematic](hardware/dual-supply/Sheet2.SchDoc) · [Supply PCB](hardware/dual-supply/PCB2.PcbDoc)

![OCL amplifier routing with the power and signal connectors and four output devices identified](docs/amplifier.png)

*Top view generated from selected PCB layers inside the board outline. The annotations identify the connectors and output transistors. The editable PCB is the source for full layer detail.*

## Signal path

| Stage | What to follow on the schematic |
| --- | --- |
| Input | The signal enters HD2, passes through the VR1 wiper and couples through C3 into the input stage. |
| Input and feedback | Q3–Q6 carry BC546 and BC556 markings. R5 returns the output node to the input network. C4 and R9 provide a path toward ground. |
| Drive | Q1, Q2, Q7 and Q8 use TIP41C and TIP42C designations. D1 and D2 form a series diode string in the driver network. |
| Output | QB1–QB2 are marked D718 and QB3–QB4 are marked B688. Their shared output node runs to HD3 pin 1. HD3 pin 2 is ground. |
| Output network | C5 and R10 form a series branch from the output to ground. The speaker connection bypasses that branch. |

The amplifier schematic labels HD1 pins 1, 2 and 3 as **+35 V, GND and −35 V**. These are design labels. The source files contain no measured output power, distortion, load rating or thermal test data.

## Split-supply board

![Split-supply board with bridge rectifier, filter capacitors and headers identified](docs/dual-supply.png)

The second project brings two AC connections to HD1 pins 1 and 3. Pin 2 carries the common reference. DB1 rectifies the input. C1 and C2 provide bulk filtering on opposite sides of ground. C3 and C4 parallel the bulk capacitors. R3 and LED1 form the positive-rail indicator branch.

| Supply HD2 | PCB net | Amplifier HD1 label |
| --- | --- | --- |
| 1 | `NetC1_1` | 1 · +35 V |
| 2 | `GND` | 2 · GND |
| 3 | `NetC2_2` | 3 · −35 V |

The table compares the intended rail order. The supply drawing does not establish a regulated ±35 V output or a verified current rating. The [component register](docs/components.md) records differences between displayed values and library defaults, including the reservoir capacitors.

## Inspect the designs

1. Download or clone the entire repository so the relative document paths stay together.
2. In Altium Designer, open the [amplifier project](hardware/amplifier/Mach_Khuech_Dai_Am_Thanh_OCL.PrjPcb) and the [split-supply project](hardware/dual-supply/machnguondoi.PrjPcb) separately. The latter includes an [ActiveBOM document](hardware/dual-supply/machnguondoi.BomDoc).
3. Cross-probe HD2, C3, R5 and HD3 on the amplifier. On the supply, follow DB1 and the common point between C1 and C2.
4. Review the [referenced libraries and component fields](docs/components.md). The native files retain their placed symbols and footprints. The external library packages were absent from the supplied folders.

**Layout detail.** The amplifier file contains 76 component records. One set of 38 lies inside the board boundary. A second set with repeated reference designators sits outside it. The preview shows the in-board set. The editable file retains both. Check the active outline, duplicate designators and net assignments before deriving a BOM or fabrication data.

## Project scope

This is an analog hardware design with two editable Altium projects. The PCB markings identify a group project. The files do not assign individual responsibilities. No firmware, measured bench results or product video accompanied these designs. The previews show routing and placement only. They omit text, fills and other nonselected layers.

