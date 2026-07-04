---
name: visibility-audit
description: >
  Run a baseline AI visibility health check on a website using ChatBakers: AI Search
  Score, sentiment, model coverage, top prompts, and competitor position. Use when
  someone asks for a visibility audit, GEO health check, brand mention overview, or
  a model-by-model summary of how AI describes their brand.
---

# Visibility Audit

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website and its `websiteId`.
- `get_dashboard`: composite AI Search Score, sentiment, best model, top brands, top prompts, top cited domains.
- `list_prompts`: tracked prompt inventory with status.
- `list_topics`: how tracking is organized thematically.
- `list_competitors`: which brands are benchmarked.

## Workflow

1. Resolve the website with `list_websites`. Ask the user only when several websites plausibly match.
2. Pull `get_dashboard` for the score, sentiment, model, brand, prompt, and citation summaries.
3. Pull `list_prompts` and `list_topics` to judge tracking coverage: how many active prompts, how they distribute across topics and intents.
4. Pull `list_competitors` (grouped view) to see the competitive frame the scores sit inside.
5. Read the dashboard's top prompts both ways: where the brand is strong, and which tracked prompts contribute nothing.

## Analysis rules

- Anchor everything to the composite AI Search Score, then explain it through its parts rather than reporting disconnected numbers.
- Name the best model explicitly and contrast it with the weakest; per-model spread is usually the most actionable finding.
- Treat a small active prompt set as a confidence caveat: an excellent score across 8 prompts is a weaker signal than a mediocre score across 80.
- When the brand trails the top brands list on its own tracked prompts, say so plainly.
- Do not extrapolate trends the data does not show; if only a current snapshot is available, report it as a snapshot.

## Output

1. Executive summary: AI Search Score, overall sentiment, and the single most important finding.
2. Model breakdown: where the brand is visible, where it is absent.
3. Prompt highlights: strongest prompts, dead prompts, coverage gaps by intent.
4. Competitive position: how the brand sits among the top mentioned brands.
5. Citation snapshot: which domains models lean on for these prompts.
6. Three concrete next steps, each pointing at a deeper skill (`content-gap-finder`, `competitor-benchmark`, `citation-analysis`).

If the dashboard is sparse, recommend the setup path instead of forcing conclusions: more tracked prompts (`prompt-discovery`), competitors configured (`platform-onboarding`), and time for scrapes to accumulate.
