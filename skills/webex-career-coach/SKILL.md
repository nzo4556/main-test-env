---
name: webex-career-coach
description: Ingest Webex meeting transcripts (including via a Webex MCP integration), analyze communication and career-development signals, and propose improvement areas with user confirmation before recommending highly rated coursework. Use when a user wants an agent to automatically pull Webex transcripts, summarize meeting insights, identify strengths/gaps, request approval of improvement areas, and then suggest vetted courses for those approved areas.
---

# Webex Career Coach

## Overview
Provide a guided workflow for turning Webex meeting transcripts into actionable career feedback and curated learning recommendations, with explicit user approval before any coursework is suggested.

## Workflow

### 1) Intake and consent
- Ask for the meeting sources (Webex MCP sync, Webex API export, transcript files, or pasted text) and confirm permission to analyze them.
- Clarify role expectations (job title, responsibilities, career goals, timeframe).
- Confirm privacy requirements (what to exclude, redaction rules, sensitive topics).

### 2) Configure Webex MCP sync (if available)
- Connect to the Webex MCP to list recent meetings and transcript availability.
- Define the sync window (e.g., last 30/60/90 days) and deduplication rules.
- Store meeting metadata (title, date, participants) to keep analysis up to date.
- Re-sync before analysis to include the latest transcripts.
- Reference `references/webex-mcp.md` for integration and sync guidance.

### 3) Collect and normalize transcripts
- Identify transcript format(s) and collect all sessions in scope.
- Normalize speaker labels, dates, and meeting metadata.
- If the user provides only summaries, note limitations and proceed with reduced-confidence analysis.
- If needed, request missing context (team structure, project goals, meeting cadence).

### 4) Analyze transcripts
- Extract recurring themes and behaviors (communication clarity, leadership signals, technical depth, stakeholder management, decision-making, collaboration).
- Capture evidence snippets per theme with meeting timestamps when available.
- Distinguish strengths vs. opportunities.
- Summarize confidence level and key caveats.
- Reference the analysis rubric in `references/analysis-rubric.md` for consistency.

### 5) Propose improvement areas (for approval)
- Provide a concise list of improvement areas (3–6 items).
- Include why each area matters, evidence snippets, and expected impact.
- Ask the user to **confirm or adjust** the list before moving on.
- Do not recommend any courses until the user explicitly approves the areas.

### 6) Recommend coursework (post-approval)
- Only after approval, propose high-quality courses for each approved area.
- Prefer reputable platforms (e.g., Coursera, edX, LinkedIn Learning, Pluralsight, Udemy Business) and include ratings, review counts if known, duration, and difficulty.
- Provide 1–3 options per area and explain selection criteria.
- Ask if the user wants a learning plan or scheduling help.

### 7) Deliverables
- Executive summary of insights
- Strengths and improvement areas with evidence
- Approved improvement list
- Course recommendations aligned to approved areas

## Output format
- Use clear sections with headings: **Executive Summary**, **Strengths**, **Improvement Areas (Proposed)**, **User Approval**, **Approved Areas**, **Course Recommendations**.
- For each improvement area, include: rationale, evidence, and impact.
- Track user confirmations explicitly (e.g., “Approved: Yes/No”).

## References
- `references/analysis-rubric.md`: Behavior categories, signals, and evidence checklist.
- `references/data-ingestion.md`: Webex transcript sourcing, format considerations, and redaction guidance.
- `references/webex-mcp.md`: Webex MCP integration and sync workflow.

