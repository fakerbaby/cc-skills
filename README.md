# cc-skills

A small collection of [Claude Code](https://claude.com/claude-code) skills focused on **agent-as-orchestrator** workflows: delegating execution to subagents, managing memory across sessions, and running tight research / self-improvement loops for iterative engineering work (e.g. RL training & infra optimization).

## Skills

### `delegate-and-remember`

The main-agent execution playbook. The agent stays in the planning role; concrete spec / build / run / search work is pushed to a "codex subagent" — one of:

- `Agent` tool with `subagent_type: "Explore"` (codebase exploration)
- `Agent` tool with `subagent_type: "general-purpose"` (multi-step research, parallel probes)
- External `codex` CLI via `Bash` (heavier code authoring / build-test loops)

State is split into two tiers:

- **Short-term**: stays in the conversation (TaskCreate / intermediate findings / pending subagent returns).
- **Long-term**: `<project-root>/memory.md`, organized by topic (Conventions / Architecture / Commands / Pitfalls / User preferences). The bar for writing is "still useful next session AND non-trivial AND not duplicating CLAUDE.md".

Includes a per-turn decision flow, anti-patterns, and a pre-tool-call checklist.

### `autoresearch-and-self-improve`

Builds on `delegate-and-remember`. Runs an explicit research loop:

```
FRAME → RECON → SYNTHESIZE → EXECUTE → RETRO → PERSIST
```

- **FRAME** demands hypothesis + success + **failure** criteria + budget before any tool call.
- **RECON** parallelizes four probe types — literature, codebase, experimental, trend — each with its own success criterion and structured return.
- **SYNTHESIZE** collapses to a decision (`RUN_EXPERIMENT` / `CHANGE_HYPOTHESIS` / `ESCALATE_TO_USER` / `ABANDON`), not a survey.
- **EXECUTE** is the smallest reversible experiment; baseline pinned first.
- **RETRO** is structured (banned phrases: "be more careful", "remember to" — replace with concrete preflight rules).
- **PERSIST** writes to a research file layout under `<project-root>/research/` (`INDEX.md`, `<topic>.md`, `retros.md`, `failures.md`, `capability.md`).

Promotion rules prevent overfitting — a one-off observation does not edit the skill or memory; promotion requires ≥2 recurrences (or, for failures, an actual preflight that earns its keep).

Includes RL/infra-specific defaults (pin baseline, single-variable rule, micro-benchmark over end-to-end RL curves, log topology in retros, etc.).

## Install

These are plain Markdown skill files. Drop them into the location Claude Code reads skills from:

```bash
git clone https://github.com/fakerbaby/cc-skills.git
mkdir -p ~/.claude/skills
cp -r cc-skills/skills/* ~/.claude/skills/
```

Per-project install (skills scoped to one repo):

```bash
mkdir -p .claude/skills
cp -r /path/to/cc-skills/skills/* .claude/skills/
```

Verify by starting Claude Code and running `/delegate-and-remember` or `/autoresearch-and-self-improve`. The skills will also auto-trigger on matching descriptions (see the `description` field in each `SKILL.md`).

## Layout

```
skills/
  delegate-and-remember/
    SKILL.md
  autoresearch-and-self-improve/
    SKILL.md
```

Each `SKILL.md` is self-contained. Frontmatter (`name`, `description`) drives Claude Code's skill matcher; everything below the `---` is the playbook the agent reads when the skill is invoked.

## Design notes

- **Concise over comprehensive.** Skills are read into context every time they trigger; verbosity has a real token cost. Edit aggressively when something doesn't pull its weight.
- **Anti-patterns are first-class.** Each skill ends with a list of failure modes and a pre-action checklist — these prevent regression more reliably than positive guidance alone.
- **Promotion bars matter.** Both skills set explicit thresholds for moving an observation into durable state, so memory files don't bloat into journals.
- **The two skills compose.** `autoresearch-and-self-improve` deliberately defers to `delegate-and-remember` for delegation rules and short-/long-term memory location, instead of duplicating them.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

Issues and PRs welcome. If you've added a skill in this style — heavy on anti-patterns and promotion bars — happy to take it in.
