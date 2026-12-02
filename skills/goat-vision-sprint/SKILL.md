---
name: goat-vision-sprint
description: >-
  Conduct an ambitious, reality-grounded gap analysis and category-defining
  product/DX vision sprint for an existing repository. Use when the user asks
  to "make this the GOAT", find "so obvious it feels like magic" gaps, or
  brainstorm category-defining features and ecosystem synergies.
---

# GOAT Vision Sprint

Push an existing codebase from "good/working" to category-defining without losing touch with real user friction or technical reality.

> [!NOTE] **Scope & Non-Overlap**: Use `brutal-project-audit` for read-only readiness grading, cuts, and doc-vs-code truth checks. Use `deep-research` for pure external research. Use this skill to combine codebase reality + live prior art into transformative product bets and ecosystem synergies.

## Workflow

1. **Repo & Sibling Ecosystem Scan**
   - Read `README.md`, key architecture docs, CLI/API entrypoints, and recent commits/PRs to inventory what actually works today and where sharp edges live.
   - Check relevant sibling projects in your workspace (e.g., sibling languages, libraries, CLIs, or frameworks) when cross-tool leverage exists.
2. **Live Landscape Grounding**
   - Run targeted **Exa** and **Firecrawl** searches covering competing OSS tools, recent academic/engineering patterns, and modern UX/AX benchmarks.
   - Never rely solely on training data for competitor capabilities, model releases, or recent ecosystem shifts.
3. **Three-Lens Evaluation**
   Evaluate gaps across three axes:
   - **Human Delight (DX / UX):** Zero-friction onboarding, smart defaults, crystal-clear errors, calm polish, and *"why didn't anyone think of this before?"* workflows.
   - **Agent Experience (AX):** Deterministic CLI/JSON/MCP outputs and safety boundaries so code handles deterministic work while LLMs make judgment calls.
   - **Ecosystem Flywheel ("Rising Tide"):** High-leverage integrations across the user's languages, storage engines, web frameworks, and verification stack.
4. **Synthesize & Rank**
   Separate recommendations into:
   - **Pillar 1 — Foundation & Trust Fixes:** Bugs, reliability gaps, or DX friction that must be fixed first so big features don't rest on sand.
   - **Category-Defining Bets (4–7):** Ranked by impact, each with a concrete workflow example, why competitors miss it, and implementation cost/tradeoffs.
   - **Ecosystem Multiplier:** Concrete ways upgrades here immediately level up sibling tools.
5. **Lock Vision Before Planning**
   - Present the synthesis cleanly without holding back.
   - Offer to capture the accepted vision into a committed doc (`docs/vision/` or `docs/roadmap.md`) via `roadmap-then-phase` before running per-phase `/plan` sessions.

## Output Contract

- Grounded summary of current strengths & sharp edges (citing observed files/commands).
- Pillar 1 foundation fixes separated from ranked Category-Defining Bets.
- Ecosystem flywheel connections and proposed Phase 0..N capture offer.
