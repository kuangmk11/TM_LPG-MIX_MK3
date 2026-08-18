# TM_LPG-MIX MK3

A Missing Mile Modular fork of [clarionut/TM_LPG-MIX](https://github.com/clarionut/TM_LPG-MIX),
which is itself a variant of the [TM-LPG-X expander](https://github.com/morganmcw/TM-LPG-X) and
the original [Turing Machine Vactrol Mix expander](https://github.com/TomWhitwell/TuringMixExpander).

## What the module is

A four-input expander for the Turing Machine that can be built as a vactrol **low-pass gate**, as a
vactrol **mixer**, or as both with a front-panel switch selecting between them. Each of the four
inputs is attenuated, buffered, and fed through a pair of vactrols onto two summing busses, so every
input appears in both outputs under the control of the Turing Machine's pulse or gate taps. The
variation switches of the TM-LPG-X are included, and a daughter-board circuit - absorbed into the
main boards on this fork - lets the PULSES and GATES headers be connected simultaneously, with the
active one chosen by a switch or a gate voltage.

## What MK3 changes: decay is a control

The upstream design fixes the decay with soldered parts - a capacitor for LPG mode, a resistor for
Mix - and its README describes an extension the author says he built and tested and calls "very much
worthwhile", but which was never on any board:

> a dual resistor (5k) / potentiometer (50k) combination in place of the fixed 'Mix' resistors, and
> a 2-pole 3- or 4-way switch to select the LPG capacitor values ... in order to make the decay time
> adjustable in both modes.

**MK3 puts it on the design**, and reads that last clause strictly: rather than one adjuster per
leg, the pot goes in the *common return* that both switch throws already share, so it is live
whichever mode is selected.

| Control | What it does |
| --- | --- |
| **DECAY** (RV5, 50k dual-gang) | Sets the shunt on both summing nodes at once, in **both modes**. Clockwise is more shunt, so a longer-reading decay. Mix sweeps 15k1 - 65k1, straddling the 47k the design was tested at. |
| **RANGE** (SW2, marked `33N` / centre / `110N`) | Parallels an extra capacitor onto the LPG timing pair, giving **10n / 33n / 110n**. Centre-off is 10n, which is exactly the board as it was. |

C4 and C5 keep their 10n and become the base value; parallel capacitors can only add, which is why
the base has to be the smallest and the author's 4n7 step is unreachable from a 10n base - DECAY
covers that direction instead. R11/R12 drop 47k to 10k so the Mix sweep stays centred on the tested
value. [BOM.md](BOM.md) has the numbers behind that choice, and a documented wide-sweep build option
(0R links plus an A-taper pot) for the README's literal 5k1 - 55k1 range.

The dual-gang pot is not a convenience. A single shared pot would tie the two channels' shunt
returns together and cross-couple them; two separate pots would let L and R decay drift apart.

The other MK3 changes are the mode-switch throw fix (below), migration onto the house library, and the
project being made self-contained.

## Build state - read this before ordering a board

**The schematic has been re-annotated**, so reference designators below are the current ones and
will not match older notes. The mode switch is **SW3**, the LPG range switch is **SW2**, DECAY is
**RV5**, the Mix shunts are **R11/R12** (10k), the pot end stops **R19/R20** (5k1), the LPG base
caps **C4/C5** (10n) and the range caps **C6/C8** (22n) and **C7/C9** (100n).

| | |
| --- | --- |
| Schematic | **done.** `TM_LPG-MIX_MK3.kicad_sch` is the design of record. |
| Panel | **done.** Two holes added for DECAY and RANGE; no existing hole moved. |
| Board placement | **controls done.** All 26 panel-mounted parts and the four board-to-board connectors are placed. |
| Board routing | **not started.** 57 passives and ICs are still unplaced, and nothing is routed. |
| BOM | matches the schematic, and says so where it is ahead of the boards. |

`TM_LPG-MIX_MK3.kicad_pcb` is the working file. It is a **double-decker**: it carries three
outlines side by side - a left board and a middle board, both 48 x 108, and the panel - and the two
boards get broken out for production once the layout is finished.

- **All controls are on the middle board**, each at the board-relative position it had on the old
  control board, which is what preserves the panel fit. The registration between the two is
  `REG = (1.25, 10.30)`: `panel_rel = board_rel + REG + d`, where `d` is the footprint's own
  origin-to-feature offset - `(7.5, 2.5)` for an Alpha pot shaft, `(0, 6.48)` for a Thonkiconn
  barrel, `(0, 0)` for a toggle bushing or an LED. All 26 controls land on their panel hole within
  0.12 mm, and every panel hole is accounted for.
- **Board-to-board connectors**: both sockets on the middle board's back, both headers on the left
  board's front, all horizontal. Mating pairs are J6-J7 and J8-J9, matched pad-for-pad by giving
  each pair the same board-relative origin.
- What remains is placing the passives and ICs and routing. DRC noise today is from those, from
  unrouted nets, and from netless pot lugs sitting in stale GND pours.

**One thing to check on the bench, not in the files.** Which throw of SW2 gives which capacitor was
derived from SW3 rather than re-derived: both use the same footprint at the same rotation, so SW2
pin 1 sits where SW3 pin 1 sits, and SW3 pin 1 is the LPG throw and the upper panel mark. That makes
`33N` the upper mark. If SW3's own legend turns out inverted, SW2's is inverted the same way - one
listen settles both.

## What's in the repository

Everything lives in the `TM_LPG-MIX_MK3/` folder, as a single KiCad project (`TM_LPG-MIX_MK3.kicad_pro`)
with one schematic and four board files:

| Board file | Contents |
| --- | --- |
| `TM_LPG-MIX_MK3.kicad_pcb` | the original single-board layout - the union of the IC and control boards |
| `TM_LPG-MIX_MK3_IC.kicad_pcb` | the IC board (17 footprints) |
| `TM_LPG-MIX_MK3_control.kicad_pcb` | the control board - pots, jacks, switches, vactrols (62 footprints) |
| `TM_LPG-MIX_MK3_panel.kicad_pcb` | the front panel, drawn as a PCB - graphics only, no footprints |

The schematic is a single flat sheet. The KiCad 5 daughter-board sub-sheet was absorbed into the IC
and control boards during conversion and its parts renumbered, which is why R18 and R19 are a gap in
the resistor numbering. The KiCad 5 files (`TM_LPG-MIX_MK3.sch`, `.pro`, `.net`, `file65201164.sch`
and the `-cache.lib`) are kept alongside as the original pre-conversion design; **`.net` is stale**
and refers to the old refdes set (U5-U7, Q1, SW4, J13).

A parts list is in [BOM.md](BOM.md), with [BOM_DigiKey.csv](BOM_DigiKey.csv) alongside it as an
upload-ready DigiKey list. The potentiometers, jacks, vactrols and both DPDT switches have to be
sourced from synth DIY shops rather than DigiKey; BOM.md explains why for each.

[PANEL_STYLE_v1.09.md](PANEL_STYLE_v1.09.md) is the house style the front panel is drawn to.
The PCB design is intended to be processed using the
[kicad-round-tracks](https://github.com/mitxela/kicad-round-tracks) add-on.

## Libraries

The project is self-contained: clone it, open it, and everything resolves with no global KiCad
configuration. The non-stock footprints come from the
[Missing Mile Modular house library](https://github.com/kuangmk11/MissingMile-KiCad-Library),
vendored into `MMM.pretty` under the `MMM` nickname, with its 3D models in `3d/` and its symbols
in `CGE_symbols.lib` - all registered in the project-local `fp-lib-table` / `sym-lib-table`.
`MMM-library-version.txt` records which revision of the library is installed.

| Footprint | Part |
| --- | --- |
| `MMM:CGE_Vactrol` | home-made axial vactrol |
| `MMM:SW_Taiway_200_SPDT_CommonPin1` | Taiway 200-MSP variation switches and GATES/PULSES |
| `MMM:SW_Taiway_200_DPDT` | Taiway 200-MDP3 - SW3 mode, SW2 range |
| `MMM:Potentiometer_Alpha_RD901F-40-00D_Single_Vertical` | RV1-RV4 input attenuators |
| `MMM:Potentiometer_Alpha_RD902F-40-00D_Dual_Vertical` | RV5 DECAY |
| `MMM:Jack_3.5mm_QingPu_WQP-PJ398SM_Vertical_CircularHoles` | the seven Thonkiconn jacks |
| `MMM:LED_3mm` | panel indicators |

To pick up a newer library, re-run `install.sh <this directory>` from the library repo and
re-run DRC.

The seven jacks now use `MMM:Jack_3.5mm_QingPu_WQP-PJ398SM_Vertical_CircularHoles`, which is
KiCad's stock land pattern vendored unchanged and carrying a working 3D model. They used the stock
library directly until KiCad's own model reference turned out to point at a file that does not
exist - `Connector_Audio.3dshapes` ships four jacks and none of them is this one - so the jacks
rendered as nothing. Going back to the stock footprint brings that back.

`Custom_vactrol.kicad_mod` in the project root is the KiCad 5 predecessor of `CGE_Vactrol`, kept
with the rest of the legacy files. It is not used by the current boards.

## Fixed: the mode switch's throws

The mode switch - SW5 at the time, SW3 since the re-annotation - had a footprint that used to number its pads 3-2-1 / 6-5-4 along each row, mirrored against the Taiway
datasheet's 1-2-3 / 4-5-6. Paired with the stock `Switch:SW_DPDT_x2` symbol the pole still landed
on the correct centre pin, so nothing shorted and DRC was clean - but each switch position selected
the *other* throw, so the LPG/Mix switch chose the opposite mode from the panel legend.

Fixed by swapping its two throws in the schematic (both units are now mirrored, which swaps
pins 1/3 and 4/6 in place and leaves the commons 2/5 where they were) and renumbering the placed
pads to the library's datasheet numbering. Because the nets stayed with their holes, **no copper
moved and nothing needed rerouting**. The schematic reads: pin 1 / 4 to C6 / C5 (LPG capacitors),
pin 3 / 6 to R20 / R21 (Mix resistors), commons on 2 / 5 to `SUMR` and `SUML`.

The two nets that used to carry auto-generated names, `Net-(SW5A-C)` and `Net-(SW5A-A)`, are now
named `LPGR` / `LPGL` and `SHUNTR` / `SHUNTL` as part of the MK3 rewiring.

## Licence

This design is Creative Commons Licensed by Chris Earnshaw: CC-BY-SA - inherited from the parent designs.
