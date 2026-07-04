---
name: topic-organization
description: >
  Structure ChatBakers prompts into topics, manually or with platform-generated
  suggestions, and keep the topic tree meaningful. Use when organizing a messy
  prompt list, setting up topics for a new website, or when reports need
  theme-level rollups.
---

# Topic Organization

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `list_topics` and `list_prompts`: current structure and what sits outside it.
- `create_topic`: add a topic with a name and description.
- `update_topic`: rename or re-describe a topic without touching historical data.
- `delete_topic`: archive a topic; its prompts stay active and keep scraping, only the label disappears from the active list.
- `generate_topics`: enqueue platform-side topic generation as an async job; poll `get_job_status` until it reports completed or failed. Consumes generation quota, so confirm intent before calling.
- `create_prompts_batch`: assign topics to new prompts at creation, via per-prompt `topicId` or a batch-level default.

## Why topics matter

Topics are the reporting unit between individual prompts and the whole website. Content gaps cluster by topic, weekly reports read better by topic, and a topic whose prompts all underperform points at one missing asset rather than many. Untopiced prompts are invisible to that analysis.

## Workflow

1. Resolve the website, pull topics and all prompts.
2. Diagnose: how many prompts lack a topic, which topics are empty or overloaded, which names no longer describe their contents.
3. Choose the method:
   - **Generated**: for a large unorganized prompt set, offer `generate_topics` (confirm first, it consumes quota), poll the job, then review the result.
   - **Manual**: for targeted fixes, propose a topic tree mirroring how the business thinks (product lines, personas, funnel stages, markets) and create with `create_topic`.
4. Existing prompts cannot be reassigned through this MCP surface; note which prompts belong where, and apply assignments in the app or when recreating prompts. New prompts get their topic at creation time.
5. Clean up: rename unclear topics with `update_topic`, archive dead ones with `delete_topic` (safe for the prompts inside).

## Rules

- Aim for 5 to 12 topics for a typical website; beyond that, rollups stop summarizing.
- Topic names should answer "what business question does this group measure", not repeat prompt phrasing.
- Give every topic a description; other skills and teammates rely on it to place new prompts correctly.
- Archiving a topic is reversible in spirit (prompts survive), but confirm with the user anyway when the topic still contains active prompts.
