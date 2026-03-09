<!--
SYNC IMPACT REPORT
==================
Version change: 1.0.0 → 1.1.0 (MINOR — new principle added)
Modified principles: None renamed
Added sections:
  - Principle VIII: Security & Privacy (new)
  - Security quality gate added to Development Workflow
Removed sections: N/A
Templates updated:
  ✅ .specify/templates/plan-template.md — Principle VIII checkbox added to Constitution Check
  ✅ .specify/templates/tasks-template.md — Security task examples added to Phase 2
Deferred TODOs: None
-->

# Farhabi Helal Personal Site — Constitution

## Core Principles

### I. Performance-First (NON-NEGOTIABLE)

Every page and asset MUST meet or exceed the following budgets:

- Lighthouse Performance score ≥ 95 on both mobile and desktop.
- Largest Contentful Paint (LCP) ≤ 2.0 s on a simulated mid-range mobile.
- Time to First Byte (TTFB) ≤ 100 ms (CDN-served static HTML).
- Total page weight (uncompressed) MUST NOT exceed 1 MB for any route;
  images are excluded from this budget provided they are lazy-loaded and
  served as next-gen formats (WebP/AVIF).
- JavaScript shipped to the client MUST be the minimum required. Every
  non-critical script MUST be deferred or loaded on interaction.
- No render-blocking resources permitted in the critical path.

Rationale: The site is a public-facing personal brand. A slow site damages
credibility more than any missing feature. Performance is non-negotiable
and gates every other decision.

### II. UX/UI Excellence

The visual and interaction design MUST delight users, not merely satisfy them:

- A cohesive design language (typography, color, spacing) MUST be defined
  at the theme level and applied consistently across all pages.
- All interactive elements MUST have clear hover, focus, and active states.
- Animations and transitions MUST be purposeful, ≤ 300 ms duration, and
  MUST respect `prefers-reduced-motion`.
- The layout MUST be mobile-first and fully responsive from 320 px upward.
- Touch targets MUST be ≥ 44 × 44 px.
- WCAG 2.1 AA contrast ratios MUST be maintained for all body text and
  interactive controls.
- The site MUST never appear "generic" or "template-like"; custom styling
  on top of any Hugo theme is required before any page goes live.

Rationale: Users form a first impression in < 200 ms. A polished UI signals
professionalism and keeps visitors engaged long enough to explore content.

### III. Static-Site Architecture (Hugo-Centric)

The site is built exclusively with Hugo:

- Hugo MUST remain the sole build tool; no Next.js, Gatsby, or other
  hybrid framework may be introduced.
- The chosen Hugo theme MUST be referenced as a Git submodule so upstream
  security and feature patches can be pulled cleanly.
- All theme overrides MUST live in the repository root `layouts/`,
  `assets/`, and `static/` directories — never inside `themes/`.
- The build MUST complete in < 30 s locally and < 60 s on CI.
- Hugo version MUST be pinned in CI (e.g., `.tool-versions` or
  `HUGO_VERSION` env var) to ensure reproducible builds.
- No server-side runtime is permitted; any dynamic capability MUST be
  achieved via client-side JS or build-time data fetching.

Rationale: Hugo's near-instant build times and zero runtime dependency
profile are the foundation of the performance and simplicity goals.

### IV. Data Integration & Flexibility

The site MUST be open to multiple data sources without lock-in:

- GitHub activity, repositories, and stats MUST be fetchable at build time
  via the GitHub REST API (with a PAT stored as a CI secret) and committed
  as JSON data files under `data/github/` for offline/reproducible builds.
- Content-heavy sections (blog posts, photography, vlogs) SHOULD be
  managed in a dedicated Git repository mounted as a Hugo content mount or
  Git submodule under `content/`, keeping the theme repo lean.
- Any cloud data source (e.g., Cloudinary for images, Airtable for project
  metadata) MUST be consumed at build time only; no client-side API keys
  may be embedded in shipped HTML/JS.
- The data pipeline MUST be swappable: switching from GitHub API to a
  different source MUST require changes only in `data/` fetch scripts and
  `config/`, not in layouts.

Rationale: Flexibility in data sourcing allows the site to grow (new
platforms, self-hosted analytics, etc.) without architectural rewrites.

### V. Content Modularization & Taxonomy

All content MUST be structured, typed, and discoverable:

- Each content section (blog, photography, vlogs, projects, notes) MUST
  have its own Hugo content type with a dedicated archetype.
- Taxonomy MUST be applied consistently: `tags`, `categories`, and
  `series` MUST be defined and used; no free-form front-matter fields
  that duplicate taxonomy.
