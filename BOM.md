# BOM

Generated from `TM_LPG-MIX_MK3/TM_LPG-MIX_MK3.kicad_sch`, which is the design of record.

**This list is ahead of the board files.** The MK3 decay controls are in the schematic and on the
panel, but the control board has not been relaid to carry them yet - see the README. Eight
placements below (RV5, SW7, C15-C18, R24, R25) exist in the schematic only. Everything else is on
the boards exactly as drawn. 87 placements, 34 distinct lines.

Two parts to this list:

1. **[BOM_DigiKey.csv](BOM_DigiKey.csv)** - upload-ready DigiKey list. Go to [digikey.com/en/mylists](https://www.digikey.com/en/mylists), create a list and choose the spreadsheet upload option, then pick the CSV. Every part on it was checked as Active and in stock at the time of writing **except the two MK3 additions** - the 5k1 resistor and the 22n capacitor - whose part numbers follow the same manufacturer series as their neighbours but have not been stock-checked. Verify before ordering, since stock moves.
2. **Source elsewhere** (further below) - the parts DigiKey does not stock. On this build that includes some things you cannot finish the module without.

Quantities are exactly what one module needs, with no spares.

**This module has no Eurorack power header.** It is powered through the two 2x8 expander headers,
J18 (GATES) and J21 (PULSES), whose pins 11-16 carry -12V, GND and +12V from the Turing Machine.

## Resistors

The board draws `R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm`, so these are ordinary 1/4W parts with a 6.3mm body - an exact fit for the footprint. Short-body 1/6W resistors also seat fine on the 7.62mm pitch if you prefer them; swap `MFR-25FBF52-` for `MFR-12FTF52-` on any line.

| Value | Qty | Refs | Part Number |
| --- | --- | --- | --- |
| 2k | 8 | R1, R2, R7, R8, R9, R10, R15, R16 | MFR-25FBF52-2K |
| 10k | 4 | R6, R14, **R20, R21** | MFR-25FBF52-10K |
| 47k | 3 | R5, R13, R22 | MFR-25FBF52-47K |
| 5k1 | 2 | **R24, R25** | MFR-25FBF52-5K1 |
| 100k | 4 | R3, R11, R17, R23 | MFR-25FBF52-100K |
| 470R | 2 | R4, R12 | MFR-25FBF52-470R |

R20 and R21 were 47k. They are the Mix-mode shunt, and MK3 puts a 5k1 + 50k rheostat in series
with them, so they drop to 10k to keep the sweep centred on the value the design was tested at -
see "Decay" below. R24 and R25 are the pot's end stops.

R18 and R19 are not placed - the reference numbering has gaps, which is normal. They belonged to
the KiCad 5 daughter board, whose circuit was absorbed into the IC and control boards.

## Capacitors

Both values use the same `C_Disc_D4.3mm_W1.9mm_P5.00mm` footprint, so both want 5mm lead pitch.

| Value | Qty | Refs | Part Number | |
| --- | --- | --- | --- | --- |
| 100n | 11 | C1 (control), C2-C4, C7, C8, C12-C14 (IC board), **C16, C18** | K104K15X7RF53H5 | Bypass, coupling, and the slow LPG step |
| 22n | 2 | **C15, C17** | C322C223K5R5TA | The middle LPG step |
| 10n | 2 | C5, C6 | C322C103K5R5TA | Vactrol timing, the base value |

C5 and C6 are the vactrol timing components and set the LPG decay. The README explains the choice:
220n there gives a decay so fast the low-pass gate is essentially inaudible, and 10n - the value the
boards are drawn with - gives roughly 0.5 to 1 second.

On MK3 they stay at 10n and become the **base** value. SW7 parallels C15/C17 (22n) or C16/C18
(100n) onto them, giving **10n / 33n / 110n** with SW7 centre-off equal to the board as it was.
Parallel capacitors can only add, which is why the base has to be the smallest value and the
author's 4n7 step is out of reach from a 10n base - the DECAY pot covers that direction instead.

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
| Toggle SPDT ON-OFF-ON | 4 | SW1, SW2, SW3, SW6 | 200MSP3T2B1M2QE | Sub-miniature, 10-48 bushing, PC pins - the E-Switch equivalent of the Taiway 200-series the footprint names |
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
| Toggle DPDT ON-OFF-ON | **2** | SW5, **SW7** | Tayda, Love My Switches, Small Bear | Taiway 200-MDP3-T2B1M2QE. Identical parts - SW7 is the LPG RANGE switch. See the note below. |
| Potentiometer Alpha RD902F-40-00D, **50k dual-gang linear** | 1 | **RV5** | Thonk, Modular Addict, Tayda | 9mm vertical, two gangs. B50K. This is the DECAY control - see the note below. |

Also needed: **5** knobs, the front panel, M3 mounting hardware, and two 16-way IDC ribbon cables to
connect J18 and J21 to the Turing Machine's expander headers. There is no Eurorack power cable on
this module - see the note at the top.

**The DECAY knob must be 16 mm or smaller.** It sits 11.1 mm from the right edge of a 10 HP panel,
so a 20 mm knob leaves 1.1 mm. The house travel ring is drawn at r = 7.2 and is meant to stay
visible with a knob fitted, which caps the knob at 14.4 mm anyway - the same knob the four input
attenuators take.

### Potentiometer taper

The schematic and the boards give the value as `100k` with no taper, and the footprint name
`Potentiometer_Alpha_RD901F-40-00D_Single_Vertical` is Alpha's 9mm vertical body, which carries no
taper suffix either. All four sit in the same place electrically: pad 3 to the input jack tip, pad 1
to ground, wiper to a TL074 buffer input - a plain input attenuator. Linear (B100K) is the sensible
default, since this is a Turing Machine expander and the incoming signal is as often stepped CV as
audio; an audio taper crams most of a CV range into the end of the sweep. Audio taper is a drop-in
swap if you only ever run audio into it.

**RV5 is different and its taper *is* specified: linear, B50K.** It is not an attenuator but a
rheostat - pins 1 and 2 (and 4 and 5) only, with 3 and 6 left open - setting the shunt on both
summing nodes at once. It has to be dual-gang: a single shared pot would tie the two channels'
shunt returns together and cross-couple them, and two separate pots would let L and R decay drift
apart. An open wiper raises the shunt rather than muting the channel, so leaving pins 3 and 6
unconnected is a benign failure mode rather than a risk.

### Why the DPDT is not on the DigiKey list

The footprint names the Taiway 200-MDP3-T2B1M2QE. Its E-Switch equivalent, `200MDP3T2B1M2QEH`, is listed by DigiKey but not stocked - 13 week manufacturer lead time and a 576 piece minimum order. The single-pole version used for SW1/SW2/SW3/SW6 *is* stocked, which is why those four are on the CSV and this one is not. Get the DPDT from a synth DIY shop.

### Vactrols

You chose bought vactrols, so the eight VTL5C3 are listed above. The README documents the home-made alternative: an ultrabright red LED plus a GL5528 LDR in a printed shell ([Thingiverse 6178403](https://www.thingiverse.com/thing:6178403)). DigiKey stocks neither the VTL5C nor the GL5528, so either route is an order somewhere else. Note the README's finding that home-made vactrols behave differently enough from commercial ones that the timing values may want retuning.

## Decay: what MK3 adds, and the wide-sweep build option

The inherited README describes an enhancement its author says he built and tested - a 5k + 50k
combination in place of the fixed Mix resistors, and a 2-pole switch selecting the LPG capacitor -
"in order to make the decay time adjustable in both modes". **MK3 puts it on the design.**

Rather than one adjuster per leg, the 5k1 + 50k sits in the *common return* both SW5 throws share,
so DECAY is live whichever mode is selected:

| | shunt to ground | sweep |
| --- | --- | --- |
| Mix | R20/R21 10k + R24/R25 5k1 + RV5 | **15k1 - 65k1**, straddling the tested 47k |
| LPG | selected capacitor + R24/R25 5k1 + RV5 | 5k1 - 55k1 in series with 10n / 33n / 110n |

Turning DECAY clockwise means more shunt, so a longer-reading decay in both modes.

**Why R20/R21 are 10k.** The shunt divides against the vactrol LDR, so the -6 dB point falls where
the LDR resistance equals the shunt: the shunt range *is* the decay range. But a small shunt also
drops the level while the gate is open, and those pull opposite ways:

| R20/R21 | Mix sweep | Decay range | Level span, VTL5C3 | Level span, home-made vactrols | 47k lands at |
| --- | --- | --- | --- | --- | --- |
| 22k | 27k1 - 77k1 | 2.85x | 0.20 dB | 0.93 dB | 40% rotation |
| **10k** | **15k1 - 65k1** | **4.31x** | **0.43 dB** | **1.84 dB** | **64% rotation** |
| 0R link | 5k1 - 55k1 | 10.8x | 1.40 dB | 5.18 dB | 84% rotation |

**Wide-sweep build option.** Fit 0R links for R20/R21 and an **A-taper** RD902F instead, and you get
the README's literal 5k1 - 55k1, 10.8x of range. The costs: about 5 dB of ducking at the fully
anticlockwise end if you build with home-made GL5528 vactrols, whose on-resistance is several kOhm
rather than the VTL5C3's ~1k, and the tested 47k stranded at 84% of rotation. The A taper is what
stops a 10.8x range bunching its whole bottom decade into the first fifth of the travel. It is one
resistor value and one pot suffix, so it is a real choice, not a redesign.
