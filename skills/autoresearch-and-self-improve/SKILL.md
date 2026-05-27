---
name: autoresearch-and-self-improve
description: "Run an autoresearch + self-improvement loop for iterating RL experiments and infra. Frames hypotheses, parallelizes literature / codebase / experiment / trend probes, and feeds outcomes back into reflection logs, failure preflights, a capability ledger, and playbook updates. TRIGGER when: the user is iterating an RL training pipeline, doing ablations, optimizing infra (rollout / training / serving), surveying SOTA, or asks to \"learn from\" past runs / failures / retros. DO NOT TRIGGER for: one-shot factual questions, simple bug fixes with a clear cause, or tasks where the user has already specified the exact change to make. DEPENDS ON: delegate-and-remember (use its delegation + memory rules — do not duplicate them)."
---

# Autoresearch + Self-Improvement Loop

This skill runs **on top of `delegate-and-remember`**. That skill defines *how* to delegate to subagents and *where* short-/long-term memory lives. This one defines *what to research*, *how to close the loop*, and *how to make the next iteration smarter than the last*.

Primary use case: iterating the current RL project — experiment design, training/rollout/serving infra optimization, debugging long-horizon training runs.

---

## 1. The loop

```
FRAME → RECON → SYNTHESIZE → EXECUTE → RETRO → PERSIST
   ↑                                              │
   └──────────────────────────────────────────────┘
```

Every cycle produces (a) a concrete next action and (b) at least one durable artifact (memory line, preflight, capability update). If a cycle produces neither, you ran a tourist loop — stop and re-frame.

### FRAME — turn the goal into a falsifiable hypothesis

Required output before any tool call:

- **Hypothesis**: "Changing X should move metric Y by Δ because mechanism Z."
- **Success criterion**: a number or a binary check that settles it.
- **Failure criterion**: what observation would kill the hypothesis (don't skip — without this, you'll explain away null results).
- **Budget**: max number of recon delegations (default 3) and max wall-time for the experiment.

If you can't write all four, the question isn't research-ready. Push back to the user or shrink the scope.

### RECON — parallel probes, not serial reading

Pick from four probe types. Run in parallel via the `delegate-and-remember` rules (one `Agent`/`codex` call per probe, single message, structured return demanded):

| Probe | Purpose | Subagent | Return shape |
|---|---|---|---|
| **Literature / web** | What does prior work / SOTA say? | `Agent` general-purpose with web tools, or external `codex` w/ search | 3–5 claims with citations + one-line "delta vs our setup" |
| **Codebase** | How is it implemented here / in similar repos? | `Agent` Explore | files + symbols + the 1–2 lines that actually decide the behavior |
| **Experimental** | Run a small ablation / micro-benchmark | `codex` CLI in a sandbox, or `Agent` general-purpose w/ `Bash` | command, raw metric, delta vs baseline |
| **Trend** | Has anything changed since last cycle? | `Agent` general-purpose, scoped to date range | diff against `./research/<topic>.md` last entry |

Hard rules:

- Each probe gets its own success criterion in the brief.
- Probes are **independent**. If probe B needs probe A's result, that's two cycles, not one.
- Cap recon at the budget. If you're tempted to add a 4th probe, you usually need to FRAME smaller instead.

### SYNTHESIZE — collapse into a decision, not a digest

Output exactly:

1. **Findings** (≤5 bullets, each tied to a probe).
2. **What changed in my belief** (1–2 lines). If nothing changed, the recon was wasted — flag it.
3. **Next action**: one of `RUN_EXPERIMENT`, `CHANGE_HYPOTHESIS`, `ESCALATE_TO_USER`, `ABANDON`.
4. **Open questions** that the next cycle should pick up.

Resist the urge to write a survey. The artifact is a decision.

### EXECUTE — the smallest experiment that settles it

- Smallest reversible change that would distinguish hypothesis-true from hypothesis-false.
- Pin a baseline first. No baseline → no signal.
- Log: command, commit / config hash, raw metric, wall-time, surprises.
- For long runs: launch in background (per `delegate-and-remember`), continue planning, don't poll.

### RETRO — structured, not vibes

After every EXECUTE (success or failure), append one entry to `./research/retros.md`. Format:

```markdown
## YYYY-MM-DD <topic-slug>
- Hypothesis: ...
- Result: <metric / pass-fail>
- Expected vs actual: ...
- Surprise: <what you didn't predict>  (skip if none)
- Lesson: <a rule of thumb that survives this experiment>
- Playbook update: <which file got edited, or "none">
```

Banned phrases in retros: "be more careful", "pay more attention", "remember to". These don't change behavior. Replace with a concrete preflight check or a memory line.

### PERSIST — update the right artifact

Decide by content type (see §2). One of:

- **Project fact / convention** → `./memory.md` (per `delegate-and-remember`).
- **Research thread state** → `./research/<topic>.md`.
- **Reusable failure pattern** → `./research/failures.md` (with preflight).
- **Capability change** → `./research/capability.md`.
- **Recurring lesson** (≥2 cycles) → promote into this skill or `./memory.md`. Don't promote after a single sighting.

---

## 2. File layout (project root)

```
./memory.md                    # stable project facts (owned by delegate-and-remember)
./research/
  INDEX.md                     # one line per active thread: slug, status, last cycle date, next action
  <topic>.md                   # per-thread log: hypotheses tried, results, current belief
  retros.md                    # append-mostly reflection log (newest at bottom)
  failures.md                  # known failure patterns + preflight checks
  capability.md                # CAN / CANNOT / UNSURE ledger
```

Create the `research/` directory the first time you run a cycle. Do not create empty files preemptively.

### `INDEX.md` shape

