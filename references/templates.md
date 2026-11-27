# Starter Templates for `docs/content-pipeline/`

Use these templates when running `seo-page-setup` in `bootstrap` mode on a new project. Adapt file paths, frameworks, and test commands to match the target repository.

---

## 1. `docs/content-pipeline/brand-and-cro.md`

```markdown
# Brand Voice, Business Truth and CRO Rules

**Status:** Canonical source for every landing-page spec and copy edit.

## 1. Target Audience

- Primary buyer / decision-maker: [Who pays and what they care about]
- End user (if different): [Who uses the product or service]
- Core objections to answer: [Price transparency, trust, timing, fit]

## 2. Canonical Offer, CTAs and Proof

- **Canonical Offer:** [Exact single offer phrasing, e.g., "one free 30-minute consultation"]
- **Primary CTA:** [Exact button text -> target URL]
- **Secondary CTA:** At most one lower-commitment option in a hero [e.g., "See pricing" or "Chat with us"]. Max 2 buttons per hero.
- **Retired Offer Wording (Do not use):** [List old/conflicting terms to strip from copy, metadata, forms, and tooltips]
- **Verified Proof Policy:** [Exact credentials, rating source, verbatim review policy, and what must never be fabricated]
- **Dynamic Data Sources:** Import prices, counts, and dates from [path to constants/data file]. Never hardcode figures in prose.

## 3. Compliance and Editorial Guardrails

- **Pricing / Currency Isolation:** [Which routes show prices/currencies and which stay numberless]
- **Address / Local Schema Isolation:** [Which routes carry physical address and LocalBusiness schema]
- **Forbidden Claims:** [Unverified guarantees, fake scarcity, unconsented metrics]
- **Style Rules:** Active voice, short paragraphs, zero em/en dashes, zero "not X but Y" phrasing, zero repetitive 3-item list triads, zero AI buzzwords.

## 4. Conditional CRO Blueprint by `page_type`

- **Full Conversion (`commercial`, `money`, `location`, conversion `core`/`trust`):** Mobile 5-second hero clarity, max 2 CTAs, fit/scope cards, methodology/offer, pricing path, verified proof near CTAs, 4-6 objection FAQs, capped cross-links, bottom CTA band.
- **Utility-First (`topic`, `resource`, `tool`, directory):** Deliver the tool, reference, or answer immediately above the fold, zero sales walls, one contextual CTA.
- **Skip CRO (`policy`):** Clean legal headings and verified terms only, zero promotional CTA bands.
```

---

## 2. `docs/content-pipeline/keyword-map.json` Schema

Keep one object per live indexable route synced 1:1 with the project's route registry or sitemap.

```json
[
  {
    "url": "/example-service/",
    "silo": "main",
    "page_type": "commercial",
    "pricing_surface": "none",
    "primary_keyword": "primary target query",
    "secondary_keywords": [
      "supporting query one",
      "supporting query two"
    ],
    "search_intent": "commercial",
    "searcher_job": "Compare service scope, check pricing path, and book the canonical offer.",
    "must_not_compete_with": [
      "/pricing/",
      "/sibling-service/"
    ],
    "internal_links_to_include": [
      "/pricing/",
      "/sibling-service/",
      "/book/"
    ],
    "min_visible_words": 700,
    "status": "verified",
    "keyword_source": "GSC / keyword research export"
  },
  {
    "url": "/unresearched-page/",
    "silo": "main",
    "page_type": "commercial",
    "pricing_surface": "none",
    "primary_keyword": "",
    "secondary_keywords": [],
    "search_intent": "",
    "searcher_job": "",
    "must_not_compete_with": [],
    "internal_links_to_include": [],
    "min_visible_words": null,
    "status": "needs_keyword_research"
  },
  {
    "url": "/privacy-policy/",
    "silo": "neutral",
    "page_type": "policy",
    "pricing_surface": "none",
    "primary_keyword": "",
    "secondary_keywords": [],
    "search_intent": "",
    "searcher_job": "",
    "must_not_compete_with": [],
    "internal_links_to_include": [],
    "min_visible_words": null,
    "status": "not_applicable"
  }
]
```

