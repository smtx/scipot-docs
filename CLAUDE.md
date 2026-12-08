# CLAUDE.md — scipot-docs

This file gives AI coding assistants (Claude Code, Cursor, etc.) the context they need to work on this repo without making the docs worse.

## Repo purpose

This is **scipot-docs** — the public developer documentation for SciPot, published at **docs.scipot.ai** via Mintlify (hosted, free tier). The API itself lives in `scipot-core` (separate repo). Per-endpoint reference is auto-imported from `https://api.scipot.ai/openapi.json`; this repo contributes the surrounding meta pages (Welcome, Big Picture, Get Started, Guides, Trust Mechanics, Comparisons, API Surface, Errors, Versioning, Changelog) plus the Mintlify config.

Sister surface: **scipot.ai** (the marketing landing) lives in the `scipot-landing` repo and shares the same design system.

## Design system — read first

**Before editing any user-facing surface (MDX pages, `docs.json`, copy, layout), read [DESIGN.md](DESIGN.md).**

DESIGN.md (v2, 2026-10-09, "The page is a Knowledge Pot", the system of the investor pitch) is the source of truth for:

- Typography (Bricolage Grotesque for display; DM Sans body; JetBrains Mono for code, labels AND all numeric trust signals)
- Colour (paper and ink, light by default with a derived dark theme; colour only for POT Score levels and gaps; `docs.json` primary is ink)
- Layout (no radius, no shadows, rules instead of boxes; Mintlify's sidebar and TOC kept)
- Voice rules (builder voice; forbidden vocabulary list; canonical lines)
- Components: fact rows and gap rows, rendered in MDX with `<Fact>` / `<Gap>` from `snippets/fact.jsx` (`import { Fact } from '/snippets/fact.jsx';`), styled by `style.css`
- Anti-patterns (the slop blacklist: no purple, no gradients, no icon-card grids, no emoji)

Any change that deviates from DESIGN.md needs an explicit decision in the user's chat and an entry in DESIGN.md's "Decisions log" section before shipping.

## Stack

- **Platform:** Mintlify (free tier, hosted)
- **Format:** MDX (markdown + JSX components like `<CardGroup>`, `<Card>`, `<Steps>`, `<Tabs>`)
- **Reference source:** `https://api.scipot.ai/openapi.json` (auto-imported by Mintlify)
- **Domain:** `docs.scipot.ai` via CNAME
- **Analytics:** PostHog, loaded by `cookie-banner.js` (the consent banner) after the visitor's choice; `integrations.cookies` in `docs.json` (a `key` and deliberately no `value`) keeps Mintlify's own analytics off until `cookie-banner.js` tells it, through a small `window.Osano.cm`, that the visitor accepted. There is no `integrations.posthog`.

## Local development

```bash
# Node 22 LTS or 20 LTS required (Node 25+ is NOT supported by Mintlify CLI)
nvm use 22
npx mint@latest dev
# http://localhost:3000

# The check CI runs on every PR: page compilation + internal links.
npx mint@latest broken-links
```

There is no unit-test framework here — the repo is MDX and one config file.
`broken-links` is the equivalent gate, enforced by `.github/workflows/docs-check.yml`
because merging to `main` deploys straight to docs.scipot.ai.

## File structure

```
docs.json                       # Mintlify config — nav, theme colors, fonts, OpenAPI source, anchors
style.css                       # Theme overrides from DESIGN.md v2 (radius 0, rules, mono labels, fact rows)
snippets/fact.jsx               # <Fact> and <Gap> components
welcome.mdx                     # Hero / Welcome
big-picture/                    # Why / How different / When to use SciPot
get-started/                    # Quickstart + Authentication
trust-mechanics/                # POT Score & Provenance / Constitution / Curators / Contradictions
comparisons/                    # vs Mem0 / Zep / OpenAI File Search
api-reference/                  # Introduction / API Surface / Errors / Versioning
guides/                         # Writing a Constitution / Context Attachments / Extraction Profiles / Extraction Preview / PII
changelog.mdx                   # Release notes — one entry per API version
logo/                           # Brand assets (light/dark/favicon)
images/                         # Diagrams, OG images
DESIGN.md                       # ← design system source of truth (READ FIRST)
README.md                       # public-facing repo overview
.github/workflows/              # docs-check.yml — the broken-links gate on every PR
.gitignore
```

## Common edit patterns

### Adding or updating a page

1. Read DESIGN.md voice section first. Match the register (builder voice; no forbidden vocabulary; numbers in prose).
2. Add the page's MDX file at the right path.
3. Register it in `docs.json` under `navigation`.
4. If it shows a fact, score, or source, render it with `<Fact score={…} title="…" source="…" />` (and `<Gap>` for an open question). Never hand-draw a score.
5. `npx mint@latest dev` to verify rendering before commit.
6. `npx mint@latest broken-links` — the same check CI runs on the PR.

### Updating per-endpoint API reference

Don't edit MDX. Update the FastAPI route's `description=` / `summary=` / `examples=` in [scipot-core](#) and redeploy. Mintlify will auto-re-import from `openapi.json` on next docs build.

### Changing colors, fonts, or anything visual

Don't. Without first updating DESIGN.md and getting explicit user approval. The design system is a coherent whole — changing one token without considering the others creates drift.

## Voice — quick reminders

- Use numbers in prose ("POT Score 0.85" not "high confidence")
- Lead with claims that can be falsified
- Cite mechanism, not benefit
- No forbidden vocabulary (delve, robust, comprehensive, leverage, empower, seamless, intuitive, powerful, cutting-edge, enterprise-grade, AI-powered, intelligent, pivotal, foster, showcase, fundamental, significant, furthermore, moreover, additionally — full list in DESIGN.md)
- Builder talking to builder, never consultant to client

## Skill routing

When the user's request matches an available gstack skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Visual changes / brand decisions → invoke `/design-consultation` or `/plan-design-review`
- QA after a docs edit → invoke `/qa-only` or `/qa`
- Ship a PR → invoke `/ship`
- Test the site visually post-deploy → invoke `/design-review`
- Investigate a render bug → invoke `/investigate`

---

*This file is loaded into every AI assistant session that opens this repo. Keep it accurate; if a rule changes, update both this file and DESIGN.md.*
