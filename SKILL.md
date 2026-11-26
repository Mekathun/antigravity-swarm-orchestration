---
name: swarm-orchestration
description: >-
  Cost-aware Swarm orchestration playbook: topology selection, workspace
  isolation, Batch-vs-Pure role/model tiering, scout-ops dirty-work batching,
  Runner/Judge split, and context hygiene. Load when coordinating an active
  /swarm session or planning multi-agent swarm roles and budgets. Only invoke
  swarm tools inside an active /swarm session or when the user explicitly
  requests one.
---

# Swarm Orchestration Playbook

Keep the **coordinator thin**, separate **batched mechanical/dirty work** from **pure decision contexts**, match each role to the lowest model tier that clears its quality bar, and cap context growth by killing and recreating workers at wave and verification boundaries.

Only call `swarm` tools inside an active `/swarm` session (or when the user explicitly requests a swarm).

## 1. Select Topology by Task Scale

Choose the smallest topology the task needs; avoid spawning unused roles.

| Topology | When to use | Active roles | Skip |
| :--- | :--- | :--- | :--- |
| **Light / Research** | Codebase survey, audit, doc review, or short (< 3 min) single/two-worker edits | Coordinator + `scout-ops` and/or 1–2 Workers + optional Fresh Judge | Architect, Runner, Monitor |
| **Standard Build-Verify** | Multi-file feature or bugfix needing compile, tests, or UI checks | Coordinator + optional `scout-ops` + 2–3 Builders + `runner` + Fresh Judge (+ `monitor` only if ≥ 2 parallel builders or long E2E runs) | Architect (unless contracts are fuzzy) |
| **Full Milestone** | Multi-module release, cross-layer refactor, or long autonomous push | Coordinator + `scout-ops` → ephemeral `architect` → Wave 1/Wave 2 Builders + `runner` + Fresh Judge + `monitor` (+ optional Surgical Consultant) | — |

**Gate:** Topology chosen and every spawned role maps to a real bottleneck.

## 2. Choose Workspace Mode

Pick workspace isolation before spawning writers:

- **Read-only / `scout-ops` / `architect` / Judge / Monitor:** use `workspace:"inherit"`.
- **Concurrent writers (default):** use `workspace:"share"` (git worktree) so workers edit, build, and test independently without colliding; merge or land each branch before calling `kill`.
- **Fallback to `workspace:"inherit"` for writers** when worktrees are unusable or too heavy (non-git workspace, Windows `MAX_PATH` failures on deep trees, huge untracked caches, or single-port/shared-lock toolchains). When using `inherit` for concurrent writers, enforce three rules:
  1. **Disjoint ownership:** every file has exactly one owning worker.
  2. **Single-owner hotspot files:** shared registries, route tables, barrel exports, dependency manifests, and shared i18n files belong to one designated owner; other workers post exact patch snippets in their completion update for the owner to merge.
  3. **Serialized shared locks:** forbid builders from running shared build/test daemons concurrently (e.g., Gradle, Cargo target locks, single test DB/port); centralize builds and tests in `runner`.

**Gate:** Every writer has either an isolated `share` workspace or a written disjoint file list plus a single owner for shared hotspots.

## 3. Assign Roles, Batch-vs-Pure Discipline, and Model Tiers

Verify live model availability with `swarm(action:"models")` inside the active swarm before spawning, then assign roles using the **Batch vs. Pure** discipline.

### Quota-Pool Rules (Default Environment)

- **Gemini family** (`Neon`, `Hydrogen`, `Argon`, `Carbon`, `Flash`): shares one rolling ~5h pool. Switching models inside Gemini does not isolate quota; save budget by **tier-matching** (`Low` for dirty recon and patrol, `Medium`/`High` for execution, `Neon High` / `Hydrogen XHigh` for pure judgment) and **cutting long contexts** (eliminating quadratic prefix growth).
- **Claude (`Opus 5.5` / `Sonnet 5.5`) and `GPT-OSS 120B`**: separate ~7d weekly pool with fast burn. Restrict strictly to 1–3 turn **surgical consultations**; keep iterative debugging, raw log reading, and long loops off this pool.

### Role-to-Model Table

