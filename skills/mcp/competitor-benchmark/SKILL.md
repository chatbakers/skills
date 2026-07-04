---
name: competitor-benchmark
description: >
  Benchmark a brand against tracked competitors in ChatBakers: mention share, model
  coverage, and citation presence. Use when comparing AI visibility with specific
  rivals, checking share of voice in AI answers, or finding models and prompts where
  competitors win.
---

# Competitor Benchmark

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `list_competitors`: tracked competitors. Default grouped view merges brand name variants the user consolidated in the app; use `view: "flat"` only when auditing the raw rows.
- `get_dashboard`: top brands by mention share, best model, top prompts, top cited domains.
- `list_citations` with `category: "competition"`: sources where competitors are cited.
- `list_prompts`: which prompts the comparison plays out on.

## Workflow

1. Resolve the website and pull the grouped competitor list.
2. Pull the dashboard and read the top brands section as the share-of-voice table: where does the brand rank among the names models actually mention.
3. Pull competitor-category citations to see which external sources carry rival mentions.
4. Cross-reference with tracked prompts: identify the prompts where competitor names appear in answers and the brand does not.
5. If the user names a competitor that is not tracked yet, offer to add it with `add_competitor` (confirm name and domain with the user first).

## Analysis rules

- Compare against the grouped competitor entities, not raw name variants, or share numbers will be fragmented.
- Distinguish overall dominance from model-specific dominance; a rival that owns one model is a different problem than one that leads everywhere.
- A competitor appearing in the top brands list without being configured as a competitor is itself a finding: the market sees a rival the user does not track.
- Base source claims on the citations data; never guess where a competitor's visibility comes from.
- Flag auto-discovered competitors that lack a domain, since their citations cannot classify correctly until one is set (`update_competitor` fixes this).

## Output

1. Share-of-voice ranking: the brand and each competitor by mention presence.
2. Model map: who wins where, and the brand's weakest model.
3. Citation source comparison: domains that mention rivals but not the brand.
4. Untracked threats: brands models mention that are missing from the competitor list.
5. Ranked opportunities, each tied to a prompt, model, or source from the data.
6. Suggested follow-ups: `offsite-opportunity-finder` for the source gaps, `content-gap-finder` for the prompt gaps.

If no competitors are configured, say so and offer to add 3 to 5 with `add_competitor` after user confirmation.
