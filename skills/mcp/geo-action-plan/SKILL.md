---
name: geo-action-plan
description: >
  Generate a prioritized GEO action plan from ChatBakers visibility, prompt, citation,
  and competitor data. Use when someone asks what to do to improve AI search
  visibility, wants the highest-impact next steps, or needs findings converted into
  an owner-ready task list.
---

# GEO Action Plan

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `get_dashboard`: AI Search Score, sentiment, best model, top brands, top prompts, top cited domains.
- `list_prompts` and `list_topics`: tracking coverage and gap structure.
- `list_competitors`: competitive frame.
- `list_citations` (all three categories): source landscape.

## Workflow

1. Resolve the website.
2. Pull all datasets above; independent calls run in parallel.
3. Extract only findings the data confirms. An empty dataset produces a setup action, never an invented insight.
4. Convert findings into at most 10 actions, each classified by type and severity using `references/action-types.md`.
5. Order by severity, then by expected impact on the AI Search Score.

## Action format

Every action states:

- **Title**: imperative, concrete ("Create an alternatives page for prompt X", not "improve content").
- **Severity**: critical, high, medium, or low.
- **Type**: CONTENT_CREATION, CONTENT_OPTIMIZATION, CITATION, COMPETITIVE, or MONITORING.
- **Evidence**: the exact data point from ChatBakers (score, prompt, domain, brand, model).
- **Impact**: one sentence on what changes if done.
- **Next step**: a task an owner can start today.
- **Deep-dive skill**: which skill investigates further (`content-gap-finder`, `competitor-benchmark`, `citation-analysis`, `offsite-opportunity-finder`, `sentiment-check`).

## Prioritization rules

- Lead with whatever blocks measurement itself: no prompts, no competitors, or stale tracking beats any optimization advice.
- Prefer specific over broad: one prompt with one asset to build outranks "publish more content".
- Cap the list at 10; a plan of 30 actions is a backlog, not a plan.
- Actions with no supporting metric do not go on the list.

## Output

1. One-paragraph health summary anchored on the AI Search Score.
2. The action list, grouped by severity.
3. Data caveats: which datasets were empty or thin.
4. Suggested review cadence, typically `weekly-geo-report` to track whether actions move the numbers.
