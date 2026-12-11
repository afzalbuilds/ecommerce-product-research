---
name: ecommerce-cost-estimate
description: Estimate what an e-commerce research job will cost on Apify before running anything. Use when the user asks "how much will it cost", "price per product", "is it free", "how is this billed", "cheapest way to", "cost of checking 500 products", "what does a weekly price monitor cost", or wants to compare the prices of the Amazon, Walmart, Target, Lowe's, Menards, eBay, Google Shopping, Shopify, TikTok Shop, Lazada, MercadoLibre, Magazine Luiza, Rakuten, Daraz, Wildberries, AliExpress or Alibaba sources, or asks about Apify credits, plans or charges for this plugin.
---

# E-commerce research cost estimate

Prices are in `../product-research/references/actor-contracts.md` (FREE-tier Apify Store prices, verified 2026-12-11). Use that file as the only source; do not quote other numbers.

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor on Apify Store, billed to the user's own Apify account: one event per row written to the dataset, plus a small start event per run and, for a few sources, a fee per product page read. Empty, not-found and blocked inputs charge no rows. Free Apify accounts include monthly usage credit; paid plans get tiered discounts of up to 20 percent per row.

## Price summary (FREE tier)

| Source | Per row | Extra | Per run start |
|---|---|---|---|
| Amazon (search, product, offers, sellers, Best Sellers) | USD 0.0025 | none | USD 0.005 |
| Walmart | USD 0.0025 | none | USD 0.005 |
| Target | USD 0.0015 | USD 0.003 per product page | USD 0.005 |
| Lowe's | USD 0.002 | USD 0.003 per product page | USD 0.005 |
| Menards | USD 0.002 | USD 0.0035 per product page | USD 0.005 |
| eBay | USD 0.01 | none | USD 0.006 |
| Google Shopping | USD 0.005 | none | USD 0.006 |
| Shopify store | USD 0.005 per product or collection | USD 0.01 per contact or store-intel row, USD 0.0019 per review | USD 0.006 |
| TikTok Shop | USD 0.01 | none | USD 0.01 |
| Lazada | USD 0.0027 | none | USD 0.005 |
| MercadoLibre | USD 0.025 | none | USD 0.083 |
| Magazine Luiza | USD 0.002 | USD 0.0015 per product page | USD 0.005 |
| Rakuten Japan | USD 0.005 | none | USD 0.006 |
| Daraz | USD 0.0056 | none | USD 0.006 |
| Wildberries | USD 0.005 | none | USD 0.006 |
| AliExpress | USD 0.004 per product, review or seller row | none | USD 0.005 |
| Alibaba | USD 0.0025 | USD 0.002 per product page | USD 0.005 |

## Estimate

1. Turn the request into runs with the routing in `product-research`, `price-check`, `competitor-store-audit` or `product-sourcing`: one run per marketplace (several keywords, IDs or stores fit in one run), one per Amazon mode, and one per store number at Lowe's or Menards.
2. Cost per Actor = runs × start fee + rows × per-row price + extra fees.
3. Present a small table (Source, rows, runs, per row, subtotal) and the total as "about USD X". Say that the real charge is lower when a search returns fewer rows than requested.
4. Reference figures: 20 products on each of Amazon, Walmart, Target, eBay, Google Shopping and TikTok Shop about USD 0.67; a typical single-product price check about USD 0.38; a 100-product Shopify audit with apps about USD 0.52; a default sourcing check (20 each from Alibaba, AliExpress, Amazon and Google Shopping) about USD 0.30; a weekly price monitor of 50 products on Amazon and Walmart by ID about USD 0.26 per week; 10 MercadoLibre products about USD 0.33; 20 search rows at one Lowe's or Menards store about USD 0.045 each, and 10 product pages about USD 0.055 at Lowe's or USD 0.06 at Menards; 20 Magazine Luiza search rows about USD 0.045; 20 Rakuten or Wildberries products about USD 0.11; 10 Daraz products about USD 0.06.
5. Add the rough time: seconds for Amazon, Walmart, Google Shopping, TikTok Shop, Lazada, Magazine Luiza and Wildberries; a minute or two for an eBay or Lowe's run; up to a minute or so per Target product page; half a minute to three minutes per Alibaba search; 60 to 100 seconds per MercadoLibre product; Shopify with reviews about 15 seconds per product; Daraz 5 to 45 seconds per product link.

Do not run any Actor from this skill. If the user then says to go ahead, hand over to the matching skill.
