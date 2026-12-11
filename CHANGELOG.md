# Changelog

## 1.2.0 (2026-12-11)

- Added six sources: Lowe's and Menards (store price, stock and aisle, and the Menards 11% rebate), Magazine Luiza for Brazil, Rakuten Ichiba for Japan, Daraz for Pakistan, Bangladesh, Sri Lanka and Nepal, and Wildberries.
- Price checks compare Lowe's and Menards next to Walmart and Target when a store number is given, and the `price-monitor` agent can snapshot Lowe's, Menards, Magazine Luiza and Daraz.
- Checked every Actor's inputs, limits and prices against its live Apify listing. Updated eBay (seller fields need `includeSellerDetails`, new run outcomes, longer run time), Target (pickup needs `storeId`), Alibaba (rating, review count and supplier revenue fields) and the Amazon `currency` input.
- Skills now point at shared reference files with explicit relative paths.
- If the plugin was connected before this version, disconnect and reconnect the `ecommerce-research` server once so the new tools appear.

## 1.1.0 (2026-11-25)

- Added MercadoLibre for Latin America.

## 1.0.0 (2026-11-25)

- First release: Amazon, Walmart, Target, eBay, Google Shopping, Shopify stores, TikTok Shop, Lazada, AliExpress and Alibaba, with five skills, three commands and the `price-monitor` agent.
