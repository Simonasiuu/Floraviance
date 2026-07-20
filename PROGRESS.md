# Floraviance — Progress / Audit Log

Every API call that mutates the store and every file change in this repo is logged here, newest first.

## 2026-07-20
- Session start. Confirmed Shopify MCP connection via `get-shop-info`: Floraviance, www.floraviance.com, Basic plan, AUD, Australia/AEST. No mutations yet.
- Created `CLAUDE.md` with project conventions and safety rules.
- Created `PROGRESS.md` (this file).
- **Sales analysis (read-only)**: Ran `run-analytics-query` (ShopifyQL) over 90d (empty — all order history predates that window) then 300d (captured it). Cross-checked with `list-orders` (6 lifetime orders, all Dec 22 2025 – Jan 5 2026) and `get-order` on #1005. Also ran `search_products` to check catalog status of each top seller.
  - Lifetime revenue: AUD $1,302 gross across 6 orders (1 refunded).
  - Top sellers by gross sales: Rosabella Butterfly Bangle $354 (**ARCHIVED, 0 stock**), Aurora Pearl Studs $176, Azure Blossom Ring $136 gross/$68 net (refunded), Sovereign Clover Bracelet $118, Celeste Pearl Cluster $108, Manifested Muse Butterfly Studs $98, Moonlit Pearl Crescent Earrings $98, Majesty Flora Studs $78, Pearl Reverie Ring $68, Lune de Perles Ring $68.
  - No mutations made.
- **Relisted The Rosabella Butterfly Bangle** (gid://shopify/Product/8019724566667), merchant-approved: `update-product` status ARCHIVED → ACTIVE, then `set-inventory` at Floraviance Warehouse (gid://shopify/Location/78814216331) 0 → 20 units, reason `restock`. Price unchanged at $118.00 AUD.
