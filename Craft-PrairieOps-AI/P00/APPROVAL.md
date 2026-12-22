# P00 — approval and publication note

## Approval

- **Phase:** P00 — Foundation and walking skeleton
- **Decision:** APPROVED by the owner (**Ayman**) on 2026-12-22, following review of
  `docs/reports/P00_2026-12-22.md` (6/6 acceptance gates PASS, 42/42 tests,
  `verify_phase.py P00` exit 0).
- Together with the approval, the owner established the **mandatory GitHub project
  continuity protocol** (phase branches, evidence upload to this documentation
  repository, merge to `main` only after approval). The protocol is recorded in the
  application repository's `AGENTS.md`.

## Application baseline

- Application repository: https://github.com/mayakilzy/Craft-PrairieOps-AI
- Approved baseline commit on `main`: `75b6247`
  (https://github.com/mayakilzy/Craft-PrairieOps-AI/commit/75b6247)
- Commit history preserved (no force-push, no squash): Initial commit →
  `6c45028` Master Plan import → `d7c3214` P00 walking skeleton →
  `0a90316` P00 docs/state → `35b14d5` lint fix → `9fba092` approval/protocol →
  `75b6247` repository hygiene.

## Evidence in this directory

| File | Content |
|---|---|
| `P00_phase_report.md` | Full phase report (template: PHASE_REPORT.md) with publication record |
| `P00_acceptance_output.txt` | Real acceptance run output (T01–T03, T06) against a live server |
| `P00_verify_output.txt` | Full `verify_phase.py P00` output at publication (6/6 steps, 42/42 tests, exit 0) |
| `screenshots/` | UI evidence at desktop (1280×800) and mobile (375×667) viewports |

## Publication status (honest record)

- **Documentation repository (repo-info):** this directory is published on `main`.
- **Application repository (Craft-PrairieOps-AI):** push attempted with the provided
  fine-grained token; GitHub returned 403 (`Permission to mayakilzy/Craft-PrairieOps-AI.git
  denied to mayakilzy`). The token can read the repository (it is public) but was created
  before this repository existed, so its repository selection does not include it for
  write access. **Fix required from the owner:** edit the token (Settings → Developer
  settings → Fine-grained tokens) and add `Craft-PrairieOps-AI` to its repository access
  with **Contents: Read and write**, or set access to "All repositories". No code change
  is needed — the approved commits (`main` head `75b6247`) will be pushed unchanged the
  moment the token is authorized.

*Prepared by the implementation engineer (GLM, z.ai). No secrets or credentials are
included in any uploaded material.*
