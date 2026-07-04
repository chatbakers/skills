---
name: prompt-discovery
description: >
  Expand ChatBakers prompt tracking with intent-balanced suggestions and batch
  creation. Use when adding new prompts to monitor, broadening coverage to new
  personas or markets, or reviewing what the current prompt set fails to watch.
---

# Prompt Discovery

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `list_prompts`: current coverage, including `status: "suggested"` for candidates the platform already proposes.
- `list_topics`: thematic structure to slot new prompts into.
- `list_competitors`: rivals worth comparison prompts.
- `create_prompts_batch`: create up to 50 prompts per call, each with text, intent, optional country, and optional topic.

## Billing guard

Tracked prompts are billable monitoring tasks counted against the plan's monthly cap (Starter 60, Pro 200, Advanced 450). Always show the proposed prompts and get explicit user confirmation before calling `create_prompts_batch`, and always confirm when creating more than 5 prompts in one go. Never create prompts silently.

## Workflow

1. Ask for the target category, persona, or market if the request does not specify one.
2. Resolve the website, pull existing prompts (active and suggested), topics, and competitors.
3. Map current coverage across intents and funnel stages, and check the suggested queue first; approving good platform suggestions is cheaper than inventing duplicates.
4. Draft candidate prompts for the uncovered space, phrased the way real users address AI assistants.
5. Present the batch with intent labels and topic assignments, wait for approval, then create with `create_prompts_batch`, passing a top-level `topicId` when all prompts share a topic.

## Prompt mix to cover

- Category discovery: "best [category] for [audience]". The highest-impact class.
- Comparison: "[brand] vs [competitor]", "[competitor] alternatives".
- Use case: "how to [job the product does]".
- Persona and market variants of the strongest discovery prompts: by role, company size, industry, or country (use the `country` field for localized markets).
- Evaluation: "is [brand] worth it", "[brand] pricing", "[brand] reviews".
- Category definition: "what is [category]".

## Rules

- No near-duplicates of existing prompts; check the active list before proposing.
- No vanity prompts ("tell me about [brand]") that produce generic, low-signal answers.
- Every prompt must map to a question a real buyer would ask an assistant.
- Assign the correct intent per prompt (informational, commercial, transactional, navigational); downstream skills rely on it.
- Respect the remaining plan headroom; propose batches the cap can absorb.
