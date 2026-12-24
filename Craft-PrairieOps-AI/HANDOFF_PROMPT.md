# HANDOFF_PROMPT — Craft PrairieOps AI (session reconstruction)

Last updated: 2026-12-24 (after P03 review-01 corrections). This document is
secret-free: it contains no credentials, tokens or private data. Everything
needed to continue development reconstructs from GitHub alone.

## Project

Agricultural intelligence platform for Saskatchewan farm, industrial and
regional users (three portals, one shared core). Implementation follows the
preserved Master Plan v1.0 (15 phases P00–P14, one phase at a time, owner
approval gate between phases).

## Team (AgentCraft)

- **Ayman** — Project Owner (approves phases, provides credentials securely
  when pushes are needed).
- **ChatGPT** — Technical Supervisor (independent source reviews; issues
  corrective task lists; approval decisions).
- **GLM** — Development Partner (implementation, verification, evidence,
  publication).

## Repositories

- **Application (authoritative source):**
  https://github.com/mayakilzy/Craft-PrairieOps-AI.git — branch `main` holds
  the approved baseline; each phase develops on its own `pNN-…` branch and
  merges only after owner approval. Never force-push. Never put tokens,
  `.env`, `data/`, `node_modules/`, `web/dist/`, `.secure/` or
  `HANDOFF_PROMPT.md` (local session copies) into commits — `.gitignore`
  already excludes them.
- **Documentation and evidence:**
  https://github.com/mayakilzy/repo-info.git — phase reports, verify and
  acceptance logs and screenshots under `Craft-PrairieOps-AI/<PNN>/`
  (corrective iterations under `<PNN>/review-NN/`), plus mirrors of
  PROGRESS.json / PROJECT_STATE.md for reconstruction.

## Current state (verified 2026-12-24)

- P00, P01, P02: APPROVED and merged. `main` = `ac21c38` (P02 merged at
  `b5b4351`).
- P03 (climate and crop signals, readiness and prediction): implemented on
  branch `p03-signals` (tested commit `839a8c8` → review decision
  **CHANGES REQUIRED BEFORE APPROVAL**, six tasks → all six corrected in
  commit `c7e971a`; report/docs commit `38b4fc0` is the branch head).
  **READY_FOR_REVIEW — awaiting owner re-review.**
- Verification at `c7e971a`: `python scripts/verify_phase.py P03` → exit 0,
  9/9 steps, **398 tests passed** (111 unit / 255 integration / 32 UI);
  acceptance P01 35/35 + P02 72/72 + P03 37/37 PASS.
- Evidence: `Craft-PrairieOps-AI/P03/` (phase) and
  `Craft-PrairieOps-AI/P03/review-01/` (corrective iteration) in the docs
  repository.
- No merge to `main` and no P04 work before approval.

## Reconstruction steps for a new session

1. Clone both repositories (no credentials needed for reading):
   `git clone https://github.com/mayakilzy/Craft-PrairieOps-AI.git` and
   `git clone https://github.com/mayakilzy/repo-info.git`.
2. Verify references: `git rev-parse main` → `ac21c38`;
   `git rev-parse origin/p03-signals` → `38b4fc0` (history:
   `15088bd` → code `c7e971a` → docs `38b4fc0`).
3. `git checkout p03-signals` (create the local branch tracking origin).
4. Read, in order: `AGENTS.md`, `README.md`, `PROJECT_STATE.md`,
   `PROGRESS.json`, `MODULE_MAP.md`, `master-plan/ROADMAP.md`, the active
   phase file under `master-plan/phases/`, the latest phase report under
   `docs/reports/` (P03_REVIEW-01_2026-12-24.md), and the specs the phase
   references.
5. Set up the environment: `bash scripts/setup.sh` (pinned deps, migrations
   through `p03_0007`, demo seed, web build). Python 3.12, Node ≥ 20,
   Playwright Chromium required.
6. Verify the baseline: `python scripts/verify_phase.py P03` → 9/9 steps.
7. When push access is needed, ask Ayman to provide the GitHub token
   through a secure channel; keep it in `.secure/` (gitignored) and use a
   GIT_ASKPASS helper so it never appears in commands, URLs, logs or
   reports. Never print or commit it.

## Working protocol (summary — full text in the app repository AGENTS.md)

- One phase at a time; smallest complete vertical slice; no fake success,
  placeholder analytics or invented evidence; honest SYNTHETIC / PUBLIC /
  CONSENTED / DERIVED labels everywhere.
- Corrections stay on the same phase branch (no history rewrite), rerun the
  full cumulative verification, republish evidence under
  `<PNN>/review-NN/`, then stop at READY_FOR_REVIEW.
- Merge into `main` only after the owner's explicit approval.

## Next actions

1. Ayman/ChatGPT re-review P03 review-01 (report:
   `Craft-PrairieOps-AI/P03/review-01/P03_REVIEW-01_report.md`).
2. If approved → merge `p03-signals` into `main`, record the approval, then
   start P04 (harvest optimizer) from the new baseline.
3. If further corrections are required → same branch, new review-NN pass.
4. Separate maintenance follow-up (not a phase blocker): the remaining
   Dependabot alert #1 (moderate) on the application repository.
