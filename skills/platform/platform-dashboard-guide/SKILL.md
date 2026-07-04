---
name: platform-dashboard-guide
description: >
  Interpret the ChatBakers dashboard: AI Search Score, sentiment, model breakdown,
  top brands, top prompts, and cited domains, and decide what deserves action first.
  Use when reading dashboard numbers, explaining them to stakeholders, or converting
  a dashboard view into priorities.
---

# Platform Dashboard Guide

## AI Search Score

The composite headline metric: how visible and well-represented the brand is across the AI models ChatBakers monitors (ChatGPT, Perplexity, Gemini, Copilot, Grok, and Google AI Overviews). Two reading rules:

- Judge the trend before the level. A modest score climbing beats a good score eroding.
- Judge the level against the prompt portfolio. A high score on 10 brand-name prompts means much less than a moderate score on 60 category prompts. Check the portfolio with `list_prompts` or in the app before celebrating or panicking.

## Best model and the model spread

The dashboard names the model where the brand performs best. The more useful information is usually the spread: strong on ChatGPT but absent from Perplexity means the Perplexity-facing source landscape (its citation habits favor different domains) is uncovered. Treat each weak model as its own mini-project, since different models lean on different sources.

## Sentiment

How favorably models describe the brand when they mention it. Visibility and sentiment fail differently: invisible means models do not know the brand; visible-but-negative means they know it and repeat criticism. The second is more urgent, and `sentiment-check` traces where the tone comes from.

## Top brands

The brands models actually mention on your tracked prompts, which makes this the real competitive set, not the one in the pitch deck. Read it two ways:

- Your position in the list is your share of the conversation.
- Names you do not recognize are market intelligence; add real rivals as tracked competitors so their citations classify.

## Top prompts

Which tracked questions the brand performs on. The valuable reading is the inverse: commercially important prompts missing from the strong list are the content backlog. `content-gap-finder` formalizes this.

## Top cited domains

Where models get their answers for your prompt space. Three-way split:

- Your domain: your extractable content is working.
- Competitor domains: rivals author the category narrative.
- Neutral domains (reviews, listicles, publications): the influence surface open to outreach.

A healthy profile grows the own share while establishing presence on the strongest neutral sources. `citation-analysis` and `offsite-opportunity-finder` operate this.

## A reading order that ends in action

1. Score and trend: is the direction right?
2. Model spread: where specifically is it weak?
3. Top brands: who is winning instead, and is anyone untracked?
4. Top prompts: which commercial questions are lost?
5. Cited domains: whose content do models trust?

Then pick the single worst finding and open the matching skill: `visibility-audit` for a full baseline, `competitor-benchmark` when rivals lead, `content-gap-finder` when prompts are lost, `citation-analysis` when the source mix is bad, `sentiment-check` when tone is the problem. For a standing rhythm, `weekly-geo-report`.

## Beyond monitoring

The app also includes the Content Writer (drafts GEO content from tracked data; pair with `content-brief-generator`) and the Site Audit (flags on-site issues that hurt AI readability). Both turn dashboard findings into production work without leaving the platform.
