---
name: sentiment-check
description: >
  Read how positively or negatively AI models describe a brand using ChatBakers
  sentiment data, and identify what drives the tone. Use when checking brand
  sentiment in AI answers, investigating a negative shift, or preparing messaging
  fixes for how models talk about the brand.
---

# Sentiment Check

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `get_dashboard`: sentiment alongside the AI Search Score, best model, top prompts, and top brands.
- `list_prompts` and `list_topics`: locate which tracked questions likely drive tone.
- `list_citations`: the sources models draw language from, which is where tone usually originates.

## Workflow

1. Resolve the website and pull the dashboard.
2. Read sentiment in context: a positive tone on prompts nobody cares about does not offset a negative tone on the flagship comparison prompt.
3. Localize the driver: check which prompts and topics plausibly carry the negative or positive weight, prioritizing commercial-intent prompts.
4. Trace to sources: pull citations, especially competition and neutral categories. Models echo the language of what they cite; a critical review or an outdated comparison article is the usual root of persistent negative phrasing.
5. Read the actual AI answers for the suspect prompts in the ChatBakers app when response-level inspection is needed; recommend this to the user rather than guessing.

## What drives sentiment, in practice

- Old pricing or discontinued-feature information on cited third-party pages.
- A single high-authority negative review dominating the citation set.
- Competitor comparison pages framing the brand as the lesser option.
- Absence of positive proof: no case studies, thin review presence, no named customers for models to repeat.

## Fixes to propose

Match the fix to the traced cause:

- Outdated source: correction outreach to the specific page (see `offsite-opportunity-finder` for the target list mechanics).
- Negative review weight: review generation program to dilute, never fake reviews.
- Competitor framing: publish your own comparison with honest tradeoffs so models have a counter-source.
- Missing proof: case studies and named-customer content that models can quote.

## Output

1. Sentiment summary in context of the overall score.
2. Suspected drivers: prompts, topics, and cited sources, each with its evidence.
3. Ranked fixes tied to causes.
4. A monitoring note: recheck after models re-crawl affected sources, and consider `weekly-geo-report` for a standing watch.

If sentiment data is thin, say so and avoid narrating noise as trend.
