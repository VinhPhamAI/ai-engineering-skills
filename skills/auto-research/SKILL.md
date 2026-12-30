---
name: auto-research
description: Autonomous bottleneck-driven AI research loop. Given a research direction, the agent grounds the problem and data mechanism, quantifies errors, isolates the primary bottleneck, coordinates subagents to propose solutions, runs controlled offline evaluations with delta error analysis, and repeats on the next largest bottleneck until stop criteria are met.
disable-model-invocation: true
---

# auto-research

Autonomous AI research skill combining a **6-step scientific research methodology** with the disciplined
keep/discard execution loop of [karpathy/autoresearch](https://github.com/karpathy/autoresearch):

1. **Understand the problem** — master the data generation mechanism, task nature, metric, and constraints.
2. **Error analysis** — determine where the system fails and quantify every failure mode.
3. **Identify bottleneck** — locate the component losing information or capping accuracy.
4. **Propose solutions** — dispatch agents to research and rank distinct candidate methods.
5. **Implement & Evaluate** — run controlled offline evaluations and analyse error shifts (new vs fixed errors).
6. **Repeat** — move to the largest remaining bottleneck.

Once invoked:
- the **user gives the direction** (the argument);
- **the agent owns the loop**: it diagnoses bottlenecks, designs experiments, runs offline evals, judges results
  on measured numbers + error deltas, and decides what comes next;
- **the agent does not pause to ask** which hypothesis to try, whether a gain is good enough, or whether to continue.

## 0. Autonomy & Safety Boundaries (already decided — do not ask again)

Invoking this skill **is** approval to run the loop autonomously within these limits:
- **Never ask:**
  - "should I continue?", "is this a good stopping point?", or "which option do you prefer?";
  - any question that can be settled by reading the code/traces or running an offline experiment.
- **When choosing between ideas:** rank them objectively, log the rationale, and execute the top candidate.
- **Only interrupt the user for:**
  - an unrecoverable blocker (missing data/credentials, down external server out of scope, permission denial);
  - a stop criterion being met.
- **Never do these inside the loop** (propose them in the final report instead):
  - `git commit` or `git push`;
  - submit to external leaderboards, or publish/overwrite shared datasets or model weights;
  - modify the official evaluator, ground-truth splits, or top-level project docs (`CLAUDE.md`, `AGENTS.md`, `README.md`, main results trackers);
  - add/upgrade global environment packages unless explicitly in scope;
  - delete anything outside the experiment's own folder, or edit files outside the declared scope (§1).

## 1. Setup & Step 1: Understand the Problem (once, no confirmation round)

1. **Step 1 — Understand the Problem.** Before writing hypotheses or touching code/configs, read the project's
   authoritative docs (`CLAUDE.md`, `AGENTS.md`, `README.md`, rules) and inspect the data + evaluation code:
   - **Data mechanism & distribution**: how inputs, labels, or tasks are constructed/sampled, split boundaries,
     languages/modalities, and expected distribution shift between `dev` and hidden/test sets.
   - **Objective & scoring mechanics**: exact primary metric formula, tie-breakers, edge-case penalties, and
     hard resource budgets (latency, wall time, token/context limits, VRAM/RAM, output format rules).
   - **Control levers**: every component legally modifiable (data/preprocessing, features, prompts/context,
     architecture/fine-tuning, decoding/sampling/hyperparameters, tool use, post-processing).
2. **Name and locate the experiment.** Pick a short kebab-case `<name>` from the direction. Follow the repo's
   experiment directory convention in `CLAUDE.md` / `AGENTS.md` if one exists; otherwise use
   `experiments/<name>/`. If the folder already exists, read `program.md`, `results.tsv`, and `REPORT.md` to
   resume cleanly.
3. **Write `<exp_dir>/program.md`** (the human-editable contract steering the research):
   - **Goal**: the research direction in one sentence.
   - **Problem & Data Model**: concise synthesis from Step 1 (data generation mechanism, constraints, allowed levers).
   - **Evaluation Splits & Anti-Leakage**:
     - *Sanity / Smoke*: fast unit test or small stratified subset (seconds to a few minutes).
     - *Dev / CV*: main offline evaluation set where predictions and traces are inspected for error analysis.
     - *Holdout / Final* (if present): aggregate validation set only — **never inspect individual holdout failures while tuning**.
   - **Primary Metric & Guard Metrics**: exact read-only evaluator command, optimization direction, and guards
     (runtime/latency, token or compute cost, invalid/timeout rate, key slice regressions).
   - **Variance Policy**:
     - *Deterministic* (fixed seeds / deterministic eval): 1 full run, requiring improvement above the benchmark's noise floor.
     - *Stochastic* (training randomness / high eval variance): `k` repeats or `k-fold CV`, judged on `mean ± std`.
   - **Scope**: editable files (isolated copies/configs inside the experiment scope, never mutating production
     originals mid-run) vs read-only files (evaluator, raw datasets, baselines).
   - **Budget & Stop Criteria**: expected wall time per full run, total budget/target metric, or `"until interrupted"`.
4. **Create `<exp_dir>/results.tsv`** (tab-separated ledger, header only):
   ```tsv
   exp	parent	bottleneck	metric	metric_runs	guards	status	wall_min	description
   ```
   - `exp`: `E0`, `E1`, ... | `parent`: ancestor exp | `bottleneck`: short tag of targeted bottleneck (`B1-truncation`, ...)
   - `metric`: aggregate/mean score | `metric_runs`: per-seed/fold values | `guards`: compact `k=v` pairs
   - `status`: `keep`, `discard`, `crash`, or `noisy`
5. **Establish Baseline `E0`.** Run the untouched baseline under the Variance Policy (or reuse an existing run
   only if code, config, split, and evaluator match identically) so raw predictions/traces are ready for Step 2.
6. **Send one brief start notice** stating `program.md`'s goal, primary metric, variance policy, budget, and
   stop criteria. Do not wait for a reply.

## 2. The Bottleneck-Driven Research Loop (Steps 2 → 6)

```text
[2. Error Analysis] ─► [3. Identify Bottleneck] ─► [4. Multi-Agent Proposals & Queue]
        ▲                                                          │
        │        (bottleneck solved or 2-3 tries exhausted)        ▼
[6. Repeat on Next Bottleneck] ◄── keep/discard + Error Delta ◄── [5. Implement & Offline Eval]
```

### Step 2: Error Analysis (Quantify where and how the system fails)
- Inspect raw outputs, execution traces, confusion matrices, and worst-performing slices of the latest `keep`
  run (`E0` initially) on `Dev / CV` (**never** on `Holdout`).
- Separate **systemic/artifact failures** (truncation, format/parsing errors, tool misuse, OOM/timeout) from
  **core capability failures** (reasoning, representation, domain edge cases).
- Write or update a **Quantitative Error Taxonomy** in `REPORT.md`:
  `Failure Mode | Count & Share (%) | Lost Metric / Weight | Root Mechanism & Concrete Example`.

### Step 3: Identify Bottleneck (Find the component capping accuracy)
- Trace information flow end-to-end:
  `Data / Input ─► Representation / Prompt ─► Model / Reasoning ─► Decoding / Tooling ─► Post-processing / Output`.
- Isolate the **primary bottleneck (Pareto #1)**: the specific stage losing critical signal or bounding performance.
- Quantify **headroom**: maximum metric gain achievable if this bottleneck is eliminated without regressions.

### Step 4: Propose Solutions (Multi-agent research & ranked hypotheses)
- When subagent tools are available, fan out focused research agents in parallel on the active bottleneck:
  1. **Trace & Codebase Analyst**: inspect failure traces and pipeline internals around the bottleneck.
  2. **Method Researcher**: investigate algorithmic, modeling, data/prompting, or training methods suited to the
     problem mechanics and resource constraints.
  3. **Skeptic / Critic**: audit proposals for data leakage, split overfitting, hidden compute/latency costs,
     or fragile heuristics.
- Synthesize **2–4 distinct candidate solutions** in `REPORT.md` and rank them into an experiment queue by
  `(Expected Headroom × Confidence) / Complexity`:
  - **KISS first**: prioritize clean, high-leverage, fast-to-verify fixes before heavy architectural or training changes.

### Step 5: Implement & Evaluate (Controlled ablation + new error analysis)
1. **One hypothesis per experiment.** Edit only in-scope files so any metric shift maps cleanly to one change.
2. **Quick smoke check.** Run unit tests and the sanity subset first.
   - Fix trivial syntax/import bugs immediately and re-check.
   - Broken idea or >3 failed fix attempts: log `crash`, revert to parent, advance to the next queued solution.
3. **Freeze snapshot, then run.**
   - Snapshot editable code/config and `env.txt` into `<exp_dir>/snapshots/<exp>/` and evaluate the frozen copy.
   - Run long evaluations in the background without sleep-polling; analyze prior traces or prepare the next
     candidate while waiting (never edit files actively read by a running job).
   - If detaching across sessions, maintain `<exp_dir>/HANDOFF.md` with PIDs, active snapshot, and next step.
4. **Verify integrity & measure independently.**
   - Compute metrics strictly via the read-only evaluator, never from self-reported model logs.
   - Validate run completeness (no silent OOM, crashed worker, overloaded timeout truncation, NaN, or missing
     shard). Delete and re-run corrupted runs — never record hardware/harness glitches as scientific results.
5. **Judge across three gates (`keep` / `discard` / `noisy`):**
   - **Metric & Guard Gate**: primary metric beats parent beyond variance (add repeats if within noise; mark
     `noisy` and discard if still unresolved), and guard metrics stay within budget.
   - **Error Delta Gate**: run a post-eval error breakdown against the parent — verify the targeted failure mode
     actually decreased and quantify any newly introduced failure modes or slice regressions.
   - **Simplicity & Generalization Gate**: equal score with simpler code/config is a `keep`; tiny gain from
     complex, hacky, or dataset-memorizing logic (keying on IDs, specific surface strings, or split quirks) is a `discard`.
6. **Commit state & log.**
   - On `keep`: promote snapshot to current parent. On `discard`/`noisy`: restore working copy from parent snapshot.
   - Append one row to `results.tsv` and record `Hypothesis → Metric → Error Delta → Verdict → Insight` in `REPORT.md`.
   - Remove temporary smoke outputs while preserving referenced full-run summaries/traces.

### Step 6: Repeat (Target the largest remaining bottleneck)
- **Within the current bottleneck**: if substantial headroom remains and distinct candidates from Step 4 are
  untested, run the next candidate — **stop after 2–3 failed approaches on the same bottleneck**, document why
  it resisted, and pivot (avoid endless micro-tuning).
- **Advance to the next bottleneck**: once a bottleneck is resolved or exhausted, return to **Step 2** on the
  latest `keep` parent, recompute the Error Taxonomy, and attack the **new largest bottleneck**.
- **Cross-check generalization**: after major cumulative gains on `Dev`, validate on a secondary split / CV fold
  / `Holdout` (aggregate score only on `Holdout`) when budget permits.
- **Fault handling**: kill hung runs exceeding `1.5×` expected wall time by exact PID (never broad `pkill -f`),
  log `crash`, and continue; restart local dependencies only when in scope, otherwise surface as a blocker.

## 3. When It Stops

When a stop criterion is met or the user interrupts:
1. **Finalize `<exp_dir>/REPORT.md`:**
   - problem & data mechanism summary;
   - bottleneck progression from `E0` to best `keep` (metrics + quantitative error taxonomy before/after);
   - failed hypotheses and what they ruled out;
   - total compute / wall-time cost;
   - largest remaining bottleneck and recommended next research directions.
2. **Leave a clean diff** comparing the best snapshot against the untouched baseline files, ready to port.
   Porting into main source/submissions, committing, or updating project-wide results tables is the user's
   decision — propose it in one line, do not execute it.
3. **Report concisely to the user:** best metric vs `E0`, main bottlenecks solved, number of experiments run,
   key scientific takeaway, and link to `REPORT.md`.
