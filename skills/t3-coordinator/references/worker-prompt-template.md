# Worker Thread Prompt Template

Copy and fill in this structure whenever launching a T3 worker thread (`t3_thread_launch` or `delegate_task`):

```markdown
Implement **<Slice / Milestone Name>** on branch `<branch-name>` (based on `<base-ref>`).

## Context & Spec
1. Read `<spec-or-plan-path>` (section `<section>`) and repo `AGENTS.md` / `CLAUDE.md` before writing code.
2. Keep scope strictly within `<files/modules>` and target a single focused PR (split if scope grows unexpectedly).

## Mandatory Skills & Standards
- Use `$writing-good-rust` *(include for all Rust code)*
- Include any project-specific slice/delivery skill present in the repo or global config
- Version policy: Default to pre-1.0 (`0.x.y` / `v0.x.y`) — never bump/tag `1.0.0` unless explicitly instructed.
- Platform target: macOS (Apple Silicon) + Linux (skip Windows unless requested).

## Verification Rules
- Batch only fast `<10s` checks (`fmt`, `clippy`, unit smoke tests).
- Run heavy `>10s` gates (coverage, multi-seed fuzz/soak, Lean/Kani/Verus proofs, cold release builds) as individual standalone commands — never chained with `&&` into an opaque background script.
- Ablate any tested safety guards to permissive no-ops (`if false && guard`), never secondary thresholds.

## Deliverable
- Verify all gates pass after your final edit and report exact observed pass/fail outputs.
- Commit cleanly, push, and open + link the PR (or summarize branch & head SHA ready for review).
```
