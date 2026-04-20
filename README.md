# CloverSEO Pages

Programmatic SEO content targeting Clover POS keywords — alternatives, comparisons, cancellation guides, pricing questions, and feature reviews. Over 5,000 static HTML pages.

## Layout
- `pages/` — main Clover-focused content
- `clover_capital_pages/` — Clover Capital-focused variants
- `templates/` — Jinja/Python templates used to generate pages
- `scripts/` — generators
- `data/` — source CSVs / keyword lists

## History
Extracted from `Javierg720/ringai` via `git subtree split` on 2026-04-19 so the voice-dialer repo wouldn't carry 127 MB of static SEO content.

## Deployment
These pages are intended to be served as a static site (Nginx, CloudFront, Vercel, or similar). No runtime dependencies.
