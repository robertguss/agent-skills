---
name: zoom-out
description: >-
  Pause implementation and give a plain-language ELI5 snapshot of what exists
  and works today, what is in-flight or open in PRs, and the top 3 concrete
  next moves. Use when the user feels lost, asks to catch up, zoom out, or
  summarize what has been built so far.
---

# Zoom Out

Give an instant, jargon-free altitude check when a project or coordinator thread has moved fast across many commits, PRs, or slices.

## Workflow

1. **Gather Ground Truth**
   - Check `git status`, recent commits (`git log -n 10 --oneline`), and open PRs (`gh pr list`) in the active repo.
   - If coordinating in T3 Code, check active/recent child threads (`t3_thread_list`).
2. **Deliver 4 Plain-English Sections**
   - **What Actually Works Today (ELI5):** What the software genuinely does right now (no hype) + the **exact copy-paste command** or URL to try it.
   - **What's In-Flight / Open:** Active branches, open PRs (with CI status), and running/completed worker threads (verbatim T3 links).
   - **Top 2–3 Rough Edges / Gaps:** Honest blockers or incomplete pieces left before the current milestone is whole.
   - **Recommended Next 3 Moves:** Ranked 1–3, stating clearly which one you recommend doing first and why.
