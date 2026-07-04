---
name: prompt-hygiene
description: >
  Review and clean up the tracked prompt portfolio in ChatBakers: archive dead
  prompts, spot duplicates, rebalance intents, and free plan capacity. Use for
  quarterly prompt reviews, before adding new prompts on a full plan, or when the
  prompt list has grown stale.
---

# Prompt Hygiene

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `list_prompts`: the portfolio, filterable by status (active, archived, suggested, collecting) and topic.
- `list_topics`: grouping context.
- `get_dashboard`: which prompts actually contribute signal.
- `delete_prompt`: archive a prompt. Historical results are preserved and keep feeding aggregate scores; only future scrapes stop. Prompt text is immutable, so a badly phrased prompt is archived and replaced, never edited.

## Workflow

1. Resolve the website and pull all prompts across statuses, plus topics and the dashboard.
2. Build the review sheet: for each active prompt note its topic, intent, and whether it shows up anywhere in dashboard signal.
3. Flag candidates in four buckets:
   - **Dead**: tracked for a while, contributing no signal, and not strategically necessary.
   - **Duplicate**: same buyer question phrased twice; keep the better-performing phrasing.
   - **Obsolete**: discontinued products, abandoned markets, renamed categories.
   - **Misphrased**: prompts no real user would type; archive and let `prompt-discovery` propose replacements.
4. Present the archive list with reasons and get explicit confirmation before calling `delete_prompt` on each.
5. Report the freed capacity against the plan cap (Starter 60, Pro 200, Advanced 450) and suggest what the recovered slots could track instead.

## Rules

- Archiving is conservative by design here: when in doubt, keep the prompt and note it for the next review.
- Never archive a prompt just because the brand scores badly on it; losing prompts are often the most important ones to keep watching. Archive for irrelevance, not for uncomfortable results.
- Check the suggested queue while reviewing; hygiene and expansion are one motion when capacity frees up.
- Balance the surviving portfolio across intents and funnel stages; a portfolio that is all brand-evaluation prompts is blind at the top of the funnel.

## Output

1. Portfolio summary: counts by status, topic, and intent.
2. Archive candidates with one-line justifications, awaiting confirmation.
3. Duplicates with a keep/archive recommendation per pair.
4. Post-cleanup capacity and a pointer to `prompt-discovery` for refilling it.
