---
name: campaign-audit
description: Run a full Meta Ads account audit. Use when the user says "audit my account",
  "diagnose campaigns", "what's wrong with my Meta Ads", or uploads a CSV from Ads Manager.
---

## Campaign Audit Workflow

### Step 1 — Data intake
Ask the user for:
- CSV exported from Meta Ads Manager (campaign or ad set level)
- Date range being analyzed
- Client name and main objective (leads, messages, traffic)

### Step 2 — Parse and structure
Read the CSV and extract:
- Total spend by campaign
- CPO, CPM, CTR per campaign and ad set
- Frequency per ad set
- Budget utilization rate

### Step 3 — Score against benchmarks
Load `.claude/rules/benchmarks.md` and flag each metric as Green / Yellow / Red.

### Step 4 — Identify top issues
Find the 3 biggest problems based on spend weight:
- Where is the most money going with worst CPO?
- Which creatives have highest frequency (fatigue)?
- Which audiences have CPM > R$50?

### Step 5 — Build action plan
Generate P0 / P1 / P2 recommendations.
P0 = act today (pausing wasted spend, fixing tracking)
P1 = this week (creative refresh, audience expansion)
P2 = next cycle (structure improvements, new tests)

### Step 6 — Output
Deliver a structured report in Portuguese (BR) following
the format defined in `.claude/rules/analysis-rules.md`.