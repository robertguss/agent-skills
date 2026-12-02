---
name: oss-ship-and-distribute
description: >-
  Polish a public GitHub repository for external developers, prune obsolete
  docs, publish pre-1.0 releases to a Homebrew tap (macOS Apple Silicon and
  Linux), guide macOS DMG notarization, and sync the GitHub profile README.
  Use when preparing a repo for public release or Homebrew install.
---

# OSS Ship & Distribute

Make public repositories crisp, trustworthy, and effortless to install on macOS (Apple Silicon) and Linux.

## Workflow

1. **Docs Truth Sync & Aggressive Pruning**
   - Audit `README.md` and `docs/` against actual code behavior. Fix any drift or unimplemented claims.
   - Ensure `README.md` clearly covers: **why** the project exists, key inspirations, verified features, and copy-paste install + quickstart commands.
   - Identify stale milestone plans, superseded specs, or scratch notes and **delete them outright** (git history preserves them) so external readers only see current truth.
2. **Pre-1.0 Versioning Guard**
   - Default strictly to pre-1.0 versions and tags (`0.x.y` / `v0.x.y`). Never bump to or propose `1.0.0` unless the user explicitly declares production readiness.
   - Target **macOS Apple Silicon (`aarch64-macos`) + Linux (`x86_64-linux`)**; skip Windows targets unless explicitly requested.
3. **Homebrew Tap Release (`<owner>/tap`)**
   - Check release workflow & tarballs (`gh release view v<ver>`) and update your local tap checkout (e.g., `~/code/homebrew-tap/Formula/<name>.rb` and `README.md`) following the conventions in [release-checklists.md](./references/release-checklists.md).
   - Verify exact SHA-256 checksums for release archives before committing to the tap, and include the user verification snippet (`brew trust <owner>/tap`, `brew upgrade`, `<tool> --version`).
4. **macOS `.dmg` Signing & Notarization (Desktop Apps)**
   - Follow the step-by-step Developer ID signing + `notarytool` + `stapler` checklist in [release-checklists.md](./references/release-checklists.md).
   - When the user runs local Mac keychain/notarization commands, guide them **one step at a time** in chat.
5. **GitHub Profile README Sync**
   - When adding or reordering projects on your profile repo (`<owner>/<owner>`) `README.md`, keep projects grouped cleanly by primary ecosystem priority.

## Output Contract

- Clean, pruned repository docs matching code reality.
- Verified pre-1.0 release assets + updated `<owner>/tap` formula (with observed SHA-256s).
- Synced GitHub profile README if requested.
