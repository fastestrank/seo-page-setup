---
name: seo-page-setup
description: Set up and run a reusable 4-phase on-page SEO, page-level CRO, content writing, and in-content media pipeline for any website project. Use when the user asks for a one-page SEO setup, wants to combine keyword mapping, SEO outlines, CRO, copywriting, and images with alt text in one go, wants to bootstrap shared content pipeline files (brand-and-cro, keyword-map, image-guidelines) with route parity checks, or wants to run a 1-page pilot and batch-update landing, commercial, location, topic, tool, or resource pages.
---

# SEO Page Setup

Run on-page SEO, page-level CRO, copywriting, and in-content media as one unified 4-phase pipeline for any website project, backed by three shared context files and automated drift checks.

## When to Use

- Setting up a repeatable one-page SEO and CRO production workflow for a new or existing website.
- Auditing, writing, or upgrading individual landing, commercial, location, topic, tool, or resource pages across keywords, outline, CRO, copy, and visuals in one pass.
- Replacing scattered or drifted SEO briefs, copy rules, and image specs with a single registry-synced pipeline.
- Running a 1-page pilot to calibrate rules before batch-updating the rest of a site.

## Pipeline Modes

Choose the mode that matches where the project is:

- **`bootstrap` (First-Time Project Setup):** Inspect the repository, lock business/CRO decisions with the user, create the 3 shared context files in `docs/content-pipeline/`, wire a route/keyword parity check and applied-route release guard, and run a 1-page pilot on one core commercial URL.
- **`spec-first` (Pilot and High-Stakes Review):** Run Phases 1-4 and save a full page spec to `docs/content-pipeline/specs/<slug>.md`. Pause for user approval before editing production page code.
- **`direct-apply` (Single-Pass Batch Rollout):** Run Phases 1-4 sequentially in memory and update the target page code directly in one pass without creating dozens of stale spec files. Emit an external media brief only when a new raster asset or real photograph is required.

## Mode 1: Bootstrapping a Project

Read `references/templates.md` for starter schemas and file templates before scaffolding.

1. **Audit existing truth and surface conflicts first:** Inspect the live route registry or sitemap, design tokens/palette, pricing/offer constants, and any legacy briefs. Flag contradictions (stale URLs, mixed offer labels, conflicting review policies, outdated visual palettes) before writing new standards.
2. **Lock ambiguous business rules:** Ask concise, direct questions only for unconfirmed decisions that affect every page (canonical offer wording, primary/secondary CTA labels, verified proof/review policy, and compliance/pricing/address boundaries).
3. **Create the 3 shared context files under `docs/content-pipeline/`:**

   - `brand-and-cro.md`: Audience, voice, canonical offer, CTA rules, verified proof policy, compliance/pricing/NAP guardrails, banned AI tells, and `page_type`-conditional CRO templates.
   - `keyword-map.json`: One entry per live indexable route synced 1:1 with the project's route registry or sitemap.
   - `image-guidelines.md`: Brand palette, format and size budget, preferred aspect ratios, asset sourcing hierarchy, file naming convention, and accessible alt-text rules.

4. **Enforce the no-guessing keyword rule:** Never invent unverified keywords across an entire site silently. Populate `primary_keyword` and `secondary_keywords` only for routes backed by existing keyword docs, Search Console, or keyword tools. Mark unresearched routes `"status": "needs_keyword_research"` (with empty keyword fields), and mark legal or index-only pages `"status": "not_applicable"`. If the domain is brand new with zero Search Console data and the user explicitly asks for seed mapping, tag those entries clearly in `keyword_source` so they can be replaced post-indexing.
5. **Add automated drift prevention:**

   - **Keyword parity test:** Verify 1:1 URL coverage against live indexable routes, valid `page_type`/`status`/`search_intent`, unique `primary_keyword` across routes, zero overlap between `secondary_keywords` and any `primary_keyword` or `must_not_compete_with` route, and live non-self internal link targets.
   - **Applied-route release guard:** Scope automated HTML checks to routes marked `"status": "applied"` in `keyword-map.json` so completed pages cannot regress (strictly `h1 === 1`, zero retired offer strings, zero forbidden punctuation/placeholders, and compliance isolation) without blocking builds on untouched pages.

6. **Validate via 1-page pilot (skip synthetic prompt TDD):** Do not waste tokens running synthetic subagent TDD loops on skill prompts. Pick one core commercial page, run `spec-first`, review the output with the user, fold any rule fixes back into `brand-and-cro.md` or the skill, apply the pilot, verify build and tests, then switch to `direct-apply` for batch rollout.

## Mode 2: The 4-Phase Page Execution Pipeline

Always read `docs/content-pipeline/brand-and-cro.md`, `docs/content-pipeline/keyword-map.json`, `docs/content-pipeline/image-guidelines.md`, and the target page's live source code before starting. Execute phases in strict order; do not write copy before Phases 1 and 2 are locked.

### Phase 1: SEO and Outline Lock

1. **Check keyword readiness:** Look up the route in `keyword-map.json`. If `status === "needs_keyword_research"` and no target keyword was supplied for this run, stop and request keyword intake before drafting.
2. **Lock metadata and heading scope:**

   - `<title>`: 50-60 characters, includes `primary_keyword`, unique sitewide.
   - `<meta description>`: 140-155 characters, states audience, core value, and clear next step.
   - `<h1>`: Strictly one `<h1>` per page matching `<title>` and `primary_keyword` scope with no mismatched modifiers.
   - Self-referencing canonical URL and matching Open Graph metadata.

