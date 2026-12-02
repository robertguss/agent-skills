---
name: stakeholder-report
description: >-
  Produce a calm, editorial self-contained HTML artifact plus a short
  non-technical team message or walkthrough ready to share with leadership
  or colleagues. Use when turning analysis, study metrics, or an app build
  into a shareable report or demo walkthrough.
---

# Stakeholder Report

Turn technical findings, retention/analytics metrics, or an app milestone into a calm, legible artifact and ready-to-send team update.

## Workflow

1. **Apply Editorial Design Standards**
   - Read and follow `gemini-frontend-design` (`~/.agents/skills/gemini-frontend-design/SKILL.md`) so the HTML artifact uses calm, refined editorial typography, generous whitespace, and clear visual hierarchy—avoiding stale "corporate dashboard" clutter.
   - Ensure the layout works cleanly on desktop and mobile (iPhone width).
2. **Verify Opt-In Privacy & Suppression**
   - For student, financial, or sensitive datasets, verify PII/FERPA safeguards before generating output: zero raw IDs/names/emails, and small-cell suppression (e.g., `<10` masking and complementary suppression) enforced throughout.
3. **Deliver Two Ready-to-Share Outputs**
   - **Self-Contained HTML File:** Single-file `.html` artifact with inline styles/charts (if presenting directly inside T3 Code, check with `html_preview` and display via `html_render`).
   - **Shareable Team Summary / Walkthrough:** A concise, jargon-free Slack/email message or click-by-click live demo script tailored to non-technical teammates.
