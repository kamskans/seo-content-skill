# SEO Content Skill

A tool-agnostic Claude / multi-agent skill for planning and writing SEO
content that ranks **without** tripping Google's spam policies.

## Install in one command

```bash
npx skills add kamskans/seo-content-skill
```

Works in Claude Code, Cursor, Cline, Continue, and
[40+ other agents](https://github.com/vercel-labs/skills#supported-agents).
After install, just describe the task:

> *"Turn this Ahrefs keyword export into a prioritised blog plan and draft
> the first three posts."*

## What it does

Teaches an agent the safe organic-search workflow and the hard rules that
keep a site from being demoted or deindexed:

- **Google-policy guardrails first** — scaled-content-abuse, helpful-content
  / people-first, E-E-A-T (Experience), and anti-fabrication rules, written
  as constraints an agent must honour.
- **The workflow** — keyword research → intent mapping → prioritised content
  plan → drafting the best answer for the query → on-page optimisation →
  internal linking → measuring in Google Search Console → iterating.
- **Page archetypes** — how-to, listicle, "best X", comparison / "X
  alternative", glossary, pillar/hub — each matched to search intent.
- **A pre-publish gate** — a checklist every page must pass before shipping,
  so volume never turns into thin-content risk.

It is organic-search-only (not paid ads, social, or email) and has no
product dependency, so any agent can apply it to any site.

## Skill contents

```
skills/seo-content/
└── SKILL.md
```
