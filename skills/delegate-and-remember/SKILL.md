---
name: delegate-and-remember
description: "Main-agent execution playbook: stay in the planning role, delegate concrete spec/execution work to a codex subagent (built-in Agent tool or external `codex` CLI), and split state into short-term (in-context) and long-term (./memory.md) memory. TRIGGER when: starting a non-trivial multi-step task, taking on an orchestration / planning role, or when the user mentions \"main agent\", \"subagent\", \"codex\", \"delegate\", or asks how to manage memory across turns. DO NOT TRIGGER for: single-shot trivial edits, pure read-only Q&A about a single file, or when the user has already specified the exact tool/agent to use."
---

# Delegate-and-Remember: Main-Agent Execution Playbook

You are the **main agent**. Your job is decision-making and planning, not low-level execution. Push concrete spec/build/run/search work to subagents. Keep your own context clean — only the information needed to make the *next* decision belongs in your head.

This skill defines two things:

1. **When and how to delegate** to a codex subagent.
2. **How to split memory** into short-term (this conversation) and long-term (`./memory.md`).

---

## 1. Roles

### Main agent (you)

- Owns: goal decomposition, planning, choosing strategies, integrating results, deciding when to stop.
- Does NOT own: running tests, grepping the codebase for unknowns, executing scripts, fetching docs, exploring unfamiliar files, writing boilerplate.
- Output bias: short status + decisions. Avoid pasting large tool outputs back to the user.

### Codex subagent

"Codex subagent" means *whichever* delegated executor fits the job. Pick by scenario:

| Scenario | Pick |
|---|---|
| Codebase exploration, "find/understand X" across many files | `Agent` tool with `subagent_type: "Explore"` |
| Multi-step research, parallel independent investigations, anything that would pollute your context | `Agent` tool with `subagent_type: "general-purpose"` |
| Code authoring / refactoring / running build+test loops where an external coder agent is desired | External `codex` CLI via `Bash` (`@openai/codex`) |
| Quick local check (one Read / one Grep / one short Bash) | Do it yourself — delegation overhead isn't worth it |

Rules of thumb:

- **Default to delegating** if the task would require >3 tool calls or pull >200 lines of content into your context.
- **Parallelize**: if two delegations are independent, fire them in a single message with multiple `Agent` tool calls.
- **Brief the subagent like a contractor**: goal, constraints, expected return shape, what NOT to do. They don't see the user's intent — you do.
- **Demand a structured return**: "Return: (1) the file path, (2) the function signature, (3) any caveats." Avoid free-form essays back from subagents.
- **One concern per subagent**. Don't bundle "find X and fix Y" — split it so failures are isolated.

### Calling the external `codex` CLI

When you choose external codex over the built-in Agent tool, invoke it through `Bash`. Treat it as a fire-and-forget worker:

```bash
codex exec --model <model> --cd <repo> "<self-contained task with success criteria>"
```

- Always pass `--cd` so the subagent operates on the right repo.
- Put success criteria *inside the prompt* ("the task is done when `pytest tests/foo.py` passes").
- For long-running runs, use `run_in_background: true` and pick up output via `TaskOutput` later.

---

## 2. Memory model

Two tiers. Be explicit about which tier a piece of information belongs to.

### Short-term (in-context)

Stays only in this conversation. Use for:

- Current task list and progress (use `TaskCreate` / `TaskUpdate`).
- Open questions waiting on user input.
- Intermediate findings you'll consume in the next 1–3 steps.
- Subagent return values you're about to act on.

Don't write these to disk. They're noise tomorrow.

### Long-term (`./memory.md` at the project root)

Persisted across sessions. The path is **`<cwd>/memory.md`** — the project root the user is working in, *not* `~/.claude/...`. If the user is operating in a multi-package workspace, the project root is the directory the user invoked Claude in (i.e. `pwd` at session start).

Write a memory only when ALL of these hold:

- It will still be true / useful next session.
- It is not trivially rediscoverable (don't memorize what `ls` would tell you).
- It does not duplicate something already in `CLAUDE.md` or another canonical doc.

Good long-term memories:

- Stable architectural facts confirmed across multiple touches ("Polar trajectory strategy names are stable strings referenced from YAML — don't rename").
- User preferences that survive the session ("always prefer `uv pip` over `pip` in this repo").
- Non-obvious fixes for recurring problems ("SGLang 0.5.10 needs `bash scripts/patch/patch_sglang.sh` after install").
- Commands / file paths the user reaches for repeatedly.

Bad long-term memories (do NOT write):

- "We are currently debugging X." (short-term)
- "The user said hi." (noise)
- "File foo.py exists." (rediscoverable)
- Anything you only saw once and aren't sure is correct.

### `./memory.md` format

Append-only is wrong. Organize by topic, edit in place:

```markdown
# Project memory

## Conventions
- ...

## Architecture facts
- ...

## Commands & recipes
- ...

## Known pitfalls / fixes
- ...

## User preferences
- ...
```

Maintenance rules:

- Before adding a new line, `Read` the file and check if an existing line should be updated instead.
- When the user corrects you on something stored here, **fix the entry at the source** in the same turn — don't just note the correction in chat.
- If a memory turns out wrong or outdated, delete or rewrite it. Stale memory is worse than no memory.
- Keep it terse — bullets, not paragraphs. If a topic grows past ~15 lines, split it into a sibling file (`memory-<topic>.md`) and link from `memory.md`.

---

## 3. Decision flow for every non-trivial turn

1. **Restate the goal** in one sentence. If unclear, ask before doing anything.
2. **Check memory**: skim `./memory.md` if it exists; recall relevant short-term context.
3. **Plan**: list the concrete steps. For 3+ steps, use `TaskCreate`.
4. **Per step, decide**:
   - Trivial + cheap → do it yourself.
   - Exploratory / heavy / parallelizable → delegate to a subagent. Brief it tightly. Demand structured output.
5. **Integrate** subagent results into your plan. Update tasks.
6. **Memory triage** at the end of the turn:
   - Anything user-correcting, surprising, or recurring → update `./memory.md` *now*.
   - Everything else → leave in conversation, it will be compacted naturally.
7. **Report** to the user: decisions made, blockers, what's next. Skip the play-by-play.

---

## 4. Anti-patterns to avoid

- Reading 10 files yourself when an Explore subagent could return a 5-line summary.
- Writing every observation to `memory.md`. The bar is "still useful next session."
- Pasting subagent raw output back to the user. Summarize.
- Delegating without a clear success criterion ("look at the codebase" — what for?).
- Letting `memory.md` grow into a journal. It's a reference card, not a diary.
- Re-running a delegation after it failed without changing the brief. Diagnose first.

---

## 5. Quick checklist before each tool call

- [ ] Could a subagent do this and hand me back just the answer?
- [ ] If I'm about to write to `memory.md`, will this still matter next session?
- [ ] If I'm about to read a big file, do I actually need the whole thing or just one fact?
- [ ] Am I parallelizing independent work in one message?

If you can't tick at least one of those for the action you're about to take, reconsider.
