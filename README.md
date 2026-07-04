# ChatBakers Skills

Agent skills for AI search visibility (GEO/AEO) and the [ChatBakers](https://chatbakers.com/) platform. Compatible with any agent that supports the [Agent Skills](https://agentskills.io) spec, including Claude Code, Cursor, and Codex.

## Install

```bash
npx skills add chatbakers/skills
```

Select the skills you need and the agents to install them on.

## What's inside

### GEO strategy

Playbooks for earning visibility, citations, and recommendations in AI search.

- [geo-content-optimization](skills/geo/geo-content-optimization/SKILL.md): Make pages quotable, classifiable, and citable by AI models.
- [geo-offsite-authority](skills/geo/geo-offsite-authority/SKILL.md): Earn mentions on the third-party sources AI models trust.
- [geo-programmatic-pages](skills/geo/geo-programmatic-pages/SKILL.md): Ship comparison, alternatives, integration, and glossary pages at scale.
- [geo-zero-click-recovery](skills/geo/geo-zero-click-recovery/SKILL.md): Respond when AI answers absorb clicks that used to reach your site.

### ChatBakers MCP

Workflows that run on live ChatBakers data through the MCP server.

- [setup-chatbakers-mcp](skills/mcp/setup-chatbakers-mcp/SKILL.md): Connect and verify the ChatBakers MCP server.
- [visibility-audit](skills/mcp/visibility-audit/SKILL.md): Baseline health check on AI Search Score, sentiment, and model coverage.
- [competitor-benchmark](skills/mcp/competitor-benchmark/SKILL.md): Compare your brand against tracked competitors across models.
- [citation-analysis](skills/mcp/citation-analysis/SKILL.md): Understand which sources AI models cite and where you are missing.
- [offsite-opportunity-finder](skills/mcp/offsite-opportunity-finder/SKILL.md): Build an outreach target list from competitor citations.
- [content-gap-finder](skills/mcp/content-gap-finder/SKILL.md): Find prompts where weak visibility points to missing content.
- [content-brief-generator](skills/mcp/content-brief-generator/SKILL.md): Turn a weak prompt into a writer-ready GEO brief.
- [geo-action-plan](skills/mcp/geo-action-plan/SKILL.md): Convert ChatBakers data into a prioritized action list.
- [prompt-discovery](skills/mcp/prompt-discovery/SKILL.md): Expand tracked prompt coverage with intent-balanced suggestions.
- [prompt-hygiene](skills/mcp/prompt-hygiene/SKILL.md): Review, archive, and rebalance the tracked prompt portfolio.
- [topic-organization](skills/mcp/topic-organization/SKILL.md): Structure prompts into topics, manually or with generated suggestions.
- [sentiment-check](skills/mcp/sentiment-check/SKILL.md): Read sentiment signals and identify what drives them.
- [weekly-geo-report](skills/mcp/weekly-geo-report/SKILL.md): Produce a short week-over-week GEO status update.

### Platform

Guides for working inside the ChatBakers app.

- [platform-onboarding](skills/platform/platform-onboarding/SKILL.md): Set up a new website in ChatBakers from zero to flowing data.
- [platform-prompt-strategy](skills/platform/platform-prompt-strategy/SKILL.md): Decide which prompts to track and why.
- [platform-dashboard-guide](skills/platform/platform-dashboard-guide/SKILL.md): Read the dashboard and decide what to act on first.

## Skill format

Every skill is a folder containing a `SKILL.md` that follows the [Agent Skills spec](https://agentskills.io/specification):

```
skills/<category>/<skill-name>/
  SKILL.md          # YAML frontmatter (name, description) + instructions
  references/       # Optional supporting docs
```

Contributor conventions live in [CLAUDE.md](CLAUDE.md).

## License

MIT. See [LICENSE](LICENSE).
