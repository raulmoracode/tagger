# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and version
numbers follow [Semantic Versioning](https://semver.org/) once tagged releases exist.

> **Release status:** this repository currently has no Git tags and no GitHub Releases.
> The sections below record repository snapshots from commit history; they are not
> published release artifacts.

## [Unreleased]

### Added

- Documentation set: richer `README.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`,
  `SECURITY.md`, `CHANGELOG.md` and `AGENTS.md`.
- Project OpenCode configuration in `.opencode/opencode.json` loading the shared
  `@raulmoracode/opencode-*` plugins and the `https://skills.raulmoracode.com` skills
  catalog (PR #2, commit `cd3544d`, 2026-12-24).

## Repository snapshot — `tagger v1` (2026-08-11, commit `6e45f6d`, untagged)

### Added

- KiCad 10 project for the wearable NFC badge: `tagger.kicad_pro`, `tagger.kicad_sch`
  and `tagger.kicad_pcb`.
- NFC hardware design based on the NXP `NT3H1101W0FTTJ` (`U1`), an on-board spiral
  antenna (`COIL_GENERATOR`), `C2` 2 pF tuning capacitor, `C1` 220 nF decoupling,
  `R1` 65 Ω and red LED `D1` on a 50.8 mm × 88.9 mm two-layer FR4 board.
- Fabrication Gerber set and `.gbrjob` in `tagger_output_files/`.
- Interactive HTML BOM in `tagger_bom/tbom.html`, render in `tagger_images/tagger.png`,
  3D IC model in `tagger_3dmodels/NT3H1101W0FTTJ.stp` and backup archive in
  `tagger-backups/tagger V1.zip`.

### Removed

- Upstream simulation assets and Blender renders from the inherited history
  (`Antenna_Simulations/`, `Blender_Render/`, `Images/`, `Output_Files/`,
  `Resource_Documents/` and the standalone ZIP/PCB archives) were removed so the
  `tagger v1` snapshot ships only the KiCad project and generated outputs.

## Inherited upstream history (2024-04-02 – 2025-09-28)

Before `tagger v1`, the repository carried the history of
[Raziz1/PCB_Business_Card](https://github.com/Raziz1/PCB_Business_Card):

- `d404f68` (2024-04-02) — Initial Commit with PCB Business Card KiCad files, LTspice
  equivalent-circuit simulation, MATLAB antenna simulation, Blender renders and images.
- 2024-04 commits — antenna design, tuning capacitor work, LED resistor update, Gerber
  generation, renders, spectrum/network analysis and NFC transmission notes.
- `35dcb6f` (2025-09-28) — Updated EM simulation assets and MATLAB scripts.
