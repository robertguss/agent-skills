---
name: llm-wiki-repo
description: >-
  Create and maintain a Karpathy-pattern LLM Wiki GitHub repository with
  immutable raw sources, compiled interlinked markdown wiki pages, index.md,
  log.md, and repo AGENTS.md ingest/lint conventions. Use when building a
  persistent research wiki or knowledge repository.
---

# LLM Wiki Repository

Build a durable, compounding Markdown knowledge base following Andrej Karpathy's LLM Wiki pattern rather than letting research vanish inside ephemeral chat transcripts.

## Workflow

1. **Confirm Scope & Repo Settings**
   - Confirm topic focus, repo slug, and **public vs private** visibility (ask one question in chat if unspecified, with a concrete recommendation).
2. **Scaffold Standard Wiki Layout**
   Create the following minimal structure:
   - `raw/` — Immutable primary sources (web clips, extracted articles, PDFs/notes with source URL + fetch date). Never rewrite raw files after ingestion.
   - `wiki/` — Compiled, interlinked Markdown synthesis pages (topics, entities, comparisons, open questions) citing `raw/` files and linking related `wiki/` pages.
   - `index.md` — Single content catalog listing every `wiki/` page with a one-line summary and category.
   - `log.md` — Append-only chronological log (`## [YYYY-MM-DD] ingest | <title>` or `lint | ...`).
   - `AGENTS.md` — Repo-local instructions defining **Ingest** (read raw -> update wiki pages + index + log), **Query** (answer citing wiki/raw and file worthwhile answers back into `wiki/`), and **Lint** (find contradictions, orphan pages, missing cross-links, stale claims).
3. **Ground & Ingest Initial Sources**
   - Use **Exa** and **Firecrawl** to gather authoritative sources for the seed topic, save source captures into `raw/`, and compile initial `wiki/` pages with explicit citations.
4. **Commit & Push**
   - Initialize git and create the GitHub repository (`gh repo create <owner>/<name> --public|--private --source=. --push`).

## Output Contract

- Live GitHub repo containing `raw/`, `wiki/`, `index.md`, `log.md`, and `AGENTS.md`.
- Compiled initial wiki pages grounded in real fetched sources.
