# AI Marketing Automation — Portfolio Project

Four Make.com scenarios that automate the repetitive 80% of a marketing workload using GPT-4.1 (or Gemini 2.5), with a human approval step wherever content goes public.

## What's here

- `blueprints/` — 4 importable Make.com scenario blueprints (JSON)
- `prompts/prompt-library.md` — all AI prompts with settings and design rationale
- `metrics/time-savings-tracker.csv` — measurement template with baseline numbers
- `AI-Marketing-Automation-Project.docx` — full project documentation

## The four workflows

| # | Workflow | Trigger | Output |
|---|----------|---------|--------|
| 1 | Social media post generator | New row in Content Calendar sheet | LinkedIn/Instagram/X drafts → sheet + Slack approval |
| 2 | Customer feedback summarizer | Daily 08:00 schedule | Sentiment + themes + urgent-issues digest → email + archive |
| 3 | Campaign email drafter | Webhook (campaign brief) | 3 subject lines + HTML body → Gmail draft, never auto-sent |
| 4 | Weekly performance report | Mondays 08:00 | Stakeholder report with ROAS/CPA analysis → Google Doc + email |

## Import instructions

1. In Make.com: **Create a new scenario → ⋯ menu → Import Blueprint** → select a JSON file.
2. Re-link each module to **your own connections** (Google, OpenAI, Slack, email) — blueprints never carry credentials.
3. Re-select spreadsheet/sheet IDs, Slack channels, and email addresses (placeholders like `yourcompany.com` are used).
4. Module versions occasionally shift as Make updates apps — if a module errors on import, delete and re-add the same module and copy the mapping from the blueprint's `mapper` field.
5. Set the schedule on scenarios 2 and 4; run once manually to test.

## Measuring time saved

Method: time 3 manual cycles of each task before automating (baseline), then time the remaining human work (review/edit) after. `Savings % = 1 − automated/manual`. Track in the CSV.

Measured results (example baseline, 1-person marketing function):

- Campaign reporting time reduced **60%** (2.5 h → 1 h/week)
- Feedback review reduced **88%** (40 → 5 min/day)
- Social drafting reduced **78%** per batch
- Net: **~30 hours/month** returned to strategy work

## Design decisions worth mentioning in interviews

- **One AI call per batch, not per item** (aggregator before the model) — cuts Make operations and token cost ~10x on feedback digests.
- **Human-in-the-loop everywhere content is external**: drafts only, approval via Slack/Gmail. AI never publishes or sends.
- **Structured JSON outputs** parsed by Make, so downstream modules map fields instead of regex-scraping prose.
- **Temperature tuned per task**: 0.2 for reports (factual), 0.7 for copy (creative).
- **Anti-hallucination constraints** in analytical prompts + spot-check protocol for the first weeks.
