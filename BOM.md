# BOM

Generated from the board files - `TM_LPG-MIX_MK3/TM_LPG-MIX_MK3.kicad_pcb`, which is exactly the union of
`TM_LPG-MIX_MK3_control.kicad_pcb` (62 footprints) and `TM_LPG-MIX_MK3_IC.kicad_pcb` (17 footprints), with no
overlap and identical values throughout. Every line below is a footprint that exists on a board.
79 placements, 31 distinct lines.

Two parts to this list:

1. **[BOM_DigiKey.csv](BOM_DigiKey.csv)** - upload-ready DigiKey list. Go to [digikey.com/en/mylists](https://www.digikey.com/en/mylists), create a list and choose the spreadsheet upload option, then pick the CSV. Every part on it was checked as Active and in stock at the time of writing - verify before ordering, since stock moves.
2. **Source elsewhere** (further below) - the parts DigiKey does not stock. On this build that includes some things you cannot finish the module without.

Quantities are exactly what one module needs, with no spares.

**This module has no Eurorack power header.** It is powered through the two 2x8 expander headers,
J18 (GATES) and J21 (PULSES), whose pins 11-16 carry -12V, GND and +12V from the Turing Machine.

## Resistors

The board draws `R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm`, so these are ordinary 1/4W parts with a 6.3mm body - an exact fit for the footprint. Short-body 1/6W resistors also seat fine on the 7.62mm pitch if you prefer them; swap `MFR-25FBF52-` for `MFR-12FTF52-` on any line.

| Value | Qty | Refs | Part Number |
| --- | --- | --- | --- |
| 2k | 8 | R1, R2, R7, R8, R9, R10, R15, R16 | MFR-25FBF52-2K |
| 10k | 2 | R6, R14 | MFR-25FBF52-10K |
| 47k | 5 | R5, R13, R20, R21, R22 | MFR-25FBF52-47K |
| 100k | 4 | R3, R11, R17, R23 | MFR-25FBF52-100K |
| 470R | 2 | R4, R12 | MFR-25FBF52-470R |

R18 and R19 are not placed on either board - the reference numbering has gaps, which is normal.

## Capacitors

Both values use the same `C_Disc_D4.3mm_W1.9mm_P5.00mm` footprint, so both want 5mm lead pitch.

| Value | Qty | Refs | Part Number | |
| --- | --- | --- | --- | --- |
| 100n | 9 | C1 (control), C2-C4, C7, C8, C12-C14 (IC board) | K104K15X7RF53H5 | Bypass and coupling |
| 10n | 2 | C5, C6 | C322C103K5R5TA | Vactrol timing |

C5 and C6 are the vactrol timing components and set the LPG decay. The README explains the choice:
220n there gives a decay so fast the low-pass gate is essentially inaudible, and 10n - the value the
boards are drawn with - gives roughly 0.5 to 1 second. If you want to experiment, this is the pair to
change.

## Semiconductors

| Description | Qty | Refs | Part Number | |
| --- | --- | --- | --- | --- |
| LED 3mm red diffused | 8 | D1-D8 | WP710A10ID | Panel indicators |
| Diode 1N914 | 1 | D10 | 1N914 | DO-35 |
| Transistor 2N3904 | 1 | Q2 | 2N3904BU | TO-92 |
| Op Amp TL074 | 1 | U1 | TL074CN | 14-DIP |
| Op Amp TL072 | 1 | U2 | TL072CP | 8-DIP |
| Analog switch CD4053B | 5 | U3, U4, U8, U9, U10 | CD4053BE | 16-DIP, all on the IC board |

## Sockets, switches and connectors

Every IC footprint in this design is a `_Socket` variant, so the sockets below are not optional extras - the board is drawn for them.

| Description | Qty | Refs | Part Number | |
| --- | --- | --- | --- | --- |
| IC socket 16-DIP | 5 | U3, U4, U8, U9, U10 | 4816-3000-CP | |
| IC socket 14-DIP | 1 | U1 | 4814-3000-CP | |
| IC socket 8-DIP | 1 | U2 | 4808-3000-CP | |
| Toggle SPDT ON-OFF-ON | 4 | SW1, SW2, SW3, SW6 | 200MSP3T2B1M2QE | Sub-miniature, 10-48 bushing, PC pins - the E-Switch equivalent of the Taiway 100-series the footprint names |
| Header 2x8 male 2.54mm | 2 | J18, J21 | PRPC008DAAN-RC | GATES and PULSES to the Turing Machine - these also bring in the power |
| Header 1x10 male | 1 strip | J22, J23 | PRPC040SAAN-RC | 1x40 breakaway, 20 pins needed. On the IC board. |
| Socket 1x10 female | 2 | J24, J25 | PPTC101LFBN-RC | On the control board. J22/J24 and J23/J25 are the board-to-board pairs. |

## Source elsewhere

DigiKey stocks none of these. They are left out of the CSV so the upload matches every line.

| Description | Qty | Refs | Where | |
| --- | --- | --- | --- | --- |
| Vactrol VTL5C3 or equivalent | 8 | V1-V8 | Small Bear, Tayda, Thonk, synthCube | See the note below |
| Potentiometer Alpha RD901F-40-00D, 100k | 4 | RV1-RV4 | Thonk, Modular Addict, Tayda | 9mm vertical. Taper is not specified by the design - see the note below. |
| 3.5mm jack QingPu PJ398SM | 7 | J10, J11, J12, J14-J17 | Thonk, Modular Addict | Thonkiconn |
| Toggle DPDT ON-OFF-ON | 1 | SW5 | Tayda, Love My Switches, Small Bear | Taiway 200-MDP3-T2B1M2QE. See the note below. |

Also needed: 4 knobs, the front panel, M3 mounting hardware, and two 16-way IDC ribbon cables to
connect J18 and J21 to the Turing Machine's expander headers. There is no Eurorack power cable on
this module - see the note at the top.

### Potentiometer taper

The schematic and the boards give the value as `100k` with no taper, and the footprint name
`Potentiometer_Alpha_RD901F-40-00D_Single_Vertical` is Alpha's 9mm vertical body, which carries no
taper suffix either. All four sit in the same place electrically: pad 3 to the input jack tip, pad 1
to ground, wiper to a TL074 buffer input - a plain input attenuator. Linear (B100K) is the sensible
default, since this is a Turing Machine expander and the incoming signal is as often stepped CV as
audio; an audio taper crams most of a CV range into the end of the sweep. Audio taper is a drop-in
swap if you only ever run audio into it.

### Why the DPDT is not on the DigiKey list

The footprint names the Taiway 200-MDP3-T2B1M2QE. Its E-Switch equivalent, `200MDP3T2B1M2QEH`, is listed by DigiKey but not stocked - 13 week manufacturer lead time and a 576 piece minimum order. The single-pole version used for SW1/SW2/SW3/SW6 *is* stocked, which is why those four are on the CSV and this one is not. Get the DPDT from a synth DIY shop.

### Vactrols

You chose bought vactrols, so the eight VTL5C3 are listed above. The README documents the home-made alternative: an ultrabright red LED plus a GL5528 LDR in a printed shell ([Thingiverse 6178403](https://www.thingiverse.com/thing:6178403)). DigiKey stocks neither the VTL5C nor the GL5528, so either route is an order somewhere else. Note the README's finding that home-made vactrols behave differently enough from commercial ones that the timing values may want retuning.

## The adjustable-decay extension is not on these boards

The README describes an enhancement it calls "very interesting" and reports having tested: a 5k
resistor plus a 50k potentiometer in place of the fixed Mix resistors, and a 2-pole 3- or 4-way
rotary switch selecting between 100n, 33n, 10n and 4n7 for the LPG timing capacitors.

**None of that is on the boards.** There is no rotary switch footprint, no 5k1, no 50k pot, and no
33n or 4n7 anywhere in `TM_LPG-MIX_MK3.kicad_pcb`, `TM_LPG-MIX_MK3_control.kicad_pcb` or
`TM_LPG-MIX_MK3_IC.kicad_pcb`. C5 and C6 are ordinary disc-capacitor footprints with 10n fitted directly.
If you want the extension you are hand-wiring it off-board in place of C5/C6, and the extra parts -
2x 5k1, 2x 50k 9mm pots, 2x 33n, 2x 4n7, 2x 100n and the rotary switch - are yours to add. They are
deliberately not in the list above or in the CSV, which cover the boards as drawn.
