# Floraviance — Project Conventions

## Store
- Name: Floraviance
- Domain: www.floraviance.com
- Plan: Basic
- Currency: AUD
- Timezone: AEST (Australia)

## Tooling
- Shopify store access is via the connected **Shopify MCP server** (`mcp__Shopify__*` tools) — already authorized, no separate `shopify-ai-toolkit` plugin or `shopify-dev-mcp` install needed in this environment.
- Built-in tools cover products, collections, orders, customers, inventory, discounts, analytics (ShopifyQL), and image upload.
- For anything without a dedicated tool (metafields, pages, blogs, themes, translations, etc.), use `graphql_query` / `graphql_mutation`, always preceded by `graphql_schema` lookup and `validate_graphql_codeblocks`.
- Theme file writes via GraphQL are blocked on the live/MAIN theme by the server itself — draft/unpublished themes only.

## Always-Do Rules (Safety)
1. **Plan before mutating.** For every task that creates/edits/deletes store data or files, outline the plan (what will change, why, rollback) before executing.
2. **Never edit the Live theme directly.** All theme/landing-page work happens in a draft (unpublished) theme. Only the merchant publishes a theme to Live, manually, after review.
3. **Draft first.** New products and discounts are created as `DRAFT`/inactive so the merchant can review before making them live/active.
4. **Confirm before irreversible or customer-visible actions**: publishing a theme, activating a discount code, setting a product live, sending customer communications, bulk status changes.
5. **Log everything.** Every Shopify API mutation and every file change made in this repo is recorded in `PROGRESS.md` as it happens.
6. **Ask when data is missing.** Don't invent product details, prices, images, or copy — confirm with the merchant first.

## SEO Governance Rule
Every new product must ship with, before going Active: a descriptive handle, `seo.title` + `seo.description`, `productType`, 2-3 relevant `tags`, and non-empty image alt text. See `SEO_FRAMEWORK.md` for the full audit framework and prioritized backlog.

## Session Objectives (2026-07-20)
1. Launch a new product (draft first)
2. Product bundle with 20% discount offer
3. High-converting listicle landing page (draft theme)
4. Sales data analysis — top performing products
5. SEO audit + implementation

## Memory Notes (store-specific learnings)
- Store is a real jewelry brand (pearls/florals/butterflies motifs — earrings, rings, bracelets), ~20+ products, mostly single-variant ("Default Title"), a few with Size/Color-style options (e.g. Pink/Blue, Silver/Gold, White/Grey).
- Lifetime order history (as of 2026-07-20): only 6 orders total, all placed Dec 22 2025 – Jan 5 2026, $1,302 AUD gross. No orders since — store appears to have gone quiet after a brief initial sales burst. ShopifyQL analytics need a wide SINCE window (e.g. -300d) to capture this store's order history; the default -30d/-90d windows return empty.
- Top lifetime seller (Rosabella Butterfly Bangle, $354) is currently **ARCHIVED with 0 inventory** — was selling well but got pulled/sold out and never relisted or restocked.
- Data-quality issue found: at least two pairs of apparent duplicate product listings — "The Azure Blossom Ring" (two separate product IDs, handles `ring-2` and `the-azure-blossom-ring`) and "Majesty Flora Studs" (handles `majesty-flora-studs` and `majesty-flora-studs-1`). Worth flagging in SEO audit (duplicate content / customer confusion) and resolving before choosing bundle products.
- Most products have empty `productType` and no `tags` set — collections/smart-collection rules by type or tag won't work well until this is cleaned up.
- Full active catalog is 62 products (not ~55 as first estimated from one page) — always paginate `search_products`/`search_collections` fully (`pageInfo.hasNextPage`) before treating a listing as complete.
- ShopifyQL analytics (`run-analytics-query`) needs an explicit wide `SINCE` window for this store — its order history is Dec 2025–Jan 2026, so default `-30d`/`-90d` windows return all-zero rows; use `-300d` or wider.
- `productUpdate`'s `input` argument is deprecated in this API version — use `product:` instead (`productUpdate(product: {...})`), confirmed via `validate_graphql_codeblocks`.
- Batching multiple `productUpdate` calls as GraphQL aliases in one `graphql_mutation` request (e.g. 8 products/call via `p1: productUpdate(...) p2: productUpdate(...)`) works well for bulk edits and cuts tool-call count roughly 8x. Watch for occasional transient Cloudflare 502s on large batched calls — safe to retry the same batch.
- SEO audit (2026-07-20) fixed meta titles/descriptions for all 62 active products. Still open: ~16 non-descriptive handles (`x`, `ring-1`...`ring-11`, etc.), 2 duplicate-listing pairs (Azure Blossom Ring, Majesty Flora Studs), ~5 title/body-copy mismatches, missing `productType`/`tags`, and an oversized "Last Bloom Sale" collection (60 items) worth investigating.
