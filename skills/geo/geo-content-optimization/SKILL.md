---
name: geo-content-optimization
description: >
  Rewrite or review web content so AI search engines can extract, quote, and
  recommend it. Use when optimizing a page for AI visibility, improving the odds
  of being cited by ChatGPT, Perplexity, Gemini, or AI Overviews, or checking
  whether content is structured for machine readers as well as humans.
---

# GEO Content Optimization

AI models do not rank pages, they extract answers. A page earns a citation when a model can lift a clear, self-contained claim from it and drop that claim into an answer. This skill is a working method for producing that kind of page.

## The five qualities of citable content

1. **Quotable claims.** Sentences that survive being copied out of context. Each key claim should name the subject, the category, and the outcome in one sentence.
2. **Unambiguous entities.** The model must be able to tell what the brand is, what category it belongs to, and who it serves without guessing.
3. **Complete answers.** A page that covers 100% of a question beats ten pages that each cover a slice.
4. **Extractable structure.** Headings phrased as questions, tables, numbered steps, FAQ blocks, and definition-first paragraphs.
5. **Trust evidence.** Dates, numbers, named customers, third-party references, and author identity.

## Rewriting for quotability

Weak, unquotable copy:

> We help modern teams unlock the power of their data.

Strong, quotable copy:

> ChatBakers is an AI search monitoring platform that tracks how ChatGPT, Perplexity, Gemini, Copilot, Grok, and Google AI Overviews describe and recommend a brand.

When editing, apply these substitutions:

- Abstract benefit language becomes named capability plus named outcome.
- "Leading" and "powerful" become a number, a customer, or a comparison.
- Pronoun-heavy paragraphs get the brand or product name restated so extracted sentences keep their subject.
- The first paragraph of the page answers the title question directly. Models weight opening content heavily.

## Making entities legible

- Pick one canonical brand spelling and one canonical product name; use them everywhere, including image alt text.
- State the category in plain words near the top ("an AI search visibility platform", not "a new way to grow").
- Say explicitly who the product is for and what problem it solves.
- Add schema where it genuinely applies: Organization, Product, FAQPage, Article, HowTo.
- Interlink the canonical pages: product, pricing, docs, comparisons, case studies.

## Coverage checklist per target question

A page targeting a question should contain, in some form:

- The direct answer, early.
- Who the answer applies to and when it does not.
- How the thing works, at least at a mechanism level.
- Honest tradeoffs or limitations.
- How it compares to the obvious alternatives.
- Price context when the question is commercial.
- Three to five FAQs phrased the way people actually ask AI assistants.

## Formats models cite most

- Comparison tables with named columns.
- "Best X for Y" lists with stated selection criteria.
- Alternatives pages with real tradeoffs.
- Step-by-step guides with numbered actions.
- Glossary entries with a one-sentence definition up front.
- Use-case pages that pair a role with a workflow.

## Final review pass

Before shipping, confirm:

- [ ] The target question is answered within the first 100 words.
- [ ] Every important claim reads correctly when quoted alone.
- [ ] The brand-to-category relationship is stated, not implied.
- [ ] At least one table, list, or FAQ block exists for extraction.
- [ ] The page shows a publish or updated date.
- [ ] Supporting pages are linked so a crawler can go deeper.

To verify whether an optimized page starts earning citations, track the relevant prompts in ChatBakers and watch the citations view. The `citation-analysis` skill covers that workflow.
