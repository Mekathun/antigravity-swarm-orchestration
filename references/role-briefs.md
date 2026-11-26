# Role Brief Templates & Cost Anti-Patterns

Consult this reference when writing briefs for a multi-role Swarm or diagnosing runaway token/quota burn.

## Brief Templates

Every brief should name: **owned scope**, **context mode (batch vs. pure)**, **workspace/lock rules**, **required output**, and **done criterion**.

### `scout-ops` (Dirty-Work Batcher, `Hydrogen Low`, Batch & Kill)

> Batch the following read-only reconnaissance checks in one pass:
> 1. `<e.g., scan log file X and extract the last 30–50 lines around the failure>`
> 2. `<e.g., run rg for symbol/pattern Y and return exact file:line matches>`
> 3. `<e.g., inspect directory/doc state or validate JSON/checksums at Z>`
> Return a single distilled brief of **≤ 25 lines** containing only verified facts, exact paths/line numbers, and error tails. Do not paste full files or raw logs. You will be retired immediately after reporting.

### `architect` (Pure Planner, `Neon High` / `Hydrogen XHigh`, 10–18 Turns & Kill)

> Read ONLY the distilled `scout-ops` summary, frozen spec `<path>`, and targeted slices of `<key files>`. Do not scan raw logs or dump unrelated directories.
> In **10–18 turns**, write `<plan/contract file path>` containing:
> 1. Frozen interfaces/data contracts and invariants.
> 2. Disjoint worker task cards (each sized for ≤ 40–55 turns, split into Wave 1 / Wave 2 if cross-layer) with explicit file ownership and a single owner for shared hotspot files.
> 3. Concrete acceptance checks for `runner` and `judge`.
> Do not edit implementation files. Post the file path and a 5-line summary when done; you will be retired immediately after handoff.

### `coder-1..N` / Builder (Pure per File-Pack & Wave, `Hydrogen High`, 40–55 Turns)

> Implement Wave `<W>` task `<task card / scope>` per `<contract path>`.
> - Workspace: `<share | inherit>`. Owned files: `<exact paths>`.
> - For shared hotspot files (`<list>`), do not edit directly—include exact patch snippets in your completion post for `<hotspot owner>`.
> - `<If inherit with shared build lock:>` Do not run `<build command>`; verify statically and hand off to `runner`.
> - Stay within **40–55 turns**; if scope expands past a clean wave boundary, write a short handoff note and stop.
> Done when all owned files match the contract and you post a concise summary of changed files and any patch snippets. Expect to be retired after Wave `<W>` lands so Wave `<W+1>` starts clean.

### `runner` / `test-runner` (Mechanical Batcher, `Hydrogen High` or `Medium`, Reuse per Milestone ≤ 40–55 Turns)

> Own this milestone's mechanical pipeline in one reusable session (target ≤ 40–55 turns total; keep only tail logs):
> 1. Run compile gate → full build → automated/E2E verification scripts (`<commands>`).
> 2. On failure: report exit status, **last 30–50 lines** of each error/traceback, and newly captured screenshots/artifacts at `<path>`. Notify coordinator to spawn a fresh `judge-rN`.
> 3. After `judge` renders `PASS`: complete mechanical closeout (`<release/doc updates, validation/lint checks, local git commit>`) in this same session if still under ~55–60 turns.

### `judge` / `judge-verifier` (Pure Decider, `Neon High` / `Hydrogen XHigh`, 3–8 Turns & Kill)

> Review verification round `<N>` for `<scope>`.
> Read ONLY:
> 1. `git diff --stat` and targeted hunks for `<changed files>`.
> 2. `runner`'s compact error tail (last 30–50 lines) and test summary.
> 3. Fresh screenshots/artifacts at `<paths>`.
> Render a binary verdict (`PASS` or `FAIL`) within **3–8 turns**. On `FAIL`, list exact file/line defects and minimal fix instructions per owner. Do not run full build suites or read full historical logs. You will be retired immediately after your verdict (re-tests use a fresh `judge-r<N+1>`).

### Surgical Consultant (Cross-Pool Frontier, `Claude Opus 5.5`, 1–3 Turns & Kill)

> Review `<concise problem statement + 1–3 screenshots or excerpt>`.
> Do not read the wider codebase. In **1–3 turns**, provide concrete UI/layout or architectural recommendations with explicit trade-offs and measurable acceptance criteria.

### `monitor` (On-Demand Patrol, `Hydrogen Low`)

> Only active while ≥ 2 parallel builders or a long-running build/E2E session are running (never for < 3 min single-worker tasks).
> Run silent stall patrol. Only post when the entire active cohort is stalled or blocked, naming the single member who can unblock progress. Expect to be killed immediately on pause or milestone closeout.

## Proven Cost Anti-Patterns

| Anti-pattern | Why it burns quota | Fix |
| :--- | :--- | :--- |
| **Flagship model reading raw logs or scanning big trees** | Feeds tens of thousands of noisy tokens directly into `Neon High` / `XHigh` | Batch log slicing, `rg` lookups, and JSON/hash checks in a `Hydrogen Low` `scout-ops` session that emits ≤ 25 lines and is killed immediately |
| **Combined runner + judge on frontier model** | 80–100 turns of builds, raw logs, and repeated screenshots on a top-tier model can burn 35–40% of a 5h pool alone | Batch mechanical execution in `runner` (`Hydrogen High/Medium`, ≤ 40–55 turns) + ephemeral `judge-rN` (`Neon High`, 3–8 turns, killed each round) |
| **Fragmenting mechanical closeout across 4 sessions** | Re-paying workspace warmup and build context separately for compile, test, docs, and commit | Reuse one `runner` session across a single milestone's compile → build → E2E → post-PASS closeout (as long as it stays under ~55–60 turns) |
| **Reusing one judge across re-test rounds** | Each round re-sends prior failed logs and screenshots, causing quadratic input growth and anchoring bias | Always `kill` `judge-r1` and spawn clean `judge-r2` |
| **Dragging Wave 1 context into Wave 2** | A monolithic builder carrying 100+ turns across backend and frontend doubles late-turn token cost and muddies attention | Cap builders at 40–55 turns; split large work into Wave 1 → `kill` → Wave 2 |
| **Always-on monitor on short tasks or flagship models** | 90–100+ polling turns on a high tier quietly eat 10%+ of the pool; unnecessary on < 3 min single-worker jobs | Pin `monitor` to `Hydrogen Low`, spawn only for ≥ 2 parallel builders or long E2E runs, and `kill` immediately on pause/closeout |
| **Weekly-pool model in iterative loops** | Reading large logs or running multi-round retries can drain a 7-day quota pool in one session | Cap cross-pool models (`Claude Opus`) to 1–3 turn surgical consultations with curated inputs only |
| **Coordinator doing hands-on legwork** | Bloats the main conversation window and pays frontier pricing on every subsequent user turn | Keep coordinator thin; delegate reading, coding, and builds to workers |
