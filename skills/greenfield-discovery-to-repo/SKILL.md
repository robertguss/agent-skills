---
name: greenfield-discovery-to-repo
description: >-
  Incubate a brand-new software or product idea from initial inspiration links
  through live Exa/Firecrawl research, a one-question-at-a-time collaborative
  interview, spec creation, GitHub repo initialization, and T3 Code project
  registration. Use when starting a greenfield project from scratch.
---

# Greenfield Discovery to Repo

Take a raw idea or inspiration repo/URL from zero to a cleanly scoped `DESIGN.md`, GitHub repository, and registered T3 Code project.

> [!NOTE] **Scope & Non-Overlap**: Use this for brand-new projects. Use `goat-vision-sprint` for existing repositories and `llm-wiki-repo` for research knowledge bases.

## Workflow

1. **Seed & Live Prior Art**
   - Read any inspiration repos, articles, or URLs provided by the user.
   - Run **Exa** and **Firecrawl** searches to examine current OSS alternatives, recent papers, and ecosystem gaps. Never rely on training memory alone.
2. **In-Chat Collaborative Interview (One Question at a Time)**
   - Ask **exactly one question per turn directly in chat** (never bundle multiple questions and never use multi-choice selector UI).
   - Lead every question with your **opinionated recommendation, why, and a concrete example** to react to, unpacking acronyms in plain language.
   - Iterate until **>=97% confident** across:
     - Primary user & core workflow pain solved
     - AI-first / AX differentiation (lean & delightful, never bloated)
     - Tech stack & storage choice (prefer simple local/native or existing ecosystem fit)
     - Opt-in privacy / PII / FERPA boundaries if sensitive data applies
     - Concrete `v0.1` MVP scope vs explicit `v2` deferrals
3. **Name, Visibility & Living Spec**
   - Propose 3–5 clean, memorable project names (or adopt the user's pick) and confirm **public vs private** GitHub visibility.
   - Lock all decisions, architecture, non-goals, and phased milestones into `DESIGN.md` and `docs/roadmap.md` so nothing is lost.
4. **Bootstrap GitHub & T3 Code**
   - Initialize the local project directory (e.g., under `~/Projects/<name>` or your workspace root).
   - Create the GitHub repo via `gh repo create <owner>/<name> --public|--private --source=. --push`.
   - Register it in T3 Code using `t3_project_create`.
   - If public and requested, add it to your GitHub profile README (`<owner>/<owner>`).
5. **Phase 1 Plan Handoff**
   - Offer to kick off Phase 1 via `/plan` or prepare a `/goal` prompt (`goal-handoff`).

## Output Contract

- Committed `DESIGN.md` + `docs/roadmap.md` capturing all locked decisions.
- Live GitHub repository URL and registered T3 Code project.
- Clear Phase 1 next step.
