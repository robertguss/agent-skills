---
name: install-and-verify-tool
description: >-
  Install a CLI tool or convert an external guide/URL into a portable Agent
  Skill under ~/.agents/skills/, symlink it into Antigravity and Claude Code,
  and run a real end-to-end smoke test verifying both the tool and skill work.
  Use when asked to install a CLI, hook up a skill from a URL, or verify setup.
---

# Install & Verify Tool / Skill

Install a CLI or external skill guide cleanly across harnesses, wire credentials safely, and prove it works with a live call.

## Workflow

1. **Install Tool or Fetch Skill Source**
   - For CLIs: install via the cleanest supported package manager (`mise`, `cargo`, `uv`, `npm`, `brew`, or official release binary) and verify `<bin> --version` / `which <bin>`.
   - For external markdown skill URLs (e.g., GitHub raw/blob docs): fetch the exact markdown content (convert GitHub `/blob/` URLs to raw or fetch via Firecrawl/curl).
2. **Create Canonical Skill Package**
   - Place the skill at `~/.agents/skills/<name>/SKILL.md` (with any supporting scripts/references inside that folder).
   - Ensure valid YAML frontmatter: `name: <name>` matching the directory name and a clear third-person `description:` stating what it does and when to trigger.
3. **Wire Cross-Harness Symlinks**
   Symlink `~/.agents/skills/<name>` into:
   - `~/.gemini/config/skills/<name>` (covers Antigravity CLI + T3 Code Antigravity automatically)
   - `~/.claude/skills/<name>` (`../../.agents/skills/<name>`, covers Claude Code + T3 Claude)
   Verify `readlink -f` resolves cleanly on every link.
4. **Live End-to-End Smoke Test**
   - If the tool needs API keys/OAuth, use `fnox` or `request_secret` (never hardcode or echo credentials; guide OAuth steps one at a time in chat).
   - Execute a **real non-trivial call** (not just `--help`) and report the exact observed command and output.

## Output Contract

- Canonical `SKILL.md` path + verified symlinks in Antigravity and Claude Code.
- Observed output from a real live smoke test proving the tool works end-to-end.
