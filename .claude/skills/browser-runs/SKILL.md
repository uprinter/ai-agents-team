---
name: browser-runs
description: "How a team agent opens pages in the shared Chrome: its own isolated window, never the founder's tabs, and the analytics opt-out before visiting a site the team runs. Preloaded into every agent that browses with chrome-devtools."
---

## Browser runs

**Own window.** Open every page with `new_page` and an `isolatedContext` named for your run, so it gets its own window. Never select, navigate or close a page you did not open, and use the founder's main window only when the brief says to attach to it (→ RP-84).

**Analytics opt-out.** Before the first page of a site the team runs, open any page of it with `?umami_off=1` in the same context, unless the brief or the target project's `CLAUDE.md` names another opt-out link. Skip the opt-out only when the run verifies analytics itself, and then report the UTC time of each visit so it can be excluded from metrics (→ RP-110).

**Checked by:** your report and any review attestation name the context and either the opt-out link opened or the analytics-test exception with its visit times.
