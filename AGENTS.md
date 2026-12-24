# AGENTS.md

Operating notes for AI agents working in this repository.

## What this repository is

Tagger is a KiCad 10 hardware design for a wearable NFC badge based on the NXP
`NT3H1101W0FTTJ`. There is no firmware, application code, test suite, package manifest or
CI pipeline here. Most work is editing KiCad files, generated fabrication artifacts or
Markdown documentation.

## Read before changing anything

- [ARCHITECTURE.md](./ARCHITECTURE.md) — hardware blocks, nets, board stack-up and
  repository boundaries.
- [CONTRIBUTING.md](./CONTRIBUTING.md) — issue → branch → pull request workflow, prefixes,
  labels, KiCad editing rules and the ERC/DRC baseline.
- [SECURITY.md](./SECURITY.md) — private reporting route; never put vulnerability details
  or secrets in a public issue or pull request.
- [CHANGELOG.md](./CHANGELOG.md) — record notable changes under `[Unreleased]`.
- [README.md](./README.md) — user-facing overview and repository layout.

These files are being added by companion documentation pull requests; if one is not on
your branch yet, check the related PR before treating it as missing.

## Commands that exist

Run from the repository root with KiCad 10 (`kicad-cli 10.0.9` was used to verify these):

```sh
# Electrical Rules Check (writes ERC report; add --format json for machine output)
kicad-cli sch erc tagger.kicad_sch

# Design Rules Check
kicad-cli pcb drc tagger.kicad_pcb

# Regenerate fabrication Gerbers (only when the board change is intentional)
kicad-cli pcb export gerbers --output tagger_output_files/ tagger.kicad_pcb
```

There are no scripted builds, tests, linters or CI workflows. Do not claim checks passed
when they were not run.

## Known baseline and traps

- At the current `master` (`6e45f6d` design baseline + OpenCode config), KiCad 10.0.9
  reports **9 ERC violations**, **23 DRC violations** and **1 unconnected item**. The ERC
  output includes missing-library entries because `sym-lib-table` and `fp-lib-table`
  still point to the upstream author's Windows paths; the embedded symbol/footprint data
  still opens the project. Do not present the existing baseline as clean and do not fold
  unrelated baseline cleanup into another change.
- Documentation/ERC/DRC output can contain absolute paths from the original author's
  machine; do not copy them into new docs as instructions.
- `kicad-cli` may print a Fontconfig warning on macOS; that is environment noise unless
  the command exits non-zero or the report shows a new failure.
- Treat generated files in `tagger_output_files/`, `tagger_bom/tbom.html`,
  `tagger_images/`, `tagger-backups/` and `tagger_3dmodels/` as artifacts. Regenerate
  them deliberately rather than hand-editing.
- `.history/` is a Git link to KiCad local-history data, not source. Do not delete or
  rewrite it.
- The repository tracks `.DS_Store`, `fp-info-cache` and `~tagger.kicad_pro.lck` from
  history. Preserve them unless the task explicitly asks to clean them up.
- `.opencode/opencode.json` configures OpenCode plugins/skills for this project; it does
  not affect the hardware design.
- Do not invent component values, pin functions, release versions, licenses, contact
  addresses or response times. Re-read `tagger.kicad_sch`, `tagger.kicad_pcb`, the BOM and
  git history to verify claims.

## Git workflow

Use the repository's catalog workflow for every change that will be committed:

1. Create or reuse an issue titled `<prefix>: <summary>` and apply `type:*` (+ optional
   `area:*`) labels.
2. Branch from updated `master` as `<prefix>/<issue-number>-<slug>` — for example
   `docs/13-add-agents-guidance`.
3. Keep one logical change per branch/commit with the matching Conventional Commit
   prefix.
4. Verify the change and report the real commands/results.
5. Open a PR targeting `master` with an English body, `Closes #N`, real testing evidence
   and risk notes; apply the matching labels.
6. Never merge, approve, delete branches, force-push or change repository settings without
   explicit authorization. Never commit directly to `master`.

Prefixes: `feat`, `fix`, `hotfix`, `bugfix`, `chore`, `refactor`, `docs`, `test`, `style`,
`perf`, `build`, `ci`, `revert`, `release`, `spike`, `experiment`.

When the working tree contains unrelated uncommitted changes (including `.DS_Store`,
`tagger.kicad_pro`, lock files or untracked directories), leave them alone; use an
isolated worktree for your branch instead of switching or cleaning the user's checkout.

## Documentation conventions

- Write repository documents in English.
- Prefer relative links for files in this repository; link external pages only when the
  target is verified.
- Keep docs consistent with the code/board and with each other; update the changelog when
  behavior or workflow changes.
