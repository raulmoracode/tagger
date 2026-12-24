# Tagger

A wearable NFC badge and PCB business card designed by [raulmoracode](https://raulmoracode.com).

Tap the badge with an NFC-enabled phone to open a link — the board is a functioning
13.56 MHz NFC tag with a red LED indicator, built as a thin PCB that can be worn as a
badge.

<p align="center">
  <img title="tagger" alt="Tagger PCB badge" src="./tagger_images/tagger.png" width="80%">
</p>

## Links

- Project page: [raulmoracode.com/tagger](https://raulmoracode.com/tagger)
- Link hub: [raulmoracode.com/links](https://raulmoracode.com/links)
- Repository: [github.com/raulmoracode/tagger](https://github.com/raulmoracode/tagger)

## How it works

An NFC reader (a phone, for example) radiates a 13.56 MHz field. The on-board spiral
antenna couples with that field and feeds the NXP NT3H1101W0FTTJ NFC tag IC. The IC
harvests operating power from the field, exposes its NDEF memory to the reader and lights
the on-board red LED through the current-limiting resistor. The I2C and field-detection
pins are not connected on this board; the tag is used as an NFC Forum Type 2 tag whose
content can be written with a phone app such as NFC Tools.

## Hardware summary

| Item | Value |
| --- | --- |
| NFC IC | NXP `NT3H1101W0FTTJ` (`U1`), TSSOP8 / SOT505-1 |
| Antenna | On-board spiral copper coil, tuned for 13.56 MHz |
| Tuning capacitor | `C2` = 2 pF, 0603 |
| Supply decoupling | `C1` = 220 nF, 0603 |
| Indicator LED | `D1` = red 0603 LED in series with `R1` = 65 Ω, 0603 |
| Board size | 50.8 mm × 88.9 mm (2.0 in × 3.5 in) |
| Stack-up | 2-layer FR4, 1.6 mm thick, 35 µm copper, 1.51 mm core |
| PCB tooling | KiCad 10.0 project (`tagger.kicad_pro`) |

Net connections from the schematic:

- `U1` pins 1 and 8 connect to the antenna coil and the 2 pF tuning capacitor `C2`.
- `U1` pins 6 and 7 are the harvested supply rail, decoupled by `C1` and driving the LED
  branch through `R1`.
- `U1` pins 3 (`SCL`), 4 (`FD`) and 5 (`SDA`) are unconnected.
- The layout uses 10 copper zones; the board file contains no routed track segments or
  vias.

## Repository layout

| Path | Purpose |
| --- | --- |
| `tagger.kicad_pro`, `tagger.kicad_sch`, `tagger.kicad_pcb` | KiCad 10 project, schematic and board layout |
| `tagger_output_files/` | Fabrication Gerbers and Gerber job file for `tagger` |
| `tagger_bom/tbom.html` | Interactive HTML BOM generated from the board |
| `tagger_3dmodels/NT3H1101W0FTTJ.stp` | 3D STEP model for the NFC IC |
| `tagger_images/tagger.png` | Render of the badge |
| `tagger-backups/` | KiCad project backup archive (`tagger V1.zip`) |
| `fp-lib-table`, `sym-lib-table`, `fp-info-cache` | KiCad footprint/symbol library tables and cache |
| `.opencode/opencode.json` | Project configuration for OpenCode plugins and skills |
| `.history/` | KiCad local-history snapshots (tracked as a Git link, not source) |

## Fabrication

The latest plotted Gerbers are committed in [`tagger_output_files/`](./tagger_output_files).
To regenerate them from the board with a local KiCad 10 installation:

```sh
kicad-cli pcb export gerbers --output tagger_output_files/ tagger.kicad_pcb
```

[`tagger_bom/tbom.html`](./tagger_bom/tbom.html) is an Interactive HTML BOM page generated
from the board; open it in a browser to inspect placement and component values.

## Design status and known limitations

- Only the red LED branch and the NFC coil/tuning network are populated in the schematic;
  the I2C bus and field-detection output of the NT3H1101 are left unconnected.
- `sym-lib-table` and `fp-lib-table` still point to the original author's Windows library
  paths for the NXP part, so a fresh checkout opens the design but ERC reports missing
  library entries until those tables are remapped.
- There is no automated test or CI pipeline. Running `kicad-cli sch erc tagger.kicad_sch`
  and `kicad-cli pcb drc tagger.kicad_pcb` with KiCad 10.0.9 reports pre-existing
  violations (9 ERC, 23 DRC and 1 unconnected item at the time of writing); see
  [CONTRIBUTING.md](./CONTRIBUTING.md) before changing the board.
- There is no `LICENSE` file in this repository yet; the design is published for reference
  and is a fork of the original project below. Confirm reuse terms with the maintainer.

## Documentation

- [ARCHITECTURE.md](./ARCHITECTURE.md) — hardware blocks, nets, layout and repository boundaries
- [CONTRIBUTING.md](./CONTRIBUTING.md) — how to propose and prepare changes
- [CHANGELOG.md](./CHANGELOG.md) — repository history and notable changes
- [SECURITY.md](./SECURITY.md) — how to report security concerns
- [AGENTS.md](./AGENTS.md) — operating notes for AI agents working in this repository

## Original project

This project is a fork of the following PCB business card project:

- [Raziz1](https://github.com/Raziz1)
- [PCB Business Card](https://github.com/Raziz1/PCB_Business_Card)

bye.
