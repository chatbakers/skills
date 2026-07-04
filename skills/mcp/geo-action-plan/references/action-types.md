# Action types and severity definitions

Classification reference for `geo-action-plan`.

## Types

- `CONTENT_CREATION`: a relevant prompt has no supporting asset on the site. Build a new page.
- `CONTENT_OPTIMIZATION`: an asset exists but models do not cite it. Improve extractability, coverage, or freshness.
- `CITATION`: the citation mix skews toward competitor or neutral sources. Pursue inclusion on specific external pages, or configure competitor domains so classification is accurate.
- `COMPETITIVE`: a rival measurably outperforms the brand on specific prompts or models, or an unmonitored brand keeps appearing in answers.
- `MONITORING`: coverage itself is the problem. Missing prompts, missing intents, missing competitors, or unorganized topics.

## Severity

- `critical`: the brand is effectively invisible on commercially important prompts, or tracking is so thin that no reliable measurement exists.
- `high`: competitors clearly lead on high-intent prompts, the own-citation share is marginal, or a weak model covers a key market.
- `medium`: optimization opportunities on partially covered prompts, uneven model performance, or topic-level soft spots.
- `low`: expansion ideas, nice-to-have assets, minor hygiene like renaming topics or merging competitor variants.

## Evidence standard

An action is valid only with tool-backed evidence: the metric or item, its value, and where it came from (dashboard section, prompt, citation category, competitor entry). Delete any action that cannot cite its evidence.