3. **Lock structure and links:** Define the complete `H1 -> H2 -> H3` outline, required JSON-LD schema types for the route, and exact internal link placement. Route adjacent intents explicitly to every sibling URL in `must_not_compete_with`, and never self-link a page to itself in cards or breadcrumbs.

### Phase 2: CRO Section Blueprint (Conditional on `page_type`)

Adapt conversion architecture to the route's `page_type` in `keyword-map.json` so sales blocks never clutter utility or legal pages:

- **`commercial` | `money` | `location` | conversion `core` and `trust`:** Build a full conversion blueprint. List existing page friction points first, then assign a conversion job to every section: mobile above-the-fold 5-second clarity check (H1, direct answer under 40 words, price or price path, proof, max 2 hero CTAs), fit/scope cards, methodology or offer clarity, pricing/next-step module, verified proof placed adjacent to CTAs, 4-6 concise objection FAQs, focused cross-links (avoid 10+ link walls right above the final CTA), and a bottom CTA band.
- **`topic` | `resource` | `tool` | directory/index:** Build a utility-first blueprint. Put the interactive tool, formula/reference table, or direct worked answer immediately above the fold, avoid multi-button sales walls, and include one contextual CTA bridging to the matching commercial or booking page.
- **`policy` (privacy, terms, refund, legal):** Skip Phase 2 CRO blocks completely. Use clean scannable headings, exact verified policy terms, and zero promotional CTA bands.

### Phase 3: Copywriting and Editorial Quality Gate

Draft complete section-by-section copy against Phases 1 and 2, then audit every line against `brand-and-cro.md`:

- **Offer consistency without robotic repetition:** Use the locked canonical offer wording and retire old synonyms across metadata, page body, forms, and tooltips. State the full offer pitch only in key conversion anchors (hero, pricing/offer block, and bottom CTA band); never repeat the full pitch verbatim in consecutive sections or across FAQs and CTA bands.
- **No duplicate credential blocks:** Do not repeat full author/company credentials in both the hero intro and an adjacent bio strip directly below it.
- **Dynamic data over hardcoded numbers:** Import prices, review counts, dates, and brand facts from shared constants/data files rather than hardcoding figures into prose. Watch out for double modifiers (such as `"over 10+"`).
- **Clean, human prose:** Eliminate em dashes, en dashes, formulaic `"not X but Y"` contrasts, repetitive 3-item `"A, B, and C"` list cadence (stick to 1-2 concrete specifics per card or line), throat-clearing openers, and generic buzzwords.
- **Domain and compliance accuracy:** Verify factual accuracy for the niche (technical notation, current syllabus/standards, exact pricing/currency/location isolation, and minimum visible word depth if configured).

### Phase 4: In-Content Media and Alt-Text Spec (Actionable)

Apply `image-guidelines.md` to every section:

- **Visual Rhythm Rule:** Never ship more than 2 plain prose sections in a row without a visual anchor (icon-led cards, code-native diagram, comparison table, or optimized image).
- **Lowest-friction sourcing order:**

  1. **Reuse existing approved assets first:** Wire approved images, real portraits, icon sets, and existing visual components before creating anything new.
  2. **Build code-native SVG/HTML directly:** When applying a page, implement clean, theme-aware SVG or HTML diagrams, flow cards, and comparison visuals directly in code instead of leaving text placeholders.
  3. **Use real assets for real things:** Use real screenshots for live software/tools and real photography for people or physical locations. Never AI-substitute real people or offices.
  4. **Emit an external brief only when required:** Output a structured brief (target filename, aspect ratio, file-size cap, palette/style prompt, optional caption, and alt text) only when a brand-new raster scene or real photo does not exist yet.

- **Technical and accessibility checks:** Set explicit dimensions (`width`/`height` or sized aspect container) and responsive `sizes` to prevent layout shift. Write plain, natural alt text describing what is visible plus topic context without keyword stuffing, and use `alt=""` for purely decorative textures.

## Verification and Batch Scaling

After applying any page edit:

1. Mark the route `"status": "applied"` in `docs/content-pipeline/keyword-map.json`.
2. Run the project's unit tests (including the keyword-map parity test), production build, and release/SEO verification script. Never declare done until all pass on the final edit.
3. Spot-check rendered desktop and mobile layouts (light and dark mode if supported) for overflow, broken images, heading hierarchy (`h1 === 1`), and typography hygiene (for example, ensuring CSS `uppercase` does not corrupt case-sensitive symbols or units).
4. Scale in small batches of 3-8 routes prioritized by ROI (money/commercial pages -> acquisition tools/resources -> locations/informational hubs -> trust pages), committing cleanly after each verified batch.

## Gotchas

- **Stale shared components leak retired copy:** Updating page files alone misses retired trial/offer strings hidden in shared headers, footers, CTA defaults, forms, and floating chat buttons. Grep shared components early and let the applied-route HTML release guard catch leaks automatically.
- **Spec file sprawl:** Running `spec-first` on dozens of pages creates stale markdown files that drift from JSX/HTML. Use `spec-first` for the pilot and high-stakes money pages, then switch to `direct-apply`.
- **Single-page template upgrades beat per-page edits:** When many routes share a dynamic template (such as `/topic/[slug]` or `/blog/[slug]`), upgrade the shared layout with icons, visual rhythm, and contextual CTAs once before updating individual data records.
- **Self-linking cards and breadcrumbs:** Hub pages often link back to themselves in navigation cards or breadcrumbs. Always replace self-links with an on-page anchor (`#section`) or a distinct parent/sibling route.
