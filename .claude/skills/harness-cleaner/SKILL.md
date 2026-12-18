---
name: harness-cleaner
description: "Audit and shrink the agent definitions, AGENTS.md and process rules in this repo: size against budget, duplicated rules, contradictions. Use when a size-budget check fails, after adding rules, after a model change, on a weekly or monthly cleanup, or when the user says cleanup, audit, bloat, contradiction or vendor practices."
---

## Harness cleaner

Agent definitions and `AGENTS.md` load in full on every spawn, so each byte costs on every run. This skill finds what to merge or remove. It proposes; the founder approves each change.

### Run

0. **Vendor practices.** Read the sources in `references/vendor-sources.md` published since the last cleaner run (date from `git log -1 --format=%cs -- .claude/scripts/size-budget.json`). Keep only practices that change how agents, skills, rules or automations here should work. For each, verify and map it as `knowledge-adopter` steps 3–4 say (verdict with a fetched URL; covered with `file:line`, gap or conflict). A gap becomes a proposal in step 7 only if it names what it replaces or why it overlaps nothing; prefer a line in a skill's reference file. A conflict where the vendor's current docs win is a fix, not an addition.
1. Run `python3 .claude/scripts/check_harness.py`. Budget breaches print as `exceeds budget`. List the five largest files and their growth since the last budget commit: `git log -p --follow -3 -- .claude/scripts/size-budget.json`.
2. **Duplicates.** For each file in step 1, list rules restated elsewhere. Search `(→ RP-nn)` citations that appear in `AGENTS.md` and in an agent file, and rules in an agent file that `.claude/process/*.md` or a preloaded skill already state. Keep one source of truth; replace the other with a pointer.
3. **Prompt audit.** Read `references/prompt-audit.md`. Flag each line of the step-1 files that matches a prune pattern, with its action.
4. **Hard rules.** List every never/always rule in `AGENTS.md`, the agent files, the process files and the skills. Classify each as deny, hook, check, gate or judgment, as `references/prompt-audit.md` defines them. A gate or judgment rule whose break cannot be undone becomes a proposal for a deny rule or a hook.
5. **Contradictions.** Group the rules by situation (dispatch, review, merge, status, wiki, copy, GitLab). Spawn one fresh `general-purpose` agent per group with the rule texts only. Ask: "List pairs of instructions that cannot both be followed. Quote both." Check each reported pair against the files before you act on it.
6. **Stale rules and fold-ins.** Run the stale-rule probe and read the role evidence in `.claude/process/fold-in-review.md`. Propose at most one batch of insurance rules and at most one role fold-in per run.
7. **Proposals.** Write one line per change: file, rule, action (merge, remove, point, rewrite, enforce), bytes saved. Present them to the founder in the `decision-protocol` format. Apply only approved changes. Vendor proposals go in the same list, marked `vendor`, with their source URL; at most three per run. The run's net bytes must not grow unless a budget raise is approved as below.
8. **Close.** After approved edits, regenerate ports (`.opencode/sync-agents.py`, `.hermes/sync-agents.py`, `.codex/sync-agents.py`), run `check_harness.py --ratchet-budget`, then `check_harness.py` and the unit tests. Commit the lowered budget with the edits.

Done when every file is at or under its budget, every prompt-audit flag and every contradiction pair has a disposition (fixed, or kept with a reason), every hard rule has a class, every vendor practice kept in step 0 has a verdict and an outcome, and the commit carries the lowered `size-budget.json`.

### Raising a budget

A rule that must grow its file raises that file's entry in `.claude/scripts/size-budget.json` by hand. The commit message names the reason and what was considered for removal. `--ratchet-budget` never raises.

### Weekly digest

Run `python3 .claude/scripts/agent_digest.py` once a week, or at the start of a cleaner run. It reads Claude Code's own subagent transcripts, so it costs no tokens and needs no change to any agent. A flag (`!`) names an agent whose volume fell, whose tool errors, steps or duration rose, or whose runs did not finish, against the four weeks before.

A flag is a lead, not a verdict. Open the agent's latest transcripts, find what changed, and check whether a recent edit to its definition or to a shared rule explains it (`git log -p -- .claude/agents/<name>.md`). A drop to zero can mean the agent was not needed that week.

Rules that no run cites cannot be found this way: an obeyed rule is never quoted. Do not guess dead rules.