- Front matter MUST include: `date`, `lastmod`, `draft`, `description`,
  `images` (for OG/Twitter cards), and relevant taxonomy fields.
- All posts MUST have canonical URLs and structured data (JSON-LD) for
  SEO.

Rationale: Structured content enables search, filtering, graph
visualization, and future CMS integration without data migration.

### VI. Progressive Enhancement

The core experience MUST work without JavaScript:

- Every page MUST be fully readable (text, images, navigation) with JS
  disabled.
- Interactive features (graph network, mini-games, live GitHub stats
  widgets) MUST be built as isolated, lazily-initialised modules that
  enhance a functional baseline rather than replace it.
- Each optional/interactive module MUST be behind a feature flag
  (Hugo param or build tag) so it can be toggled off cleanly.
- Third-party scripts (analytics, embeds) MUST be loaded via a consent
  mechanism or deferred until after first interaction.

Rationale: Progressive enhancement maximises reach, resilience, and
performance while allowing ambitious interactive features to coexist.

### VII. Simplicity & Maintainability (YAGNI)

Complexity MUST be justified:

- No abstraction, helper, or tooling layer may be added without a concrete,
  present need documented in a spec or plan.
- Dependency count MUST be minimised; each new npm/Hugo module dependency
  requires explicit justification in the relevant feature plan.
- Local development MUST start with a single command: `hugo server`.
- All non-obvious decisions (theme override rationale, data-pipeline
  choices, JS module scope) MUST be documented in the relevant spec or
  a `docs/adr/` Architecture Decision Record.

Rationale: A personal site maintained by one person over years must remain
approachable. Complexity accreted for its own sake becomes unmaintainable.

### VIII. Security & Privacy (NON-NEGOTIABLE)

The site MUST follow state-of-the-art security standards at every layer:

**HTTP & Transport**
- All traffic MUST be served over HTTPS; HTTP MUST redirect to HTTPS.
- HTTP Strict Transport Security (HSTS) header MUST be set with
  `max-age ≥ 31536000; includeSubDomains; preload`.
- Content Security Policy (CSP) MUST be defined and as restrictive as
  possible; `unsafe-inline` and `unsafe-eval` are FORBIDDEN unless
  explicitly justified and documented in an ADR with a mitigating control.
- Security headers MUST be present on every response:
  `X-Content-Type-Options: nosniff`,
  `X-Frame-Options: DENY` (or `SAMEORIGIN` if embeds are required),
  `Referrer-Policy: strict-origin-when-cross-origin`,
  `Permissions-Policy` restricting unnecessary browser features.

**Secrets & Credentials**
- No secrets, API keys, tokens, or credentials of any kind may be
  committed to the repository or embedded in generated HTML/JS/CSS.
- All CI secrets MUST be stored in GitHub Actions encrypted secrets and
  referenced only via `${{ secrets.NAME }}`.
- A `.gitignore` rule and a pre-commit hook (e.g., `gitleaks` or
  `detect-secrets`) MUST be in place to prevent accidental secret commits.

**Dependency Security**
- All Hugo theme and npm dependencies MUST be audited before adoption.
- Dependabot (or equivalent) MUST be enabled; critical/high CVEs MUST be
  resolved within 7 days.
- The supply chain MUST be verified: Hugo theme referenced via pinned
  commit SHA in `.gitmodules`, not a mutable branch pointer.

**Third-Party Content & XSS**
- All third-party embeds (YouTube, GitHub Gists, social widgets) MUST be
  sandboxed in an `<iframe sandbox>` where technically feasible.
- User-generated or externally sourced content rendered in layouts MUST
  be HTML-escaped; Hugo's `safeHTML` pipeline function MUST NOT be applied
  to untrusted input.
- No inline event handlers (`onclick`, `onload`, etc.) may be emitted by
  layouts; all JS MUST be attached via `addEventListener` from external
  files covered by CSP hashes or nonces.

**Privacy**
- No personal data of visitors may be collected without explicit consent.
- Analytics MUST be privacy-respecting and GDPR/CCPA-compliant by default
  (e.g., Plausible, GoatCounter — cookieless, no cross-site tracking).
- No third-party fonts or CDN-hosted assets at page-load time that leak
  visitor IP to external services; fonts MUST be self-hosted.

**Build & CI Hardening**
- GitHub Actions workflows MUST pin action versions to a full commit SHA
  (e.g., `uses: actions/checkout@<sha>`) to prevent supply-chain attacks.
- Workflow permissions MUST follow least privilege (`permissions: read-all`
  by default; escalate only for the specific job that requires it).
