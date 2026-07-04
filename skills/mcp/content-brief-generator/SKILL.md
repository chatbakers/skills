---
name: content-brief-generator
description: >
  Turn a weak prompt, topic, or visibility gap from ChatBakers into a writer-ready
  GEO content brief backed by citation evidence. Use when a content gap needs to
  become an assignment a writer or the ChatBakers Content Writer can execute.
---

# Content Brief Generator

## Prerequisites

The ChatBakers MCP server must be connected (endpoint `https://app.chatbakers.com/mcp` with a `cbk_live_` bearer key). Run `setup-chatbakers-mcp` first if any tool call fails.

## Tools

- `list_websites`: resolve the website.
- `list_prompts`: locate the target prompt and its intent.
- `list_topics`: neighboring prompts in the same topic, which the piece should also serve.
- `list_citations`: what models currently cite for the space the brief targets.
- `get_dashboard`: competitive context (top brands, top cited domains).

## Workflow

1. Ask which prompt, topic, or gap the brief should target if not already specified. When the request is vague, run `content-gap-finder` logic first and propose candidates.
2. Resolve the website and locate the target prompt, noting its stored intent (informational, commercial, transactional, navigational).
3. Pull sibling prompts from the same topic; a good asset usually answers a family of questions, not one.
4. Pull citations to identify the pages currently winning this space. These define the format to match and the standard to beat.
5. Draft the brief. Writing happens in the brief's voice: instructions to a writer, not strategy commentary.

## Brief format

Every brief contains:

- **Target prompt and intent**, plus the sibling prompts the piece should also cover.
- **Recommended format**: comparison, guide, glossary entry, listicle, use-case page, matched to intent.
- **Working title** and suggested URL slug.
- **Reader and job to be done**: who asks this and what they decide with the answer.
- **Required sections** as an ordered heading outline.
- **Claims to make**, each backed by evidence available to the writer; never instruct a writer to assert what cannot be supported.
- **Questions to answer verbatim**, phrased the way users ask assistants, for the FAQ block.
- **Competing pages** from the citation data, with one line each on what to match and what to exceed.
- **Internal links** to and from the new piece.
- **Acceptance checklist**: direct answer in the first 100 words, quotable claims, entity clarity, at least one table or list, visible dates, FAQ schema.

## Rules

- Do not invent competitor facts, statistics, or citation sources; every factual input in the brief traces to tool output or user-provided material.
- Match depth to intent: a definition prompt needs precision, a commercial prompt needs comparison and proof.
- The brief must be executable by someone with no access to ChatBakers, so include the data, not references to it.
- If the user wants the content drafted too, write it applying `geo-content-optimization`, or hand the brief to the Content Writer in the ChatBakers app.
