# Floraviance — SEO Framework

A repeatable framework for auditing and maintaining SEO on this store. Six pillars, each with what "good" looks like, what's controllable via the Shopify Admin API, and Floraviance's current status (last updated 2026-07-20).

---

## 1. Technical Foundations

| Item | Good looks like | Status |
|---|---|---|
| URL handles | Descriptive, keyword-rich, no generic slugs (`x`, `ring-3`) | ⚠️ **~16 products have generic handles** (`x`, `x-1`, `ring`, `ring-1`–`ring-11`, `rings`, `s999-silver-pearl-earrings`) |
| Duplicate content | One canonical live listing per item | ⚠️ **2 duplicate pairs**: "The Azure Blossom Ring" (×2), "Majesty Flora Studs" (×2) |
| Site structure | Logical collection hierarchy, no bloated/miscategorized collections | ⚠️ "Last Bloom Sale" collection has 60 items — more than the active catalog, likely pulling in archived/duplicate products |
| Sitemap / robots.txt | Auto-managed by Shopify; robots.txt only needs a custom override for special cases | Not audited (requires theme file access — out of scope until we touch a draft theme) |
| Structured data (Product schema / JSON-LD) | Present automatically on Online Store 2.0 themes | Not yet verified — needs a live theme check |
| Mobile / page speed | Theme-dependent, largely inherited from the Shopify theme | Not audited — theme-level, not product-data-level |

## 2. On-Page SEO (per product & collection)

| Item | Good looks like | Status |
|---|---|---|
| SEO title | Unique, <60 chars, keyword-led, brand suffix | ✅ Done for all 62 active products (`{Product} \| Floraviance`) |
| Meta description | Unique, ~140–160 chars, benefit + keyword + soft CTA | ✅ Done for all 62 active products |
| Title/body consistency | Product title matches the name used in body copy | ⚠️ **~5 products have mismatches** (e.g. "The Florentine Heirloom Ring" body refers to "The Sovereign Wing Ring") |
| Image alt text | Descriptive, keyword-relevant, not empty | ⚠️ Alt text is empty (`""`) on sampled product images — not yet audited store-wide |
| `productType` / `tags` | Set on every product, used for facets/collections/internal search | ⚠️ ~61/62 products have empty `productType` and no `tags` |
| Product description quality | Unique, not thin/templated, natural keyword use | ⚠️ Many ring descriptions follow an identical AI-generated template with only nouns swapped — reads as thin/duplicate content to search engines |
| Collection SEO fields | Each collection has its own `seo.title`/`seo.description` | Not yet audited |

## 3. Content Strategy

| Item | Good looks like | Status |
|---|---|---|
| Top-of-funnel content | Blog posts / landing pages targeting discovery keywords ("gift ideas for her", "pearl jewellery guide") | Planned — the listicle landing page (session objective #3) is the first piece of this |
| Internal linking | Content links to relevant product/collection pages | To be built alongside the listicle page |
| Gift/occasion guides | Seasonal or occasion-based content (anniversaries, birthdays) | Not started — good candidate for future content once the listicle page proves the format |

## 4. Collection & Site Architecture

| Item | Good looks like | Status |
|---|---|---|
| Clear category collections | Rings, Earrings, Bracelets, Necklaces, etc. | ✅ Exist (Rings, Earrings, Bracelets, Necklaces) |
| Merchandising collections | Bundles, best-sellers, gifts — kept accurate and current | ⚠️ "Best Seller" collection is manually curated and stale (includes an archived product); ✅ new "Signature Trio Bundle" is accurate and data-driven |
| No orphan/bloated collections | Every collection has a clear purpose and correct membership | ⚠️ "Last Bloom Sale" (60 items) needs investigation |

## 5. Off-Page / Authority *(advisory — not controllable via the Shopify API)*

- Backlinks, PR mentions, influencer/affiliate coverage
- Google Business Profile (if there's a physical presence)
- Customer reviews with review schema markup (requires a reviews app)

These aren't things I can execute directly — flagging so you know they exist as a pillar, but they need business development / external tooling, not store data changes.

## 6. Measurement & Monitoring

| Item | Good looks like | Status |
|---|---|---|
| Google Search Console | Verified, submitting sitemap, tracking impressions/clicks/queries | **Merchant action needed** — I can't set this up via the Admin API; you'd verify domain ownership in GSC directly |
| Organic traffic tracking | Regular check of sessions by referrer/source | Available via `run-analytics-query` (ShopifyQL `sessions` / `order_referrer_source`) — can run anytime on request |
| Recurring audit cadence | Re-run this framework quarterly, or after any bulk catalog change | Recommend adding to `PROGRESS.md` as a recurring check |

---

## Governance rule (added to `CLAUDE.md`)

**Every new product created from now on must ship with**, before going Active: a descriptive handle, `seo.title` + `seo.description`, `productType`, at least 2–3 relevant `tags`, and non-empty image alt text. No product goes live missing these.

## Prioritized backlog (open items, not yet actioned)

1. Fix the 2 duplicate-listing pairs (Azure Blossom Ring, Majesty Flora Studs)
2. Rewrite the ~16 generic handles into descriptive slugs (Shopify auto-redirects old → new)
3. Fix the ~5 title/body-copy mismatches
4. Add `productType` + `tags` across the catalog
5. Add image alt text across the catalog
6. Audit/rewrite the templated ring descriptions for uniqueness
7. Investigate and clean up the "Last Bloom Sale" collection
8. Audit collection-level SEO fields
9. Verify Product structured data on the live theme
10. Merchant sets up Google Search Console (outside API scope)
