---
description: "Compare one product's current price across Amazon (all sellers), Walmart, Target, Lowe's, Menards, eBay, Google Shopping merchants and regional marketplaces"
---

Check prices using the `price-check` skill from this plugin for: $ARGUMENTS

Identify the exact product, plan one lookup per marketplace (Amazon product and offers, Walmart, Target, Google Shopping, plus eBay for used, Lowe's or Menards when a store number is given, and Magazine Luiza, Rakuten, MercadoLibre, Lazada or Daraz when the market calls for them), estimate the cost and ask first when it is above USD 0.50, run the Actors through the ecommerce-research MCP server, wait for every run, keep only rows that match the product, and present the cheapest in-stock option, the price table sorted by total, the Amazon offers block and the Apify cost line.
