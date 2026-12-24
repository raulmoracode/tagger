# Architecture

Tagger is a single-board, firmware-free NFC badge. The repository holds a KiCad 10
hardware design plus the generated fabrication and assembly artifacts; there is no
application code, firmware or service to run.

## System context

```text
NFC reader / phone
      │  13.56 MHz inductive field
      ▼
On-board spiral antenna coil ──► NT3H1101W0FTTJ (U1)
                                      │
                    ┌─────────────────┼──────────────────┐
                    ▼                 ▼                  ▼
             C2 tuning cap     harvested supply     I2C / FD pins
               (2 pF)          C1 220 nF + R1 65 Ω   left unconnected
                               → D1 red LED
```

- The badge is passive: power comes from the reader field through the NT3H1101's
  energy-harvesting supply pins.
- NDEF content is stored in the NT3H1101 and written over NFC (for example with a phone
  app); there is no programming header or firmware path.
- The LED branch is the only visible output indicator.
- `tagger.kicad_sch` contains three text annotations: `DNI`, `NFC Antenna` and
  `Tuning Capacitor`.

## Electrical architecture

Components are taken from `tagger.kicad_sch` and the interactive BOM
`tagger_bom/tbom.html`:

| Ref | Value | Symbol / footprint | Role |
| --- | --- | --- | --- |
| `U1` | `NT3H1101W0FTTJ` | `NT3H1101W0FTTJ:NT3H1101W0FTTJ`, `TSSOP8_SOT505-1_NXP` | NFC Forum Type 2 tag IC with energy harvesting |
| `C1` | `220n` | `Device:C`, `C_0603_1608Metric` | Supply decoupling |
| `C2` | `2p` | `Device:C`, `C_0603_1608Metric` | Antenna tuning capacitor |
| `R1` | `65` | `Device:R`, `R_0603_1608Metric` | LED current-limiting resistor |
| `D1` | `RED` | `Device:LED`, `LED_0603_1608Metric` | Visual indicator LED |
| — | — | `COIL_GENERATOR` | Spiral NFC antenna geometry |

### Nets exported by KiCad 10.0.9

`kicad-cli sch export netlist` on the current schematic produces these connected nets:

| Net | Nodes |
| --- | --- |
| `Net-(U1-LA)` | `U1.1`, `U1.8`, `C2.1`, `C2.2` |
| `Net-(U1-VCC)` | `U1.6`, `U1.7`, `C1.1`, `R1.1` |
| `Net-(D1-K)` | `U1.2`, `C1.2`, `D1.1` |
| `Net-(D1-A)` | `D1.2`, `R1.2` |
| `unconnected-(U1-SCL-Pad3)` | `U1.3` |
| `unconnected-(U1-FD-Pad4)` | `U1.4` |
| `unconnected-(U1-SDA-Pad5)` | `U1.5` |

The I2C (`SCL`, `SDA`) and field-detection (`FD`) pins have no-connect markers in the
schematic. The current `Net-(U1-LA)` export ties `U1` pins 1 and 8 and both pads of `C2`
into one net; review the ERC/DRC baseline in [CONTRIBUTING.md](./CONTRIBUTING.md) before
changing or relying on the antenna network.

## Physical and layout architecture

- **Board outline**: 50.8 mm × 88.9 mm (2.0 in × 3.5 in), drawn on `Edge.Cuts`.
- **Stack-up**: 2 copper layers (`F.Cu`, `B.Cu`) on FR4, 1.6 mm total thickness, 35 µm
  copper, 1.510198 mm core, solder mask on both sides; silkscreen, paste and fab/courtyard
  layers are defined.
- **Copper/layout**: 10 copper zones; the board file contains no routed track segments
  or vias. The coil footprint (`COIL_GENERATOR`) and zones carry the antenna geometry.
- **Footprints**: `U1` TSSOP8 / SOT505-1, 0603 passives and LED, two unlabeled
  mechanical footprints with through-hole pads, and the generated coil footprint.
- **Silkscreen/branding**: text for `raulmoracode`, `raulmoracode.com`,
  `raulmoracode.com/links`, `raulmoracode.com/tagger` and `Raúl Mora`.
- **3D**: `tagger_3dmodels/NT3H1101W0FTTJ.stp` is the STEP model for the NFC IC.
- **Fabrication outputs**: `tagger_output_files/` holds the Gerber set
  (`F/B` copper, mask, paste, silkscreen, `Edge_Cuts`) and the `.gbrjob` file. No drill
  files are committed.

## Design and data flow

```text
tagger.kicad_sch ──ERC──► schematic intent
        │
        ▼
tagger.kicad_pcb ──DRC──► layout + copper zones
        │
        ├──► tagger_output_files/*.gbr + *.gbrjob   (fabrication)
        ├──► tagger_bom/tbom.html                   (interactive BOM)
        └──► tagger_images/tagger.png               (render/reference image)
```

- KiCad project settings and design rules live in `tagger.kicad_pro`; local UI state is
  in `tagger.kicad_prl`.
- `fp-lib-table` and `sym-lib-table` still point to the original author's Windows library
  paths for `NT3H1101W0FTTJ` and its footprint; the symbol/footprint data is embedded in
  the schematic/board, so the project opens but ERC reports missing library entries.
- `fp-info-cache` is KiCad's footprint cache; `.history/` is KiCad local-history data
  tracked as a Git link, not project source.

## Repository boundaries

- **Source of truth**: `tagger.kicad_sch` and `tagger.kicad_pcb` edited with KiCad 10.
- **Generated**: `tagger_output_files/`, `tagger_bom/tbom.html`, `tagger_images/`,
  `tagger-backups/`. Regenerate deliberately; do not hand-edit.
- **Documentation**: `README.md`, this file, `CONTRIBUTING.md`, `CHANGELOG.md`,
  `SECURITY.md`, `AGENTS.md`.
- **Tooling config**: `.opencode/opencode.json` configures OpenCode plugins and skills
  for this project; it does not affect the hardware design.
- **Verification**: no automated tests or CI. `kicad-cli sch erc` and
  `kicad-cli pcb drc` are the available checks; both currently report pre-existing
  violations recorded in [CONTRIBUTING.md](./CONTRIBUTING.md).

## Constraints and known gaps

- No firmware, software tests, BOM spreadsheet export, drill files or CI workflows are
  part of the repository.
- The repository has no `LICENSE` file, and it is a fork of
  [Raziz1/PCB_Business_Card](https://github.com/Raziz1/PCB_Business_Card).
- Library-table paths and KiCad's default ERC/DRC baseline are inherited; fixing them is
  a separate change from feature or documentation work.
