# TM_LPG-MIX MK3

A Missing Mile Modular fork of [clarionut/TM_LPG-MIX](https://github.com/clarionut/TM_LPG-MIX),
which is itself a variant of the [TM-LPG-X expander](https://github.com/morganmcw/TM-LPG-X) and
the original [Turing Machine Vactrol Mix expander](https://github.com/TomWhitwell/TuringMixExpander).

## What the module is

It includes the variation switches of the TM-LPG-X, but can be built using capacitors (LPG), resistors (Mix) or with a pin header to allow switching between LPG or Mix mode via a front panel switch (with the resistors and capacitors mounted on the switch).

In their original forms an LPG module would be connected to the Turing Machine PULSES header and a Mix module to the GATES header. This design includes a daughter board which allows both headers to be connected simultaneously. The active connection is selected by a switch or a gate voltage input (the gate input is only active when the switch is OFF).

Taken together, these features allow the unit to be built as a TM-LPG-X, a Turing Machine Vactrol Mix with variation switches, or as a fully configurable combination of the two. Experience since first completing this project has shown that the combination of home made vactrols (https://www.thingiverse.com/thing:6178403) using ultrabright red LEDs and GL5528 LDRs with 220nF capacitors for C5 and C6 leads to such a rapid decay time that the low-pass gate effect is essentially inaudible, though it is visible on an oscilloscope. Reducing the value of these capacitors to 10nF gives a decay time in the region of 0.5 - 1 second which is much more suitable for an LPG. In a similar way, the decay time in Mix mode can be increased by using resistors with a value greater than 10k in place of the capacitors. E.g. 47k resistors in Mix mode give a similar decay time to the 10nF capacitors in LPG mode. A very interesting further extension is to use a dual resistor (5k) / potentiometer (50k) combination in place of the fixed 'Mix' resistors, and a 2-pole 3- or 4-way switch to select the LPG capacitor values (e.g. 100, 33, 10 & 4.7nF) in order to make the decay time adjustable in both modes. I've now tested this ehancement and it is very much worthwhile. I used the resistor and capacitor values shown, but different values may work better depending on the characteristics of the vactrols used.

## What's in the repository

Everything lives in the `TM_LPG-MIX_MK3/` folder, as a single KiCad project (`TM_LPG-MIX_MK3.kicad_pro`)
with one schematic and four board files:

| Board file | Contents |
| --- | --- |
| `TM_LPG-MIX_MK3.kicad_pcb` | the original single-board layout - the union of the IC and control boards |
| `TM_LPG-MIX_MK3_IC.kicad_pcb` | the IC board (17 footprints) |
| `TM_LPG-MIX_MK3_control.kicad_pcb` | the control board - pots, jacks, switches, vactrols (62 footprints) |
| `TM_LPG-MIX_MK3_panel.kicad_pcb` | the front panel, drawn as a PCB |

The KiCad 5 files (`TM_LPG-MIX_MK3.sch`, `.pro`, `.net`, `file65201164.sch` and the `-cache.lib`)
are kept alongside them as the original pre-conversion design. The current work is the KiCad 10
`.kicad_sch` / `.kicad_pcb` set.

A parts list is in [BOM.md](BOM.md), generated from the board files and covering the boards exactly as drawn - all 79 placements. [BOM_DigiKey.csv](BOM_DigiKey.csv) alongside it is an upload-ready DigiKey list. Note that the potentiometers, jacks, vactrols and the DPDT mode switch all have to be sourced from synth DIY shops rather than DigiKey - BOM.md explains why for each. The adjustable-decay extension described above is not on the boards, so its parts are not in either list; BOM.md says which ones you would need to add.

[PANEL_STYLE_v1.08.md](PANEL_STYLE_v1.08.md) is the house style the front panel is drawn to.
The PCB design is intended to be processed using the
[kicad-round-tracks](https://github.com/mitxela/kicad-round-tracks) add-on.

## Libraries

The custom vactrol footprint (`Custom_vactrol.kicad_mod`), the custom symbol library
(`CGE_symbols.lib`) and the 3D models in `3d/` all ship with the project. `CGE_symbols` and the
project's `TM_LPG-MIX_MK3.pretty` footprint library are registered in the project-local
`sym-lib-table` / `fp-lib-table`, so they resolve without any global KiCad configuration.

Two footprint libraries are **not** included and must exist in your global footprint table:

- `Footprints` - provides `CGE_Vactrol` (8 placements)
- `Modular` - provides `SW_100_SPDT` (4 placements) and `SW_200_MDP3_DPDT` (1 placement)

## Licence

This design is Creative Commons Licensed by Chris Earnshaw: CC-BY-SA - inherited from the parent designs.
