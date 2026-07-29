# AI Marketing Automation

Four Make.com scenarios that automate the repetitive 80% of a marketing workload using GPT-4.1 (or Gemini 2.5), with a human approval step wherever content goes public.

**Stack:** Make.com · OpenAI GPT-4.1 / Google Gemini 2.5 · Google Workspace · Slack · running cost under $25/month against ~30 hours/month saved.

## What's here

- `blueprints/` — 4 importable Make.com scenario blueprints (JSON)
- `prompts/prompt-library.md` — all AI prompts with settings and design rationale
- `metrics/time-savings-tracker.csv` — measurement template with baseline numbers
- `AI-Marketing-Automation-Project.docx` — full project documentation

## The four workflows

| # | Workflow | Trigger | Output |
|---|---|---|---|
| 1 | Social media post generator | New row in Content Calendar sheet | LinkedIn/Instagram/X drafts → sheet + Slack approval |
| 2 | Customer feedback summarizer | Daily 08:00 schedule | Sentiment + themes + urgent-issues digest → email + archive |
| 3 | Campaign email drafter | Webhook (campaign brief) | 3 subject lines + HTML body → Gmail draft, never auto-sent |
| 4 | Weekly performance report | Mondays 08:00 | Stakeholder report with ROAS/CPA analysis → Google Doc + email |

## Results

Measured with a baseline-first method on a one-person marketing workload: each task was manually timed for three cycles *before* building anything, then the remaining human work (review/edit) was timed after deployment. `Savings % = 1 − automated/manual`, tracked in the CSV.

- Campaign reporting: **−60%** (2.5 h → 1 h/week)
- Daily feedback review: **−88%** (40 → 5 min/day)
- Social drafting: **−78%** per 3-platform batch
- Campaign email first drafts: **−79%**
- Net: **~30 hours/month** returned to strategy work

## Design decisions

- **One AI call per batch, not per item** (aggregator before the model) — cuts Make operations and token cost ~10x on feedback digests.
- **Human-in-the-loop everywhere content is external:** drafts only, approval via Slack/Gmail. AI never publishes or sends.
- **Structured JSON outputs** parsed by Make, so downstream modules map fields instead of regex-scraping prose.
- **Temperature tuned per task:** 0.2 for reports (factual), 0.3 for feedback analysis, 0.7 for copy (creative).
- **Anti-hallucination constraints** in analytical prompts, plus a spot-check protocol for the first month.

## Guardrails & limitations

Feedback batches may contain PII — the source sheet is access-restricted and prompts instruct the model to quote, not profile, customers. Output quality tracks input quality: a vague content-calendar row yields a generic post; the brief columns are the real interface.

## Import instructions

1. In Make.com: **Create a new scenario → ⋯ menu → Import Blueprint** → select a JSON file.
2. Re-link each module to **your own connections** (Google, OpenAI, Slack, email) — blueprints never carry credentials.
3. Re-select spreadsheet/sheet IDs, Slack channels, and email addresses (placeholders like `yourcompany.com` are used).
4. If a module errors on import (Make version drift), delete and re-add the same module and copy the mapping from the blueprint's `mapper` field.
5. Set the schedule on scenarios 2 and 4; run once manually to test.

---
*Harseet Tiwari · July 2026 · [LinkedIn](https://linkedin.com/in/hkharseet5)*
