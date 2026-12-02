---
name: goal-handoff
description: >-
  Evaluate whether an approved plan fits an autonomous /goal run and produce
  a self-contained, copy-paste-ready /goal prompt with explicit guardrails,
  synchronous verification gates, PR rules, and stop criteria. Use when asked
  if work fits /goal or to draft a /goal prompt.
---

# Goal Handoff

Convert an approved plan into an autonomous `/goal` run prompt that executes reliably overnight without stalling or cutting verification corners.

## Workflow

1. **Check `/goal` Readiness**
   Verify all four hold (if any fail, flag the exact blocker first):
   - Concrete plan/spec file exists on disk.
   - Deterministic verification gates exist (tests, clippy, linters, proofs, or parity script).
   - No unresolved UX/product ambiguity requiring human taste mid-run.
   - Scope fits cleanly on a branch/worktree without risky production side effects.
2. **Emit Copy-Paste `/goal` Prompt**
   Provide one fenced markdown block starting with `/goal` that specifies:
   - Exact target repo/worktree path, branch, and plan document path(s).
   - Sequential phase/slice execution and commit cadence.
   - **Execution visibility:** batch only `<10s` checks; run heavy `>10s` gates as individual standalone commands (never chained with `&&`).
   - **Guardrails:** pre-1.0 (`0.x.y`) versioning, mandatory domain skills (e.g., `$writing-good-rust` or any project-specific delivery skill), permissive no-op fault-ablation rules, and PR/merge instructions.
   - **Stop Criteria:** exact completion checklist and summary output required at handoff.
