# Antigravity Swarm Orchestration

A global Antigravity skill for running cost-aware multi-agent `/swarm` sessions. It selects the smallest working topology, separates batched dirty/mechanical work from pure decision contexts, matches each role to the right model tier and quota pool, splits test execution from pass/fail judgment, and resets contexts before token spend compounds.

[English](README.md) · [简体中文](README.zh-CN.md)

## Why this skill exists

Unstructured swarms burn quota in predictable ways:

- Feeding raw logs or broad directory scans into frontier models (`Neon High` / `XHigh`) wastes expensive context before real reasoning starts.
- A combined runner and verifier on a frontier model accumulates 80 to 100 turns of builds, raw logs, and repeated screenshots, consuming 35% to 40% of a 5-hour quota pool in one cycle.
- Reusing one verifier across re-test rounds resends prior failure logs on every turn and anchors the model on stale errors.
- Dragging a single builder past 100 turns across backend and frontend layers doubles late-turn token cost and degrades focus.
- Leaving a monitor running on short tasks or on a flagship model snowballs across 90 to 100+ polling turns and quietly eats 10%+ of the pool.
- Putting a weekly-pool model (such as Claude Opus) in an iterative debug or log-reading loop can drain a 7-day quota in a single session.
- Letting the coordinator read large files or run builds bloats the main conversation window for every later user turn.

This skill encodes a concrete orchestration protocol built around a **Batch vs. Pure** discipline, scaling down cleanly for light research or two-worker tasks.

## What is included

- [`SKILL.md`](SKILL.md): The core five-step orchestration protocol loaded by the coordinator inside `/swarm` sessions.
- [`references/role-briefs.md`](references/role-briefs.md): Copy-ready brief templates for each role (`scout-ops`, `architect`, `coder`, `runner`, `judge`, `consultant`, `monitor`) and a reference table of cost anti-patterns.

## Core architecture

### 1. Three topologies by task scale

Pick the smallest group that matches the task instead of spawning every role by default.

| Topology | Use case | Active roles |
| :--- | :--- | :--- |
| Light / Research | Codebase survey, audit, doc review, or short (< 3 min) 1 to 2 worker edits | Coordinator, `scout-ops` and/or 1 to 2 workers, optional Fresh Judge |
| Standard Build-Verify | Multi-file feature or bugfix needing compile, tests, or UI checks | Coordinator, optional `scout-ops`, 2 to 3 Builders, `runner`, Fresh Judge (`monitor` only if ≥ 2 parallel builders or long E2E runs) |
| Full Milestone | Multi-module release, cross-layer refactor, or long autonomous push | Coordinator, `scout-ops`, ephemeral `architect`, Wave 1/Wave 2 Builders, `runner`, Fresh Judge, `monitor`, optional Surgical Consultant |

### 2. Workspace isolation decision rule

- Read-only workers (`scout-ops`, `architect`, `judge`, `monitor`) use `workspace:"inherit"`.
- Concurrent writers default to `workspace:"share"` (git worktree) and land their branches before `kill`.
- Fall back to `workspace:"inherit"` for writers only when worktrees fail or are impractical (non-git projects, Windows `MAX_PATH` limits on deep trees, massive untracked caches, or single-port shared locks). Under `inherit`, enforce strict disjoint file ownership, single-owner hotspot files (registries, manifests, shared i18n files), and serialized builds in `runner`.

### 3. Batch vs. Pure role and model tiers

Check live availability with `swarm(action:"models")` before spawning. Default mappings reflect two quota realities: Gemini models share a rolling 5-hour pool (save budget via tier-matching and short contexts), while Claude and GPT-OSS share a faster-burning 7-day pool (restrict to 1 to 3 turn surgical consultations).

| Role | Default model (fallback) | Context mode | Scope, turn cap, and lifecycle |
| :--- | :--- | :--- | :--- |
| Coordinator | `Gemini 4 Neon (High)` | Thin dispatch window | User window only; delegate reading, coding, builds, and docs |
| `scout-ops` | `Gemini 4 Hydrogen (Low)` | Batch & `kill` | Batches dirty recon (last 30 to 50 error lines, `rg` line lookups, doc/dir checks, JSON/hash validation) into a ~25-line distilled brief, then `kill` |
| `architect` | `Gemini 4 Neon (High)` (`Hydrogen XHigh`) | Strictly pure & `kill` | 10 to 18 turns; reads `scout-ops` brief + frozen specs + targeted slices, writes contract and task cards to disk, then `kill` before builders start |
| `coder-1..N` | `Gemini 4 Hydrogen (High)` | Pure per file-pack & wave | Disjoint file packs capped at 40 to 55 turns; split large features into Wave 1 → `kill` → Wave 2 so backend context stays out of frontend |
| `runner` / `test-runner` | `Gemini 4 Hydrogen (High)` (or `Medium`) | Batch & reuse (per milestone) | Runs one milestone's compile gate → full build → E2E/test scripts → fresh screenshots → post-PASS release/docs/checks/commit in one session (≤ 40 to 55 turns, tail-only logs); reset if retries pass ~60 turns |
| `judge` / `judge-verifier` | `Gemini 4 Neon (High)` (`Hydrogen XHigh`) | Strictly pure & `kill` per round | 3 to 8 turns; reads `git diff` summary, `runner` error tail, and fresh screenshots; `kill` after verdict and spawn clean `judge-r2` on re-test |
| `monitor` | `Gemini 4 Hydrogen (Low)` | On-demand patrol | Skip on < 3 min or single-worker jobs; enable only for ≥ 2 parallel builders or long E2E runs; `kill` immediately on pause or closeout |
| Surgical Consultant | `Claude Opus 5.5 (High)` | Strictly pure, 1 to 3 turns | UI/UX critique or hard architectural trade-offs using curated screenshots/excerpts only, then `kill` |

## Installation

### Global install (all workspaces on this machine)

**Windows (PowerShell):**

```powershell
git clone https://github.com/Mekathun/antigravity-swarm-orchestration.git "$HOME\.gemini\config\skills\swarm-orchestration"
```

**macOS / Linux:**

```bash
git clone https://github.com/Mekathun/antigravity-swarm-orchestration.git ~/.gemini/config/skills/swarm-orchestration
```

### Workspace-only install (single project)

```bash
git clone https://github.com/Mekathun/antigravity-swarm-orchestration.git .agents/skills/swarm-orchestration
```

### Updating

```bash
git -C ~/.gemini/config/skills/swarm-orchestration pull
```

Antigravity discovers skills automatically. On your next turn inside a `/swarm` session, or when you ask the agent to plan swarm roles and budgets, it loads `swarm-orchestration` on demand.

## Companion project

Pair this skill with [antigravity-swarm-cost-monitor](https://github.com/Mekathun/antigravity-swarm-cost-monitor) to inspect live per-Swarm and per-Worker token usage, multi-model spend breakdown, context window fill, and Gemini/Claude quota gauges inside Antigravity.

## License

[MIT](LICENSE)
