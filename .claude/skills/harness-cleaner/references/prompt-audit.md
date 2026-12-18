# Prompt audit

Source: Anthropic, "Rethinking Claude Code best practices", 2026-12-16, part 1 — https://claude.dev/blog/rethinking-claude-code-best-practices/

Newer models follow plain wording closely, so habits written for older models now over-steer. A rule pushed too hard is applied where it was never meant.

## Prune patterns

Flag every line in the audited files that matches a row. The action is the default; a line keeps its place only with a reason in the proposal.

| Pattern | Why it costs | Action |
|---|---|---|
| A description of what the agent can read: folder tours, file lists, the stack, "where to look" | The agent reads the files itself; the copy goes stale | Remove; keep only what the files cannot show (an unreferenced service, the exact test command, the reason behind a choice) |
| Effort words: "think hard", "be thorough", "carefully" | Effort is a setting, not a sentence | Remove |
| Emphasis in caps: IMPORTANT, MUST, NEVER, ALWAYS | The model applies the rule too broadly | Rewrite as a plain sentence |
| A step list where the goal is enough | The model picks good steps once it knows the goal | Replace with the goal and its done-condition; a real procedure moves to a skill |
| A fix for a past mistake | Probably a different model; the mistake may not recur | Send to the stale-rule probe (`.claude/process/fold-in-review.md`) |
| A rule a tool can check: format, size, frontmatter, file layout | A check enforces it on every run; the sentence does not | Move to `check_harness.py` or a hook, then remove the sentence |

## Hard rules

A "never" or "always" in a prompt is still the model's choice. Classify each one:

- **deny** — a permission deny rule in `.claude/settings.json` blocks the tool call before the model or the auto-mode classifier sees it.
- **hook** — a hook script checks the action at a fixed point.
- **check** — `check_harness.py`, a CI job, or a target project's pipeline fails the run.
- **gate** — a reviewer agent or `/verify` checks it. This is still a prompt, so it is not a guarantee.
- **judgment** — the model decides; no mechanism.

Test for a **judgment** or **gate** rule: if the model breaks it once, can you take it back? If not (a leaked secret, lost uncommitted work, a force push, a merge, a cloud resource change), propose a deny rule or a hook. A deny rule applies to every agent and every session; a rule for one agent only stays in that agent's file, labelled as such. Keep one plain sentence in the prompt as well, because auto mode and other runtimes read the prompt, not the settings.

## Optional input

When the installed Claude Code offers `/doctor prompt-audit`, the founder can run it on the current model and paste its proposals. Treat them as leads, checked against this file; the pass does not depend on them.
