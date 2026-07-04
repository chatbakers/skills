---
name: platform-onboarding
description: >
  Set up a new website in ChatBakers from scratch: account, website, tracked prompts,
  topics, competitors, and verification that data flows. Use when onboarding a new
  brand or client to ChatBakers or troubleshooting a setup that shows no data.
---

# Platform Onboarding

## Account and website

1. Register at [app.chatbakers.com](https://app.chatbakers.com/register). A trial does not require a call.
2. Add the website to monitor: the brand's primary domain, with the brand name spelled exactly as it should be recognized in AI answers.
3. Agencies onboarding a client: create the client as its own organization, so an agency key with the `X-Client-Org-Slug` header can address it cleanly later.

## First tracked prompts

Prompts are the questions ChatBakers asks AI models on a monitoring schedule. They are the unit everything else builds on, and they count against the plan cap (Starter 60, Pro 200, Advanced 450), so start deliberately:

- 10 to 20 prompts is a sound starting portfolio.
- Cover discovery ("best [category] for [audience]"), comparison ("[brand] vs [rival]", "[rival] alternatives"), and evaluation ("is [brand] good for [use case]").
- Set the correct intent on each prompt and the country for localized markets.
- The full selection method lives in `platform-prompt-strategy`.

## Topics

Group prompts into 5 to 12 topics that mirror how the business thinks: product lines, personas, or funnel stages. Topics power theme-level reporting later. ChatBakers can also generate a topic structure from the tracked prompts (this consumes generation quota). Details in `topic-organization`.

## Competitors

Add 3 to 5 direct competitors by brand name, with their domains. The domain matters: it is what lets ChatBakers classify citations as competitor-owned and render logos correctly. ChatBakers also surfaces brands that models mention alongside yours, so expect to add competitors you did not think of after the first data arrives.

## Verify data flows

Give the first scrape cycles 24 to 48 hours, then confirm:

- The dashboard shows an AI Search Score and per-model results.
- Prompts show collected responses rather than a collecting status.
- The citations view is populating.
- Competitors show mention data.

A section still empty after 48 hours usually means too few prompts, a mistyped brand name, or a competitor without a domain.

## Connect an agent

To work with the data through Claude Code, Cursor, or another agent, set up the MCP server: `setup-chatbakers-mcp`. Create the API key under Settings, then API keys, and store it at creation, since it is shown once.

## First analysis loop

1. `visibility-audit` for the baseline.
2. `competitor-benchmark` to see the starting position.
3. `content-gap-finder` for the first content backlog.
4. `weekly-geo-report` as the standing rhythm from week two onward.
