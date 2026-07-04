---
name: weekly-geo-report
description: >
  Produce a short recurring GEO status report from ChatBakers: score movement,
  competitor shifts, citation changes, and the week's priorities. Use for weekly
  updates, stakeholder summaries, or a standing Monday-morning briefing.
---

# Weekly GEO Report

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `get_dashboard`: AI Search Score, sentiment, best model, top brands, top prompts, top cited domains.
- `list_competitors`: competitive frame.
- `list_citations`: citation mix (own, competition, neutral).
- `list_prompts`: coverage denominator, so score claims are honest about sample size.

## Workflow

1. Resolve the website; when the key covers several websites, produce one report per website the user names.
2. Pull the dashboard, competitors, citation mix, and prompt counts.
3. Compare against the previous report when one exists in the conversation, a linked document, or user-provided notes. Without a baseline, present this run as the baseline and say so.
4. Select the three findings that matter most; a weekly report is a filter, not a dump.
5. Keep the final format short enough to paste into Slack without a scroll.

## Report format

**GEO weekly: [website] , [date]**

- **Scorecard**: AI Search Score, sentiment, best model, own-citation share. Arrows against last week when a baseline exists.
- **Moved up**: the week's best development, with the number behind it.
- **Moved down**: the week's worst development, with the number behind it.
- **Competitor watch**: who gained or lost presence in the top brands list.
- **This week's three actions**: owner-ready tasks, each traceable to a data point.
- **Data gaps**: anything that could not be measured, named rather than skipped.

## Rules

- Every claim carries its number; "visibility improved" without a value does not appear in the report.
- Do not manufacture week-over-week deltas without a stored baseline; snapshots are labeled as snapshots.
- Recurring setups (a scheduled agent or cron) should persist each week's scorecard somewhere durable, so the next run has a baseline to diff against.
- When a metric collapses, link the relevant deep-dive skill instead of investigating inside the report: `visibility-audit`, `competitor-benchmark`, `citation-analysis`, or `sentiment-check`.