```markdown
# Research index
| slug | status | last cycle | next action |
|---|---|---|---|
| rollout-throttle | active | 2026-05-20 | run baseline w/ async-level=2 |
| qwen3-mtp | paused | 2026-05-12 | wait on upstream patch |
| ...
```

Statuses: `active`, `paused`, `done`, `abandoned`. Anything not touched in 30 days → re-evaluate or move to `done`/`abandoned`. A `done` thread keeps its file but is dropped from the active table.

### `<topic>.md` shape

```markdown
# <topic-slug>

## Current belief
<1–3 lines: best guess + confidence>

## Open questions
- ...

## Cycles
### YYYY-MM-DD cycle N
- Hypothesis: ...
- Recon: <links to probe results / commits>
- Result: ...
- Decision: ...
```

Edit `Current belief` in place each cycle. Never let it drift behind the latest result.

### `failures.md` shape

```markdown
## <pattern-name>
- Symptom: <what you observe>
- Root cause: <why>
- Preflight: <concrete check to run BEFORE retrying the action that triggered it>
- Seen: YYYY-MM-DD ×N
```

When you hit a failure, **before** retrying: search `failures.md` for the symptom, run the preflight, then retry. If you skip the preflight, the entry isn't earning its keep — delete it or fix it.

### `capability.md` shape

```markdown
## CAN
- Launch slime training w/ a topology.yaml end-to-end (verified 2026-05-20)
- ...

## CANNOT
- Modify Megatron tensor-parallel schedule (no test harness here)
- ...

## UNSURE
- Whether SGLang TITO patch is needed on 0.5.10 — last checked 2026-05-12
- ...
```

UNSURE items are the **research backlog**. They feed FRAME. When a CAN turns false (you tried, it broke), demote it to UNSURE same turn.

---

## 3. Self-improvement triggers

Promote a one-off observation into a durable artifact only when the bar is met:

| Signal | Action |
|---|---|
| Same lesson appears in retros 2+ times | Promote into `./memory.md` or this skill (edit it) |
| A failure recurs without a preflight | Add to `failures.md` immediately |
| You delegated something and got back garbage 2+ times | Update brief template — record the working brief shape in `./memory.md` under a `## Subagent briefs` section |
| You discover a new CAN / a CAN you thought you had is broken | Update `capability.md` same turn |
| A research thread is `active` but produced no decisions for 2 cycles | Re-FRAME or move to `paused` / `abandoned` |

Anti-promotions (do **not** edit the skill / memory for these):

- Single anecdote ("this one time…").
- Vibes-based "I should plan more". Plans are a process, not a memory.
- Re-stating something already in `CLAUDE.md` or `delegate-and-remember`.

---

## 4. RL / infra-specific defaults

When the topic is RL training, rollout, or serving optimization, lean on these defaults inside FRAME / RECON:

- **Always pin a baseline run** before optimization claims. Speedup-vs-nothing is a common self-deception.
- **Separate signal from variance**: if a metric jitters more than the claimed delta, you need ≥3 seeds or ≥3 runs before believing it.
- **Single-variable rule**: change one knob per experiment. If the user wants to change two, that's two cycles, even if it's slower.
- **Prefer micro-benchmarks** for infra (rollout throughput, weight-update latency, KV-cache hit rate) over end-to-end RL curves — much faster signal-to-cost.
- **Hardware/topology matters**: in retro, record the GPU count + parallelism config. A lesson from 8×H100 may not transfer to 1×B200.
- **Trend probes are cheap insurance**: SGLang/Megatron/Slime move fast. Before a multi-day run, do a 5-minute trend probe on the relevant subsystem.

---

## 5. Decision flow

1. User describes a goal that smells like research (ablation, optimization, "why is X slow", "should we use Y").
2. **FRAME** — write hypothesis + success/failure + budget. Show the user, get a thumbs up if scope is unclear.
3. Skim `./research/INDEX.md`, `./research/failures.md`, `./research/capability.md` — has past you already settled this?
4. **RECON** — fire parallel probes. Use `delegate-and-remember` delegation rules.
5. **SYNTHESIZE** — collapse to a decision. If `ABANDON`, write *why* into the topic file and move on.
6. **EXECUTE** — smallest experiment. Long runs go to background.
7. **RETRO** — append to `retros.md`. No vibes-talk.
8. **PERSIST** — update INDEX, topic file, capability/failures as needed. Promote only when bar is met.
9. Report to user: hypothesis, result, decision, next cycle's action. Skip the play-by-play.

---

## 6. Anti-patterns

- **Reading-without-deciding**: 30 minutes of recon, no SYNTHESIZE artifact. Tourist loop.
- **Survey-as-output**: writing a 2-page summary instead of a 3-bullet decision.
- **Retro-as-diary**: "today I worked on…". A retro that doesn't change future behavior is noise.
- **Memory bloat**: every observation gets a line in `./memory.md`. The bar is "useful next session AND non-trivial."
- **Skill self-edit on every retro**: this is overfitting. Promote a lesson into the skill only after 2+ recurrences.
- **Silent CAN→CANNOT drift**: you used to be able to do X, now you can't, but the ledger still says CAN. Demote on failure, same turn.
- **Hypothesis laundering**: rewriting the hypothesis after seeing the result so it "matches". Treat the original FRAME as immutable for the cycle; if it was wrong, that's the lesson.

---

## 7. Pre-cycle checklist

- [ ] Hypothesis, success, failure, budget all written down?
- [ ] Checked `INDEX.md` / `failures.md` / `capability.md` for prior art?
- [ ] Recon probes parallelized and individually scoped?
- [ ] Baseline pinned before any "improvement" claim?
- [ ] At the end, will this cycle leave behind ≥1 durable artifact?

If you can't tick all five, don't start the cycle — fix the gap first.
