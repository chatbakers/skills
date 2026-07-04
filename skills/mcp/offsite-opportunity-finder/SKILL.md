---
name: offsite-opportunity-finder
description: >
  Build a ranked outreach target list from ChatBakers citation data: third-party pages
  and domains that AI models cite for the category or for competitors but not for the
  brand. Use when planning inclusion outreach, review site strategy, listicle updates,
  or PR aimed at AI visibility.
---

# Offsite Opportunity Finder

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `list_citations` with `category: "competition"`: sources currently carrying competitor mentions.
- `list_citations` with `category: "neutral"`: category sources not yet associated with any tracked brand.
- `list_citations` with `category: "own"`: baseline of where the brand already appears.
- `list_competitors`: context for reading the competition category.

## Workflow

1. Resolve the website and pull the competitor list.
2. Pull competition-category citations: every domain here is proven to influence AI answers in the category while promoting a rival.
3. Pull neutral-category citations: these domains influence answers without belonging to anyone, the cheapest wins available.
4. Pull own-category citations to avoid recommending sources where the brand is already present.
5. Deduplicate to the domain level, then keep page-level detail for the top targets, since outreach happens to a page and its author, not to a domain.
6. Rank by frequency of citation, domain credibility, and feasibility of inclusion (a review platform accepts vendors; a news article from 2024 may never update).

## Output

Produce a target table, one row per opportunity:

| Page or domain | Cited how often | Carries which competitors | Suggested inclusion angle | Effort | Priority |

Follow with:

- The three highest-value targets and a concrete first step for each (create profile, pitch correction, request inclusion, contribute data).
- A measurement note: after outreach lands, the same `list_citations` pull shows whether the source starts carrying the brand.

## Rules

- Recommend only legitimate inclusion: real profiles, honest pitches, disclosed affiliation. No fake reviews, no undisclosed placements, no link schemes.
- Prefer pages models already cite over pages someone hopes they will cite.
- When the data cannot confirm a domain carries competitors, present it as a category source, not a competitor gap.
- Keep the list short and ranked; ten prioritized targets beat fifty unranked ones.
