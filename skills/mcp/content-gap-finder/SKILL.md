---
name: content-gap-finder
description: >
  Find tracked prompts in ChatBakers where weak or absent brand visibility points to
  missing or underperforming content. Use when deciding what content to create or
  optimize for AI search, which prompts the brand loses, or how to turn visibility
  gaps into a content backlog.
---

# Content Gap Finder

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `get_dashboard`: top prompts with visibility signals, top brands, top cited domains.
- `list_prompts`: full prompt inventory with status and topic assignment.
- `list_topics`: thematic grouping, to spot whole topics that underperform.
- `list_citations`: what models cite instead of the brand on weak prompts.

## Workflow

1. Resolve the website.
2. Pull the dashboard and the full active prompt list.
3. Identify the gap set: prompts where the brand's visibility is weak or zero while the prompt itself is commercially relevant.
4. Group gaps by topic using `list_topics`; a cluster of weak prompts in one topic usually means one missing content asset, not many.
5. For the worst gaps, pull citations to see what models cite instead; the cited pages define the standard new content must beat.
6. Classify each gap as create (no relevant page exists on the site) or optimize (a page exists but is not being cited).

## Mapping gaps to content

- Comparison-intent prompt: head-to-head page or alternatives list.
- How-to prompt: step-by-step guide with numbered actions.
- Definition prompt: glossary entry or educational explainer.
- "Best X for Y" prompt: category listicle with stated criteria, or a persona page.
- Brand-evaluation prompt ("is X good for..."): use-case page with proof points and FAQ.

## Output

1. Gap overview: how many active prompts the brand effectively loses, grouped by topic.
2. Ranked gap list: prompt, intent, current visibility signal, what models cite instead.
3. Recommended asset per gap or gap cluster, tagged create or optimize.
4. A suggested order of attack that weighs commercial intent over volume of gaps.
5. Handoff: run `content-brief-generator` on the top gaps to produce writer-ready briefs.

## Rules

- Ground every claimed gap in dashboard or prompt data; do not declare gaps from intuition.
- Weak visibility on an informational prompt matters less than on a commercial one; say which is which using the prompt's stored intent.
- If tracking is too thin to expose gaps (few active prompts), route to `prompt-discovery` first, since gaps cannot be found on prompts nobody tracks.
