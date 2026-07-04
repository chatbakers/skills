---
name: citation-analysis
description: >
  Analyze which sources AI models cite when answering tracked prompts in ChatBakers:
  own domain vs competitor vs neutral sources. Use when investigating why models cite
  certain domains, why the brand's own pages are not cited, or which sources to
  optimize or pursue for GEO.
---

# Citation Analysis

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `list_citations`: the citation dataset. Filter with `category` set to `own` (the brand's domain), `competition` (competitor domains), or `neutral` (third-party sources), plus `isPinned` and pagination (`page`, `perPage` up to 200).
- `get_dashboard`: top cited domains in context of score and prompts.
- `list_competitors`: needed to interpret the competition category correctly.

## Workflow

1. Resolve the website.
2. Pull citations in all three categories. Paginate until the picture is complete or the user's question is answered.
3. Compute the mix: what share of citations are own, competition, and neutral.
4. Within `own`, identify which of the brand's pages earn citations, since those pages reveal what models find quotable on the domain.
5. Within `competition` and `neutral`, rank domains by how often they appear.
6. Check pinned citations first if the user has flagged sources in the app; pins signal what they already care about.

## Analysis rules

- The own-to-competition ratio is the headline: a citation profile dominated by competitor sources means models are learning the category from rivals.
- Neutral sources are the opportunity surface, not noise. A review site or listicle cited often in the category is a candidate for inclusion outreach.
- When the own category is nearly empty, diagnose before prescribing: either the site's content is not extractable (fix with `geo-content-optimization`) or the content does not exist (`content-gap-finder`).
- Competitors without a configured domain contaminate the analysis because their citations cannot classify; flag them and suggest `update_competitor`.

## Output

1. Citation mix summary: own vs competition vs neutral, with counts.
2. Top cited own pages and what makes them work.
3. Top competitor-carrying domains.
4. Top neutral domains worth pursuing.
5. Concrete moves: pages to optimize, sources to target, competitor domains to configure.
6. Handoffs: `offsite-opportunity-finder` to turn neutral and competition sources into an outreach list, `content-brief-generator` to fill onsite gaps.

If the citation set is empty, the tracked prompts have not collected cited answers yet; recommend verifying prompt coverage and waiting for scrape cycles rather than inventing findings.