**Valid `page_type` values:** `core`, `trust`, `money`, `commercial`, `location`, `topic`, `resource`, `tool`, `policy`.

**Valid `status` values:** `verified`, `needs_keyword_research`, `not_applicable`, `pilot_pending`, `pilot_reviewed`, `applied`.

**Valid `search_intent` values:** `informational`, `commercial`, `transactional`, `local`, `navigational`.

### Parity Test Assertions (Adapt to Vitest, Jest, or Pytest)

1. `actualUrls.sort()` equals live indexable `sitemapRoutes().sort()` (no hardcoded length).
2. Every entry has valid `page_type`, valid `status`, and synced registry metadata (`silo`, `pricing_surface`, `min_visible_words`).
3. If `status` is `needs_keyword_research` or `not_applicable`, `primary_keyword` is `""`. Otherwise `primary_keyword`, `searcher_job`, and `search_intent` are non-empty and valid.
4. Normalized `primary_keyword` values are unique across all routes.
5. No route's `secondary_keywords` collides with any route's `primary_keyword`, or with any keyword on a route in its `must_not_compete_with` list.
6. Every URL in `internal_links_to_include` and `must_not_compete_with` resolves to a live, indexable, non-self route (`target !== entry.url`).

---

## 3. `docs/content-pipeline/image-guidelines.md`

```markdown
# Visual and Image Guidelines

## 1. Brand Palette and Theme

- Light mode ground / surface / accent / ink: [Hex tokens]
- Dark mode ground / surface / accent / ink: [Hex tokens]
- Legacy styles to retire: [Old palettes or stock looks to exclude]

## 2. Technical Budget and Aspect Ratios

- Raster format: WebP (or AVIF), under [e.g., 50 KB or 100 KB], max width [1024px or 1200px].
- Aspect ratios: 16:9 hero/section banners, 4:3 inline cards, 1:1 portraits, 1200x630 Open Graph.
- Layout stability: Always declare explicit `width` and `height` (or sized aspect container) plus responsive `sizes`.

## 3. Asset Sourcing Hierarchy

1. Reuse existing approved images, icons, and visual components first.
2. Build code-native SVG/HTML diagrams directly for processes, formulas, charts, and comparisons.
3. Use real photography for team members and physical offices, and real browser screenshots for live software tools. Never AI-substitute people or offices.
4. Generate text-free editorial raster scenes only when atmospheric or object context clarifies the section (zero baked-in text, zero people).

## 4. Naming and Alt Text

- Filename pattern: `<prefix>-<topic-descriptor>.webp` (lowercase, hyphenated).
- Alt text: One natural sentence describing what is visible plus topic context. Never stuff keywords. Use `alt=""` for decorative textures.
```

---

## 4. Pilot Spec Template (`docs/content-pipeline/specs/<slug>.md`)

Use in `spec-first` mode only:

```markdown
# Page Spec: `<url>`

**Mode:** `spec-first` | **Status:** Ready for review

## Phase 1: SEO and Outline Lock
- Primary / Secondary Keywords, Search Intent, Must Not Compete With
- Locked Title (50-60 chars), Meta Description (140-155 chars), Canonical, H1, JSON-LD
- H1 -> H2 -> H3 Outline Table with mapped Internal Links

## Phase 2: CRO Section Blueprint (`page_type: <type>`)
- Current Friction Points Identified
- Section-by-Section Conversion Jobs

## Phase 3: Copywriting and Quality Gate
- Complete section copy (referencing dynamic constants for prices/counts)
- Checklist confirming offer consistency, anti-repetition, compliance, and word count

## Phase 4: In-Content Media and Alt-Text Spec
- Table: Slot | Placement | Action (Reuse / Build SVG / New Brief) | Asset/Component | Dimensions & Size | Alt Text
- External Media Brief (omit if none required)
```
