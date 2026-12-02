---
name: crucible-battle-test
description: >-
  Put a language, compiler, database, CLI, or framework through real-world
  battle testing via isolated shadow-parity spikes, multi-repo corpus sweeps,
  short fuzz/bench smokes, and dedicated exe.dev VM endurance soaks. Use when
  asked to dogfood, stress-test, or put a project through its paces.
---

# Crucible Battle Test

Prove a tool works under real workloads before relying on it daily—without polluting production repos or crashing your primary dev VM.

> [!NOTE] **Scope & Non-Overlap**: Use `no-mistakes` for per-PR lint/test gating. Use this skill for multi-target real-world dogfooding, corpus sweeps, fuzzing, and endurance soaks.

## Workflow

Select the applicable track(s) and execute in order:

1. **Track 1 — Isolated Shadow-Parity Spike**
   - Exercise the tool against real APIs or datasets inside a **private scratch directory or behind an explicit `--shadow` parity flag**.
   - **Prod Hygiene Guard:** Never leave unstable/pre-1.0 experimental tools wired into production work repositories (e.g., production work or client repositories) unless explicitly approved and strictly outperforming existing tooling.
   - Verify row-for-row / byte-for-byte parity, latency, and file permissions (`0o700` / `0o600` for sensitive data) against the baseline.
2. **Track 2 — Local & OSS Corpus Sweep**
   - Run the tool across existing repos on this VM (e.g., `~/Projects/`, `~/code/`) and/or high-download OSS repos (popular npm/GitHub frameworks & libraries).
   - Clone external test targets strictly inside `/tmp` or `./tmp` and **delete temporary clones when finished**.
3. **Track 3 — Short Local Smoke → Offloaded `exe.dev` Soak**
   - Run a **5-minute** local differential fuzz, simulation, or benchmark smoke first (keeping `<10s` checks separate from standalone `>10s` gates).
   - For **30–60 minute** endurance soaks or memory-heavy stress tests, offload execution to a fresh dedicated `exe.dev` VM (`exe-dev-deploy`) so the primary development VM stays fast and OOM-free.
4. **Track 4 — Triage, Upstream Fix & ELI5 Scorecard**
   - Capture minimal failing reproductions, file/fix bugs in focused PRs on the upstream repo, and re-run failing cases to prove the fix.
   - Summarize results in plain English.

## Output Contract

- **ELI5 Scorecard:** What was tested (corpus/seeds/duration), what broke, what was fixed (PR links), what held up, and an honest verdict on daily-use readiness.
- Confirmation that temporary scratch/OSS clones were cleaned up and no production repos were left polluted.
