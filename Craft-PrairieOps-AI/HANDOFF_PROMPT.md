# HANDOFF_PROMPT — Craft PrairieOps AI (session reconstruction)

Last updated: 2026-12-24 (P04 APPROVED and MERGED; P05 started).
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

- P00–P04: APPROVED and merged. `main` = `61d54f2` (P04 approval docs;
  P04 merge commit `cbe4867`).
- P04 approval trail: initial `106e5b3` → review-01 corrections
  `15f565e` (docs `8ee9bdd`) → CONDITIONAL APPROVAL → pre-merge
  maintenance `0a68853` (docs `206f053`) → merged `cbe4867` (approval
  docs `61d54f2`). Gate 10/10 at the maintenance AND merged commits;
  550 tests; acceptance 52/52 (160/0, 80/80, 160/0).
  Evidence: `Craft-PrairieOps-AI/P04/` (phase, review-01, approval).
- The planner consumes
  `api.app.modules.signals.eligibility.effective_window_eligibility` as
  its window-readiness contract (never the stored execution_ready flag
  alone) and additionally resolves each confirmed window's operation
  rule (operation, crop scope, current-active version).
- Verification at `15f565e`: `python scripts/verify_phase.py P04` →
  **exit 0, 10/10 steps, 530 tests passed** (194 unit / 301 integration /
  35 UI; +46 review-01 regressions); acceptance P01 35/35 + P02 72/72 +
  P03 37/37 + **P04 52/52 PASS** (negative-rate isolated). Reference
  fixture outcomes unchanged: BASELINE 160/0, OUTAGE 80/80 (F1 40 /
  F2 40), CONTRACTOR 160/0.
- Evidence: `Craft-PrairieOps-AI/P04/` (phase report, verify + acceptance
  logs, screenshots) and `Craft-PrairieOps-AI/P04/review-01/` (corrective
  round report, logs, screenshots) in the docs repository.

## Reconstruction steps for a new session

1. Clone both repositories (no credentials needed for reading):
   `git clone https://github.com/mayakilzy/Craft-PrairieOps-AI.git` and
   `git clone https://github.com/mayakilzy/repo-info.git`.
2. Verify references: `git rev-parse main` → `61d54f2` (P04 approved);
   the active phase branch is `p05-economics-decisions` (check
   `git ls-remote` for its current head).
3. `git checkout p05-economics-decisions` (create the local branch
   tracking origin).
4. Read, in order: `AGENTS.md`, `README.md`, `PROJECT_STATE.md`,
   `PROGRESS.json`, `MODULE_MAP.md`, `master-plan/ROADMAP.md`, the active
   phase file under `master-plan/phases/`
   (P04_HARVEST_OPTIMIZER.md), the latest phase reports under
   `docs/reports/` (P04_2026-12-24.md and
   P04_REVIEW-01_2026-12-24.md), and the specs the phase references
   (ENGINES.md §2–3, CONTRACTS.md, QA.md, fixtures/planner_case.json).
5. Set up the environment: `bash scripts/setup.sh` (pinned deps,
   migrations through the current head, demo seed, web build). Python 3.12,
   Node ≥ 20, Playwright Chromium required. If the sandbox was recycled,
   the git file modes may flip — `git config core.fileMode false` (and
   restore modes with `git ls-files --stage`) before ruff checks.
6. Verify the baseline: `python scripts/verify_phase.py P04` → 10/10
   steps, exit 0 (the merged main baseline passes this).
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

1. Complete P05 (economics and decision memory) on
   `p05-economics-decisions` per
   `Craft-PrairieOps-AI/phases/P05_ECONOMICS_DECISIONS.md`: scenario
   branches, Decimal/CAD comparator, versioned approval, decision and
   outcome ledger, scoped events, comparison UI. Stop at
   READY_FOR_REVIEW.
2. Ayman/ChatGPT review of P05 when published (evidence under
   `Craft-PrairieOps-AI/P05/`).
3. Separate maintenance follow-up (not a phase blocker): the remaining
   Dependabot alert #1 (moderate) on the application repository.
