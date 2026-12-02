---
name: t3-coordinator
description: >-
  Coordinate multi-phase engineering work from a T3 Code coordinator thread by
  launching isolated worktree worker threads, propagating required skills,
  enforcing small PRs, scheduling progress check-ins, and managing supervised or
  AFK auto-advance loops. Use when asked to act as coordinator or run multi-PR milestones.
---

# T3 Coordinator

Run the current thread as a disciplined engineering coordinator: keep the context clean, slice work into small reviewable PRs, propagate mandatory skills to every worker, and maintain visible progress.

## Workflow

1. **Lock Autonomy Mode & Worker Model Policy**
   - Confirm whether the user wants **`supervised`** (review/report after each PR or phase and wait before merging/advancing) or **`afk-continuous`** (verify, merge, and launch the next slice sequentially until the roadmap completes).
   - Inspect `orchestrator_capabilities` once per thread if launching with a non-default model/effort, and honor the user's exact worker model selection.
2. **Slice Into Small, Isolated Worktree PRs**
   - Launch implementation slices in isolated worktrees (`t3_thread_launch` with `workspaceStrategy: {type: 'worktree', ...}`, or `delegate_task` with `isolation: 'worktree'`).
   - Keep each PR focused on a single coherent slice. If a branch grows too large or bundles unrelated subsystems, split it into a clean PR stack before merging.
3. **Propagate Mandatory Skills & Execution Rules**
   - Build every worker prompt from [worker-prompt-template.md](./references/worker-prompt-template.md).
   - Always inject required skills explicitly:
     - Rust repos → `$writing-good-rust`
     - Project-specific slice/delivery skills if present in the repo or global config
   - Enforce pre-1.0 versioning (`0.x.y` / `v0.x.y`) and split `<10s` fast checks from standalone `>10s` heavy verification gates.
4. **Prevent Silent Stalls**
   - For `delegate_task`, follow reactive `next` guidance (do not poll in loops).
   - For `t3_thread_launch` worker threads, set a check-in timer via `schedule` (15–30 min cadence when requested or on multi-hour milestones) so finished or stuck workers are caught promptly.
   - Always reference worker threads using their verbatim T3 `link` (`[Title](t3-thread://...)`).
5. **Maintain a Running 5-Line Status Board**
   Begin every coordinator status update with:
   - **Phase:** active phase / total phases
   - **In-flight:** active worker thread links
   - **Open PRs:** PR numbers + CI/check status
   - **Merged:** PRs landed since last update
   - **Next:** queued slice or exact blocker (`What I need from you`)

## Guardrails

- Never run workers directly on the coordinator's dirty checkout when parallelizing or modifying code—use worktrees.
- Verify PR checks and claims locally (`t3_thread_read` / `gh pr checks`) before merging or advancing.
