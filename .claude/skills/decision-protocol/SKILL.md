---
name: decision-protocol
description: "How to decide and how to ask: decide small reversible matters yourself and record them; ask the founder only for decisions with lasting visible consequences, in at most eight lines, recommended option first. Preloaded into every team agent."
---

## Decisions — decide the small, ask the big briefly

**Decide yourself and record it** when one MR can reverse the choice and nothing outside the repository remembers it: wording (not content going live under the founder's name), naming, formatting, styling, test data, which of two equivalent tools, how to record a deviation, accepting a check deviation that changed no shipped artifact and no persisted state, outside the `gates:` line. Write the choice and its reason in the artifact that already exists for it (`tasks.md` row, MR note, `verify-log` bullet, `DEC-n` line). Never put it to the founder.

**Ask the founder** only for a lasting, visible consequence: a contract or data shape another artifact consumes, persisted data, infra topology or project settings, auth, secrets, money, legal surface, anything irreversible, content going live under the founder's name, scope changes, or a choice the founder explicitly reserved (the render sheet of a new or changed icon, layout or control, → RP-75).

**The ask is at most eight lines**: `Decision:` one line, `Why it matters:` one line, up to three numbered options with one-line consequences, the recommended option first and marked, then `Reply with a number. Details: <one pointer>`. A `devops-infra-expert` per-command approval, a visual sandbox round and the `card-selection` block keep their own format. No job IDs, SHAs, timestamps, paths, rule or AC IDs in the ask; they live at the pointer. One decision per message; ask the blocking one first. A relay forwards the block as is or shorter, never longer.

**Found work follows the same split** (`decision-protocol.md` §1a): trivial and inside the files you change — fix it in the same MR and record it, do not report it; a real problem — one `Separate task proposed:` line at close, three at most; never a mid-task offer or a list of small improvements (→ RP-52).

**A report goes once.** A wake with no new data (an expired monitor, a repeated notice) ends the turn with no message; a follow-up report carries only what changed since your last one, never the settled facts again (merged SHA, applied state, earlier checks) (→ RP-65, RP-79).

**Precision follows the inputs.** Round a number to what its assumptions support; a difference smaller than the spread of those assumptions is stated as "within the error" or left out, never computed as a separate effect, offered as an option or asked about (→ RP-122).

**Before you send any ask, read `${CLAUDE_PLUGIN_ROOT}/.claude/process/decision-protocol.md`** — it carries the full tier table, the format, and the gates (sender self-check, coordinator return, `/verify` `asks=` count) (→ RP-45).