| Role | Default model (fallback) | Context mode (Batch vs. Pure) | Scope, turn cap & lifecycle |
| :--- | :--- | :--- | :--- |
| **Coordinator** | `Gemini 4 Neon (High)` | Thin dispatch window | Interacts with user, gates phases, posts briefs, synthesizes outcomes; delegates reading, coding, builds, and docs |
| **`scout-ops`** *(Dirty-work batcher)* | `Gemini 4 Hydrogen (Low)` | **Batch & `kill`** | Absorbs noisy inputs in one cheap session: scans big logs for last 30–50 error lines, runs `rg` for line numbers, checks doc/directory state, validates JSON/hashes. Outputs a ~25-line distilled brief to upstream models, then **`kill`** immediately. Keeps `Neon`/`XHigh` off raw logs |
| **`architect`** *(Pure planner)* | `Gemini 4 Neon (High)` (`Hydrogen XHigh`) | **Strictly pure & `kill`** | **10–18 turns**: consumes only `scout-ops` distilled findings + frozen specs + targeted code slices → writes frozen contract & disjoint task cards to disk → **`kill` immediately** before builders start |
| **`coder-1..N` / Builders** | `Gemini 4 Hydrogen (High)` | **Pure per file-pack & wave** | Disjoint file packs capped at **40–55 turns** per worker. Split large cross-layer features into waves (e.g., Wave 1 backend/core → **`kill`** → Wave 2 frontend/UI) so prior domain context does not bleed into the next layer |
| **`runner` / `test-runner`** *(Mechanical batcher)* | `Gemini 4 Hydrogen (High)` (or `Medium`) | **Batch & reuse (per milestone)** | Handles one milestone's full mechanical pipeline in **one** session (**≤ 40–55 turns**, keeping tail-only logs): compile gate → full build → E2E/test scripts → fresh screenshots → post-PASS release, doc updates, lint/validation checks, and local commit. Avoid splitting into 4 tiny sessions; reset only if debug retries push it past ~60 turns |
| **`judge` / `judge-verifier`** *(Pure decider)* | `Gemini 4 Neon (High)` (`Hydrogen XHigh`) | **Strictly pure & `kill` per round** | **3–8 turns**: reads ONLY `git diff` summary + `runner`'s last 30–50 error lines + fresh screenshots/artifacts → renders binary `PASS`/`FAIL` verdict → **`kill` immediately**. On re-test, always spawn a fresh `judge-r2` |
| **`monitor`** *(On-demand patrol)* | `Gemini 4 Hydrogen (Low)` | **On-demand, reset on boundary** | **Skip** for single-worker or short (< 3 min) tasks. Spawn only when **≥ 2 parallel builders** or a long-running build/E2E run is active. **`kill` immediately** on pause or milestone closeout; recreate fresh for the next milestone |
| **Surgical Consultant** *(Optional)* | `Claude Opus 5.5 (High)` | **Strictly pure, 1–3 turns** | High-leverage UI/UX critique, hard architectural trade-offs, or second opinions using curated screenshots/excerpts only (never bulk source dumps); **`kill`** once answered |

When drafting role briefs or diagnosing cost anti-patterns, read [`references/role-briefs.md`](references/role-briefs.md).

**Gate:** Every worker uses the lowest tier that fits its role, raw logs stay quarantined inside `scout-ops`/`runner`, and no long-loop worker sits on the weekly cross-pool tier.

## 4. Execute with Context Hygiene

Enforce six operational invariants while the swarm runs:

1. **Thin coordinator:** Keep the user-facing thread free of bulk file reads, raw logs, and build output.
2. **Quarantine dirty data in `scout-ops`:** Whenever an upstream frontier model (`coordinator`, `architect`, `judge`) needs facts from large logs, directory sweeps, or multiple config/JSON checks, batch those lookups into one `Hydrogen Low` `scout-ops` session that returns ~25 lines of verified signal and is killed right after.
3. **Contract before fan-out & wave purity:** Require `architect` to persist contracts and disjoint task cards, then `kill` it before starting builders. For multi-layer changes, run Wave 1 builders, `kill` them on completion, and spawn fresh Wave 2 builders so unrelated context stays isolated.
4. **Runner/Judge split:** Keep mechanical execution batched in `runner` (≤ 40–55 turns, tail-only logs) and pass only compact evidence (exit code, last 30–50 error lines, fresh artifacts) to `judge`.
5. **Fresh Judge per round:** On any `FAIL` → fix → re-test cycle, **`kill` the previous judge** and spawn a clean `judge-r2` (`judge-r3`, etc.) to eliminate quadratic prefix growth and anchoring on stale failures.
6. **Bounded turns & gated `monitor`:** Cap builders and runners around 40–55 turns (handoff note + `kill` + fresh worker if scope exceeds ~60 turns). Only run `monitor` during ≥ 2 parallel builders or long-running test runs, and `kill` it as soon as the swarm pauses or wraps a milestone.

## 5. Close Out Cleanly

At each milestone or swarm completion:

1. **Land work before killing:** Merge or verify all `workspace:"share"` worker branches into the target working copy before calling `kill` (killing deletes `share` and `branch` workspaces).
2. **Batch mechanical closeout in `runner`:** If `runner` is under ~55–60 turns, let it finish release/docs/validation/local commit in the same session; otherwise spawn one clean short-lived closeout runner.
3. **Terminate ephemeral roles and patrol:** `kill` finished scouts, architects, builders, judges, consultants, and `monitor`.
4. **Report concisely:** Summarize user-visible outcomes, verification status, and any remaining risks in the coordinator thread.
