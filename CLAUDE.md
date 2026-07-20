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

## Session Objectives (2026-07-20)
1. Launch a new product (draft first)
2. Product bundle with 20% discount offer
3. High-converting listicle landing page (draft theme)
4. Sales data analysis — top performing products
5. SEO audit + implementation

## Memory Notes (store-specific learnings)
- (populated as we learn things about this store's schema/catalog/theme)
