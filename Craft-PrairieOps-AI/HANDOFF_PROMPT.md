# HANDOFF_PROMPT — Craft PrairieOps AI (session reconstruction)

Last updated: 2026-12-24 (after the P03 approval and merge; P04 started).
This document is secret-free: it contains no credentials, tokens or
private data. Everything needed to continue development reconstructs from
GitHub alone.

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

- P00, P01, P02, P03: APPROVED and merged. `main` = `7fe0cb7` (P03
  approval docs; P03 merge commit `0979753`).
- P03 approval trail: initial `839a8c8` → review-01 corrections
  `c7e971a` (docs `38b4fc0`) → review-02 final corrections `ae8845d`
  (docs `c90992e`, 423 tests) → ChatGPT CONDITIONAL APPROVAL → pre-merge
  maintenance `7c262c8` (authoritative rule version for legacy
  multi-active databases; fail-closed unresolved signal provenance;
  431 tests) → merged `0979753` → approval docs `7fe0cb7`.
- Verification on the maintenance commit AND the merged baseline:
  `python scripts/verify_phase.py P03` → exit 0, 9/9 steps,
  **431 tests passed** (129 unit / 266 integration / 32 UI); acceptance
  P01 35/35 + P02 72/72 + P03 37/37 PASS.
- P04 (harvest constraint planner): in development on branch
  `p04-harvest-optimizer` from `main` (`7fe0cb7`) per
  `master-plan/phases/P04_HARVEST_OPTIMIZER.md` — plan snapshots, greedy
  baseline, improvement engine, independent verifier, replanning, farm
  portal. The planner consumes
  `api.app.modules.signals.eligibility.effective_window_eligibility` as
  its window-readiness contract (never the stored execution_ready flag
  alone).
- Evidence: `Craft-PrairieOps-AI/P03/` (phase + review-01 + review-02 +
  approval directories) in the docs repository.

## Reconstruction steps for a new session

1. Clone both repositories (no credentials needed for reading):
   `git clone https://github.com/mayakilzy/Craft-PrairieOps-AI.git` and
   `git clone https://github.com/mayakilzy/repo-info.git`.
2. Verify references: `git rev-parse main` → `7fe0cb7` (P03 approved:
   merge `0979753` ← maintenance `7c262c8` ← review-02 `ae8845d`/`c90992e`
   ← review-01 `c7e971a`/`38b4fc0`); the active phase branch is
   `p04-harvest-optimizer` (check `git ls-remote` for its current head).
3. `git checkout p04-harvest-optimizer` (create the local branch tracking
   origin; if it does not exist yet, branch it from `main`).
4. Read, in order: `AGENTS.md`, `README.md`, `PROJECT_STATE.md`,
   `PROGRESS.json`, `MODULE_MAP.md`, `master-plan/ROADMAP.md`, the active
   phase file under `master-plan/phases/` (P04_HARVEST_OPTIMIZER.md), the
   latest phase report under `docs/reports/`
   (P03_APPROVAL_2026-12-24.md), and the specs the phase references
   (ENGINES.md §2–3, CONTRACTS.md, QA.md, fixtures/planner_case.json).
5. Set up the environment: `bash scripts/setup.sh` (pinned deps, migrations
   through the current head, demo seed, web build). Python 3.12, Node ≥ 20,
   Playwright Chromium required. If the sandbox was recycled, the git file
   modes may flip — `git config core.fileMode false` (and restore modes
   with `git ls-files --stage`) before ruff checks.
6. Verify the baseline: `python scripts/verify_phase.py P03` → 9/9 steps
   (P04 extends the same verification mechanism once implemented).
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

1. GLM implements P04 (harvest constraint planner) on
   `p04-harvest-optimizer` per the master plan and the B/C/D/E parts of
   the approved instruction; publish phase evidence under
   `Craft-PrairieOps-AI/P04/` and stop at READY_FOR_REVIEW.
2. The P04 planner must consume
   `api.app.modules.signals.eligibility.effective_window_eligibility`
   for window readiness rather than the stored execution_ready boolean.
3. Ayman/ChatGPT review P04 when published (report will be
   `Craft-PrairieOps-AI/P04/P04_report.md`).
4. Separate maintenance follow-up (not a phase blocker): the remaining
   Dependabot alert #1 (moderate) on the application repository.