- `CODEOWNERS` MUST be configured so any change to CI workflows or
  security-sensitive files requires an explicit review.

Rationale: A personal site is a direct reflection of the owner's
professionalism. A compromised or data-leaking site causes reputational
and legal harm. Security is non-negotiable and applies from day one,
not as an afterthought.

## Technology Stack & Tooling

**Static Site Generator**: Hugo (latest stable, pinned in CI)
**Theme Base**: Hugo theme referenced as Git submodule; currently `ananke`
  (subject to replacement with a more customisable theme per UX mandate)
**Hosting**: GitHub Pages (primary) — `main` branch auto-deploys via
  GitHub Actions
**CDN / Asset Delivery**: GitHub Pages CDN; images SHOULD be offloaded to
  Cloudinary or Bunny CDN if the media library exceeds 50 MB
**Interactive Modules** (optional, feature-flagged):
  - Graph network: D3.js or Cytoscape.js rendered in a dedicated shortcode
  - Mini-games: vanilla JS or PixiJS, isolated bundle per game
**Analytics**: Privacy-respecting (e.g., Plausible, Umami self-hosted, or
  GoatCounter) — no Google Analytics without explicit opt-in consent
**Build CI**: GitHub Actions workflow; stages: lint → build → deploy
**Content Submodule** (optional): `content/posts` as a separate repo for
  blog/photography/vlog content, mounted via Hugo content mounts

## Content Architecture & Data Sources

```text
farhabi-helal-hri.github.io/
├── content/
│   ├── about/          # Personal bio, CV, timeline
│   ├── blog/           # Written posts
│   ├── photography/    # Photo galleries (images via Cloudinary/static)
│   ├── vlogs/          # Embedded video posts
│   ├── projects/       # Project showcases (data from GitHub API)
│   └── social/         # Curated social media link aggregator
├── data/
│   ├── github/         # Build-time fetched: repos, activity, stats
│   └── social/         # Static link lists: LinkedIn, Twitter/X, etc.
├── layouts/            # All theme overrides live here (never in themes/)
├── assets/             # SCSS/JS source; processed by Hugo Pipes
├── static/             # Binary assets not processed by Hugo
├── archetypes/         # Per-content-type front matter templates
└── .specify/           # Spec engineering artefacts (non-published)
```

Data fetch pipeline:
1. GitHub Actions runs `scripts/fetch-github-data.sh` before `hugo build`.
2. Script calls GitHub REST API, writes JSON to `data/github/`.
3. Hugo layouts read `data/github/*.json` via `.Site.Data.github`.
4. No API key is ever embedded in HTML output.

## Development Workflow & Quality Gates

**Local dev**: `hugo server -D` (drafts visible)
**Lint gate**: `hugo --gc --minify` MUST produce zero warnings before merge.
**Accessibility gate**: `axe-core` or `pa11y` scan MUST pass WCAG 2.1 AA
  on every new page template before it is considered done.
**Performance gate**: Lighthouse CI MUST score ≥ 95 Performance on the
  home page and any new section index page.
**Security gate**: Every PR that touches layouts, assets, or CI workflows
  MUST pass the following before merge:
  - `securityheaders.com` equivalent check confirms required headers present.
  - `gitleaks` / `detect-secrets` scan reports zero findings.
  - Dependabot alerts at critical/high severity: zero open.
  - CSP `report-only` mode active in staging; no violations logged.
**Branch strategy**: Feature branches off `main`; PRs reviewed before merge.
**Commit convention**: Conventional Commits (`feat:`, `fix:`, `content:`,
  `theme:`, `data:`, `docs:`, `security:`).
**No orphan content**: Every new content type MUST have an archetype,
  a list layout, and a single layout before publishing.

## Governance

This constitution supersedes all other project conventions. Amendments
require:

1. A written rationale (one paragraph minimum) in the PR description.
2. Update to `CONSTITUTION_VERSION` following semantic versioning:
   - MAJOR: removal or fundamental redefinition of a principle.
   - MINOR: new principle or section added.
   - PATCH: wording clarification, typo fix, non-semantic refinement.
3. Re-run of the consistency propagation checklist (plan-, spec-, and
   tasks-templates reviewed for alignment).
4. All active feature specs MUST be reviewed for impact within one sprint
   of a MAJOR amendment.

All feature plans and specs MUST include a Constitution Check section
verifying compliance with Principles I–VIII before work begins.

**Version**: 1.1.0 | **Ratified**: 2026-03-09 | **Last Amended**: 2026-03-09
