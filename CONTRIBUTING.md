# Contributing to Tagger

Thanks for taking a look at the badge. This is a personal hardware project, and focused
issues and pull requests are welcome.

## Before you start

- Open an issue first for any bug, documentation gap or hardware change worth discussing.
  Search existing open and closed issues before creating a new one.
- One logical change per issue and pull request. Do not mix unrelated fixes, formatting
  sweeps or dependency bumps.
- Never push directly to `master`. Every change goes through an issue, a branch and a
  pull request.

## Repository workflow

Tagger follows the catalog workflow used by the maintainer's GitHub repositories:

1. **Issue** — title is `<prefix>: <short summary>`.
2. **Branch** — named `<prefix>/<issue-number>-<short-slug>` from an up-to-date `master`,
   for example `docs/12-fix-readme-typo` or `fix/34-antenna-clearance`.
3. **Commit** — Conventional Commit subject with the same prefix as the branch.
4. **Pull request** — targets `master`, links the issue with `Closes #N` and carries the
   labels described below.

### Prefixes

| Prefix | Use for |
| --- | --- |
| `feat` | New functionality or added content |
| `fix` | Fixes for released/current behavior |
| `bugfix` | Fixes for a bug introduced in an unreleased change |
| `hotfix` | Urgent fix for a broken published design |
| `refactor` | Restructuring without intended behavior change |
| `chore` | Maintenance with no functional change |
| `docs` | Documentation only |
| `test` | Adding or modifying tests/checks |
| `style` | Formatting or presentation only |
| `perf` | Measured performance improvement |
| `build` | Build or dependency changes |
| `ci` | CI/CD configuration |
| `revert` | Reverting a previous change |
| `release` | Preparing or publishing a release |
| `spike` | Research/feasibility with an answer as the deliverable |
| `experiment` | Trying a new approach |

Branch names use lowercase letters, digits and hyphens only, carry one prefix, and stay
within 50 characters including the issue number.

### Labels

Pull requests and issues use the repository's `type:*`, `area:*`, `risk:*` and mark
labels:

- exactly one `type:*` label matching the title prefix;
- zero to two `area:*` labels when a surface (API, configuration, security, frontend,
  database, accessibility, observability, dependencies) applies;
- `risk:consequential` or `risk:sensitive` on pull requests only at risk level 2 or 3;
- `breaking-change` or `needs-migration` only when the diff proves it.

Repository state labels (`duplicate`, `invalid`, `wontfix`, `question`, `help wanted`,
`good first issue`) are used for issue lifecycle, not as type labels.

### Pull request expectations

- English title and body.
- Title repeats the branch prefix, for example `docs: add contribution guide`.
- Body covers: summary, motivation (`Closes #N`), implementation, scope, the checks that
  actually ran, and risks/limitations.
- Do not open a pull request on unverified work and do not merge your own pull request
  without maintainer approval.

## Working on the KiCad project

The design targets **KiCad 10.0** (`tagger.kicad_pro`, `tagger.kicad_sch`,
`tagger.kicad_pcb`).

### Local setup

1. Clone the repository and open `tagger.kicad_pro` in KiCad 10.0 or newer.
2. `sym-lib-table` and `fp-lib-table` reference the original author's Windows library
   paths for the `NT3H1101W0FTTJ` part. The symbol and footprint are embedded in the
   design files, so the project opens, but ERC reports missing library entries until
   those tables are remapped locally.
3. The interactive BOM in `tagger_bom/tbom.html` is generated with the Interactive HTML
   BOM plugin from KiCad.

### Making hardware changes

- Edit the schematic and the board together; keep component references, values and
  footprints in sync. Copper pours/zones are part of the design — the board currently
  uses copper zones rather than routed track segments.
- Do not hand-edit files in `tagger_output_files/`. Regenerate the Gerbers with
  `kicad-cli` when a change intentionally affects fabrication, and commit the matching
  Gerber update in the same pull request:

  ```sh
  kicad-cli pcb export gerbers --output tagger_output_files/ tagger.kicad_pcb
  ```

- Regenerate `tagger_bom/tbom.html` when components or values change.
- Update [CHANGELOG.md](./CHANGELOG.md) under `Unreleased` for notable changes.

### Checks you can run

There is no automated test suite and no CI pipeline. Run the checks that apply and paste
the real results in the pull request:

```sh
kicad-cli sch erc tagger.kicad_sch
kicad-cli pcb drc tagger.kicad_pcb
```

**Existing baseline:** with KiCad 10.0.9, `master` already reports 9 ERC violations
(mostly missing library tables and power-pin warnings) and 23 DRC violations plus 1
unconnected item (clearance and shorting violations near the antenna/IC). Pull requests
must report whether they add new violations; do not bundle unrelated cleanup of the
existing baseline into the same change. Say explicitly which checks were not run.

For documentation-only changes, at minimum run `git diff --check` and verify that the
links and file paths you mention exist.

## Documentation style

- Keep claims grounded in the repository: if a component value, command or path is not
  verified, do not state it as fact.
- Write in English in repository documents.
- Relative links are preferred for files in this repository.

## Licensing

This repository currently has no `LICENSE` file. Before reusing the design beyond
personal reference, confirm terms with the maintainer and review the original project's
license.
