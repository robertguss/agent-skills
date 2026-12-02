---
name: brutal-project-audit
description: >-
  Perform a strictly read-only, anti-sycophancy critical audit of an entire
  repository to assess architecture, cuttable bloat, claim-vs-code accuracy,
  formal verification rigor, and honest 1.0/adoption readiness. Use when the
  user asks for a brutally honest review, outside perspective, or readiness check.
---

# Brutal Project Audit

Deliver an unflinching, evidence-backed engineering truth check. Do not flatter, soften weak architectures, or extrapolate untested claims.

> [!NOTE] **Scope & Non-Overlap**: This is a **strictly read-only** whole-repository audit. Use `cross-review` for iterative multi-vendor review of a diff/spec, `plan-audit` to cross-examine a written plan, and `goat-vision-sprint` to ideate big new features.

## Workflow

1. **Read-Only Evidence Sweep**
   - Do **not** edit tracked files or open PRs during the audit.
   - Inspect repository layout, `README.md`, CI workflows (`.github/workflows/`), test suites, benchmarks, and formal verification claims (`Lean`, `Kani`, `Verus`, `Z3`, fuzzers).
   - Run read-only verification commands (`git status`, unit tests, linters, proof checks) to verify what actually compiles and passes today.
2. **Truth & Rigor Interrogation**
   - Compare every README/doc claim against real code paths.
   - Check for **verification theater**: trivial test assertions, skipped checks, stubbed proofs, `sorry`/admitted lemmas, unexercised error paths, or benchmarks that don't reflect real workloads.
   - Identify duplicated layers, premature abstractions, or features built without a real consumer.
3. **Five-Section Verdict**
   Cite `file:line` or exact observed command output for every factual claim, and clearly label engineering judgment:
   1. **What Genuinely Works:** Real strengths backed by observed tests/code.
   2. **Overbuilt / Unnecessary (Cut Candidates):** Modules, flags, or abstractions to simplify or delete outright.
   3. **Where Docs, Benchmarks, or Proofs Outrun Reality:** Overstated claims, gaps in formal guarantees, or fragile assumptions.
   4. **Honest Adoption & Versioning Bar:** Explicit verdict on whether the project is ready for daily personal use vs external developer adoption (default to pre-1.0 `0.x.y`; never recommend `1.0.0` unless stability & real-world testing genuinely justify it).
   5. **Phased Remediation Roadmap (Phase 0..N):** Highest trust-impact fixes first; nothing is off the table (including major refactors, scoping down, or restarting a subsystem).
4. **Transition to Capture**
   - Ask whether the user wants to lock the remediation phases into a committed macro roadmap doc (`roadmap-then-phase`) before deep-diving Phase 0 via `/plan`.

## Output Contract

- Zero code mutations performed.
- Five-section structured audit grounded strictly in observed files and command outputs.
- Clear separation between verified facts and recommendations.
