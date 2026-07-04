---
name: platform-prompt-strategy
description: >
  Design the tracked prompt portfolio in ChatBakers: which questions to monitor,
  balanced across intents, funnel stages, personas, and markets. Use when planning
  prompt coverage, allocating limited plan capacity, or reviewing whether tracking
  matches the business.
---

# Platform Prompt Strategy

## The premise

ChatBakers measures what you tell it to watch. The prompt portfolio defines the entire measurement surface: a brand can look dominant on a badly chosen portfolio and invisible on a well-chosen one. Since prompts are also the billable unit (Starter 60, Pro 200, Advanced 450 per month), portfolio design is capacity allocation.

## Five question classes

A complete portfolio samples all five:

1. **Discovery**: "best [category] for [audience]", "top [category] tools in [year]". Where AI shapes shortlists; the highest-stakes class.
2. **Comparison**: "[brand] vs [rival]", "[rival] alternatives". Where deals are won or lost.
3. **Use case**: "how to [job the product solves]". Maps visibility to actual buyer problems.
4. **Evaluation**: "is [brand] good for [use case]", "[brand] pricing", "[brand] reviews". Late-funnel confirmation questions.
5. **Category definition**: "what is [category]". Decides whether models frame the category in your terms.

## Allocation guide

For a typical B2B portfolio:

- Roughly 40% discovery and category prompts. This is where AI answers create or destroy pipeline before a buyer ever knows the brand.
- Roughly 35% comparison and use-case prompts.
- Roughly 25% brand evaluation prompts.

The common mistake is inverting this: tracking mostly brand-name prompts, which only measures people who already found you.

## Variants that earn their slot

- **Persona**: "for startups" vs "for enterprise", "for marketers" vs "for developers". Models answer these differently; add 2 or 3 variants of the top discovery prompts.
- **Market**: use the prompt's country setting for geographies that matter commercially; answers differ by market.
- **Phrasing**: only when real users demonstrably ask both ways. Otherwise it is a duplicate burning a slot.

## Portfolio size by maturity

- Starting out: 10 to 20 prompts, weighted to discovery and comparison.
- Operating: 30 to 60, adding use cases, evaluation, and persona variants.
- Full coverage: 60 or more, multi-market and multi-persona, on plans with headroom.

## Review cadence

Quarterly, run `prompt-hygiene`: archive prompts that stopped mattering, merge duplicates, and reclaim capacity. Then extend with `prompt-discovery`, which also reads the platform's own suggested prompts. Prompt text is immutable in ChatBakers, so a rephrase means archive plus create; factor that into how carefully initial phrasing is chosen.

## Signs the portfolio is wrong

- The dashboard score swings wildly week to week: too few prompts, noise dominates.
- Every prompt contains the brand name: top of funnel is unmeasured.
- Zero prompts mention competitors: the most decisive answers are unwatched.
- Prompts read like search keywords ("crm software pricing") instead of assistant questions ("which CRM is cheapest for a 10-person team").
