---
name: roadmap-then-phase
description: >-
  Lock a multi-phase brainstorming or audit output into a committed macro
  roadmap markdown document first, then pivot cleanly into a deep-dive /plan
  for Phase 0 or Phase 1. Use when the user asks to capture all phases before
  planning individual implementation slices.
---

# Roadmap Then Phase

Prevent ideas and architectural decisions from getting lost across long threads or context resets while keeping implementation plans focused one phase at a time.

## Workflow

1. **Lock the Macro Roadmap First**
   - Write all proposed phases (`Phase 0..N`), key architectural decisions, non-goals, and deferred `v2` ideas into a single repo document (e.g., `docs/roadmap.md` or `docs/plans/<topic>-roadmap.md`).
   - Explicitly note that each phase will receive its own deep-dive `/plan` before execution.
2. **Persist to Git**
   - Commit (and push if requested/appropriate for the branch) so the roadmap survives compaction or new threads.
3. **Pivot to Phase 0 / Phase 1 Deep-Dive**
   - State the saved roadmap file path and immediately invite or start the `/plan` deep-dive for the recommended starting phase (`Phase 0` foundation/bug fixes first when applicable).
