# Actor contracts

Prices are Apify Store pay-per-event prices on the FREE tier as of 2026-12-11; paid Apify plans are 2.5 to 20 percent lower. A row is charged when it is written to the dataset (extra fees are noted per Actor). Every run also charges one start event. Input and dataset schemas were read from the Actors' live builds on 2026-12-11. The output shapes of the first eleven Actors were also checked against live runs on 2026-11-25; the Lowe's, Menards, Magazine Luiza, Rakuten Japan, Daraz and Wildberries sections come from each Actor's declared dataset schema and Store listing.

All Actors belong to Apify user `muhammadafzal`. On the **ecommerce-research** MCP server the tool name is the Actor ID with `/` replaced by `--`, for example `muhammadafzal--amazon-product-offers-bestsellers-scraper`. Some apps add a server prefix, turn hyphens into underscores, or shorten a long name and add a suffix; match on the start of the Actor slug. Each tool returns the run (`runId`, `status`, `storages.datasets.default.id`, `storages.keyValueStores.default.id`), not the rows. If a tool response already includes dataset items, use them; otherwise fetch them with `get-dataset-items`.

Run options (`memory`, `timeout`, `maxTotalChargeUsd`) go in the tool's `callOptions`, never inside `input`. Send only the input fields listed below. Every Actor handles its own network routing internally, so nothing else is needed.

## Shared rules

- Always set the result cap (`maxResults`, `maxProducts`, `maxItems` for Daraz) to the number the user asked for (default 20 per marketplace), never leave the Actor's default, which can be 1,000.
- Prices are in the storefront's currency, as the storefront showed them to a shopper at that moment, without tax. Say "at the time of the check" and give the currency.
- Always compute a cost from the prices in this file. A run response or summary record can include usage, data-access or cost fields (`usageTotalUsd`, `estimatedUsd`, `dataAccessUsage`); those are internal figures, not what the user is billed, so never report them as the cost.
- The summary record named per Actor explains the run: rows delivered, per-input status (`ok`, `empty`, `not-found`, `rejected`, `blocked`, `failed`), why it stopped, and warnings. Read it whenever fewer rows than requested came back.

---

## Amazon: `amazon-product-offers-bestsellers-scraper`

Price: USD 0.0025 per row, start USD 0.005 (256 MB). `maxResults` 1 to 50,000. About 5 seconds for a search page or a product, 25 seconds for a Best Sellers page.

Input (one `mode` per run; each mode reads only its own list):
```json
{
  "mode": "search",
  "searchQueries": ["espresso machine"],
  "marketplace": "com",
  "sortBy": "featured",
  "minPrice": 100,
  "maxPrice": 600,
  "maxPages": 1,
  "maxResults": 20
}
```
- `mode`: `search` (`searchQueries`, up to 50 keywords; `sortBy`: `featured` | `price_low_to_high` | `price_high_to_low` | `average_review` | `most_recent` | `bestsellers`; optional `minPrice`, `maxPrice`), `product` (`asins` or `productUrls`, up to 500), `offers` (`asins`: every seller's offer), `sellers` (`sellerIds` starting with `A` or seller page links), `bestsellers` (`categoryIds` such as `172282` or a Best Sellers link; 50 per page, `maxPages: 2` for the top 100).
- `marketplace`: `com`, `ca`, `com.mx`, `com.br`, `co.uk`, `ie`, `de`, `fr`, `it`, `es`, `nl`, `com.be`, `se`, `pl`, `com.tr`, `ae`, `sa`, `eg`, `in`, `co.jp`, `sg`, `com.au`, `co.za`. Links always use their own storefront.
- `postalCode`: optional buyer location for local price, stock and delivery (`10001` on amazon.com). `currency`: optional display currency the storefront offers (for example `EUR` on amazon.co.uk); leave it out for the storefront's own currency. `maxPages`: 1 to 20 pages per input (search 20 to 80 products per page, offers 10 per page).

Dataset rows (camelCase) by `recordType`:
- `searchResult`: `asin`, `title`, `url`, `imageUrl`, `price`, `listPrice`, `currency`, `rating`, `reviewsCount`, `salesVolume` (for example `5K+ bought in past month`), `isPrime`, `isSponsored`, `isAmazonChoice`, `isBestSeller`, `couponDiscount`, `shippingInformation`, `offersCount`, `placement`, `positionOnPage`, `page`, `searchQuery`, `totalResults`, `marketplace`, `postalCode`.
- `product`: `asin`, `parentAsin`, `title`, `brand`, `url`, `price`, `listPrice`, `currency`, `availability`, `inStock`, `rating`, `reviewsCount`, `ratingDistribution[]`, `salesVolume`, `bestSellersRank[]` (`{category, rank}`), `categoryPath[]`, `bulletPoints[]`, `description`, `images[]`, `sellerName`, `sellerId`, `shipsFrom`, `fulfilledByAmazon`, `offersCount`, `isPrimeEligible`, `isAmazonChoice`, `coupon`, `deliveryOptions[]`, `variations[]`, `productDetails`.
- `offer`: `asin`, `productTitle`, `condition`, `price`, `shippingPrice`, `currency`, `sellerName`, `sellerId`, `sellerRating`, `sellerRatingsCount`, `shipsFrom`, `deliveryOptions[]`, `position` (position 1 is the featured offer, usually the Buy Box), `url`.
- `seller`: `sellerId`, `sellerName`, `businessName`, `businessAddress`, `rating`, `description`, `url`, `missingFields[]`.
- `bestseller`: `categoryId`, `rank`, `asin`, `title`, `url`, `price`, `priceText`, `currency`, `rating`, `ratingsCount`, `page`.

Key-value record `OUTPUT`: `status`, `mode`, `marketplace`, `delivered`, `resultEvents`, `inputCounts`, `inputs[]` (per input: `status`, `records`, `pages`, `detail`), `rejectedInputs[]`, `stopReason`, `warnings[]`.

---

## Walmart: `walmart-price-checker-scraper`

Price: USD 0.0025 per row, start USD 0.005 (256 MB). `maxResults` 1 to 1,000; `maxPagesPerQuery` 1 to 25 (40 to 60 products per page). About 5 to 8 seconds.

Input:
```json
{
  "site": "walmart.com",
  "searchQueries": ["espresso machine"],
  "productIds": ["2258193826"],
  "deliveryZip": "10001",
  "maxResults": 20,
  "maxPagesPerQuery": 1
}
```
- `site`: `walmart.com` | `walmart.ca` | `walmart.com.mx` | `walmart.co.cr` | `bodegaaurrera.com.mx`. Keyword search works on walmart.com, walmart.ca and walmart.co.cr; the Mexican sites take item IDs or links only.
- `productIds` (the number at the end of a walmart.com/ip/… link) or `productUrls` for known items, up to 500 together; `searchQueries` up to 50. walmart.co.cr has no item IDs: use product links there.
- `storeId`, `deliveryZip` and `fulfillment` (`shipping` | `delivery` | `pickup`) localize price and stock. `pickup` needs `storeId`; `delivery` needs `storeId` or `deliveryZip`. Left empty, Walmart picks a store per page; each row names the store used.

Dataset row (camelCase), `recordType` `searchResult` or `product`: `itemId`, `title`, `brand`, `url`, `imageUrl`, `price`, `wasPrice`, `currency`, `unitPrice`, `inStock`, `availabilityStatus`, `fulfillmentMethods[]`, `fulfillmentText`, `deliveryDate`, `sellerName` (`Walmart.com` or a marketplace seller), `sellerId`, `rating`, `reviewCount`, `sponsored`, `position`, `searchQuery`, `upc`, `model`, `category`, `offerType`, `otherSellersCount`, `storeId`, `storePostalCode`, `storeCity`, `storeState`, `site`, `input`. `upc` and `model` come from product rows (item IDs), not search rows.

Key-value record `OUTPUT`: `status`, `site`, `storeContext`, `delivered`, `inputCounts`, `inputs[]`, `rejectedInputs[]`, `stopReason`, `warnings[]`, `pageChecks`.

---

## Target: `target-price-checker-scraper`

Price: USD 0.0015 per search or category row; a row read from a product page (TCIN or link) costs USD 0.0015 plus a USD 0.003 product-page fee; start USD 0.005 (256 MB). `maxResults` 1 to 1,000; `maxPagesPerQuery` 1 to 20 (24 products per page). Search: about 5 to 8 seconds per page. Product pages: 15 to 90 seconds each (the listing's December 2026 runs read three in 46 seconds; earlier runs took 60 to 90 seconds each); set `callOptions.timeout: 900` for more than 5 product pages.

Input:
```json
{
  "searchQueries": ["espresso machine"],
  "productIds": ["1010937670"],
  "categoryUrls": ["https://www.target.com/c/drip-coffee-makers-espresso-kitchen-appliances-dining/-/N-658ml"],
  "storeId": "1375",
  "deliveryZip": "10001",
  "maxResults": 20,
  "maxPagesPerQuery": 1
}
```
- US only. `productIds` are TCINs (the digits after `A-` in a product link); `productUrls` also work, up to 500 together. `categoryUrls` takes a category link or its ID (`658ml`). `storeId` and `deliveryZip` localize; `fulfillment` (`pickup` | `delivery` | `shipping`) needs `deliveryZip`, and `pickup` also needs `storeId`.

Dataset row (camelCase): `tcin`, `title`, `brand`, `price`, `priceMax`, `priceText`, `regularPrice`, `onSale`, `promotion`, `currency`, `pickupAvailable`, `pickupMessage`, `deliveryAvailable`, `deliveryMessage`, `shippingAvailable`, `shippingMessage`, `rating`, `reviewCount`, `upc`, `dpci`, `category`, `categoryPath`, `badges[]`, `imageUrl`, `url`, `priceScope` (`online` | `store`), `storeId`, `storeName`, `source` (`searchPage` | `categoryPage` | `productPage`), `input`, `searchQuery`, `position`. `upc` and store availability come from product-page rows only.

Key-value record `OUTPUT`: `status`, `storeContext`, `delivered`, `productPageRows`, `listingRows`, `chargedEvents`, `inputCounts`, `inputs[]`, `stopReason`, `warnings[]`.

---

## Lowe's: `lowes-products-scraper`

Price: USD 0.002 per row; a row read from a product page (product ID, product link, or a search for an exact Item # or model number that opens the product's page) adds a USD 0.003 product-page fee; start USD 0.005 (256 MB). `maxResults` 1 to 1,000. US only, one store per run. In the listing's test runs one or two search keywords took about 50 to 60 seconds and a 20-row run with a product page about two and a half minutes; the default run timeout is 600 seconds.

Input:
```json
{
  "storeId": "1140",
  "searchQueries": ["cordless drill"],
  "productIds": ["5014148635"],
  "maxResults": 20
}
```
- `storeId` is required: the number at the end of the store's page link (`1140` from lowes.com/store/FL-Oviedo/1140, 1 to 4 digits). Every row is priced for that store and names it. Ask the user for their store number or store page link; never guess one. A number Lowe's does not know stops the run with a message and no charge. To compare stores, run once per store.
- `productIds`: the number at the end of a lowes.com/pd/… link (4 to 10 digits), not the Item # on the shelf tag. `productUrls`: lowes.com product links. Up to 500 together. Category (`/pl/`) and search links are refused.
- `searchQueries`: up to 50 keywords. Each returns the first results page only (up to 24 products, sponsored placements marked). An exact Item # or model number (for example `DCD793D1`) usually opens that product's page and comes back as a product-page row with the fee.

Dataset row (camelCase): `productId`, `itemNumber`, `modelNumber`, `upc`, `title`, `brand`, `price`, `priceMax`, `wasPrice`, `savingsPercent`, `savingsAmount`, `savingsEndDate`, `priceType` (`STORE` | `NETWORK`, the same price at every store | `SOS`, shipped from a supplier), `currency` (`USD`), `pricePerUnit`, `storeStock`, `pickupAvailable`, `pickupQuantity`, `pickupDate`, `deliveryAvailable`, `deliveryDate`, `shippingAvailable`, `shippingDate`, `freeShipping`, `aisle`, `bay`, `rating`, `reviewCount`, `badges[]`, `isSponsored`, `soldByThirdParty`, `categoryPath`, `specifications`, `imageUrl`, `url`, `storeId`, `storeName`, `storeCity`, `storeState`, `storeZip`, `source` (`productPage` | `searchPage`), `input`, `searchQuery`, `page`, `position`, `scrapedAt`. `upc`, `aisle`, `bay`, `specifications` and `shippingDate` come from product-page rows only; `freeShipping` from search rows only.

Data notes from the listing: `price` is the online price for the chosen store (Lowe's says its stores do not honor online pricing, so a shelf price can differ) and is `null` when Lowe's hides the price until checkout. A product-page row can show `storeStock` 0 while `pickupQuantity` is above 0 (stock transferred from a warehouse).

Key-value record `OUTPUT`: every input with its status (`ok`, `empty`, `not-found`, `rejected`, `failed`, `skipped`), the stores used, the stop reason and the charged events.

---

## Menards: `menards-products-scraper`

Price: USD 0.002 per row; a row read from a product page (item ID, SKU, product link, or a search that opens one product's page) adds a USD 0.0035 product-page fee; start USD 0.005 (256 MB). `maxResults` 1 to 1,000; `maxPagesPerQuery` 1 to 10 (up to 40 products per page, default 3). US only, one store per run. The default run timeout is 600 seconds.

Input:
```json
{
  "storeId": "3145",
  "searchQueries": ["cordless drill"],
  "productIds": ["3691636"],
  "filters": ["inStockToday"],
  "maxResults": 20,
  "maxPagesPerQuery": 1
}
```
- `storeId` is required: the 4-digit number at the end of the store's page link (`3145` from menards.com/main/storeDetails.html?store=3145). Every row is priced for that store and names it. Ask the user for it; never guess one. A number Menards does not know stops the run after the first input with no charge. To compare stores, run once per store.
- `productIds`: the Menards item ID after `p-` in a product link (10 to 19 digits) or the 7-digit Menards SKU from the shelf tag. `productUrls`: menards.com product links. Up to 500 together. Category (`c-`) and search links are refused.
- `searchQueries`: up to 50 keywords. A SKU or model number usually opens that product's page and comes back as a product-page row with the fee. `filters` (search only): `inStockToday`, `pickupAtStore`, `delivery`; Menards treats pickup and delivery as one group, so choosing both lists products that offer either.

Dataset row (camelCase): `productId`, `sku`, `modelNumber`, `title`, `subtitle`, `url`, `imageUrl`, `price` (the store's price or sale price, before any rebate), `priceLabel` (`PRICE`, `SALE PRICE`), `onSale`, `rebateText` (for example `11% REBATE*`), `rebatePercent`, `rebateAmount`, `rebateGoodThrough`, `priceAfterRebate`, `valueAfterRebateInCartOnly`, `unitOfMeasure`, `priceLines[]`, `currency` (`USD`), `storeId`, `storeName`, `storeStock`, `aisleLocation`, `pickupAvailable`, `deliveryAvailable`, `deliveryText`, `availability`, `categoryPath`, `description`, `images[]`, `source` (`productPage` | `searchPage`), `searchQuery`, `page`, `position`, `input`, `scrapedAt`. `modelNumber`, `rebateGoodThrough`, `aisleLocation`, `categoryPath`, `description` and `images` come from product-page rows only. No rating or review fields.

Data notes from the listing: the Menards rebate is a mail-in rebate paid as store credit, not an instant discount. Report `price` as the price and `priceAfterRebate` separately as "value after rebate"; never present it as the price paid. `rebateAmount` and `priceAfterRebate` are `null` when the item has no rebate or when Menards shows the value only in the cart (`valueAfterRebateInCartOnly: true`). A product the chosen store does not sell is not returned.

Key-value record `OUTPUT`: every input with its status (`ok`, `empty`, `not-found`, `rejected`, `failed`, `skipped`), the stores used, the stop reason and the charged events.

---

## eBay: `ebay-scraper`

Price: USD 0.01 per listing, start USD 0.006 (256 MB). Up to 20 queries per run; `maxResults` 1 to 200 per query. A small run took 55 to 96 seconds in the listing's test runs on 2026-12-10 (about 7 seconds per query on 2026-11-25); allow a minute or two.

Input:
```json
{
  "searchQueries": ["breville barista express"],
  "maxResults": 20,
  "condition": "Used",
  "buyingFormat": "BuyItNow",
  "includeSellerDetails": false,
  "freeShipping": false,
  "topRatedOnly": false
}
```
- `condition`: `all` | `New` | `Used` | `Refurbished`. `buyingFormat`: `all` | `Auction` | `BuyItNow`. Results are active listings on ebay.com, not sold or completed ones.
- `includeSellerDetails: true` opens each listing's item page to add the seller name, positive-feedback percentage and feedback score. It costs nothing extra per listing but adds one page per listing, so the run takes longer. Turn it on only when the user asks who sells the item or wants seller feedback.

Dataset row (camelCase): `itemId`, `title`, `price`, `priceMax` (set for multi-variation listings), `currency`, `condition`, `buyingFormat`, `itemUrl`, `imageUrl`, `seller`, `sellerRating`, `sellerFeedback`, `productRating`, `productRatingCount`, `soldCount` (units already sold from a multi-quantity listing), `shippingCost`, `itemLocation`, `bids`, `timeLeft`, `isTopRatedSeller`, `searchQuery`, `scrapedAt`. `seller`, `sellerRating` and `sellerFeedback` are `null` unless `includeSellerDetails` is on, because eBay search results do not show sellers; `condition` can be `null` too.

Key-value record `OUTPUT`: `status` (`DATA` | `PARTIAL` | `EMPTY` | `BLOCKED` | `REJECTED`), `delivered`, `duplicatesSkipped`, `queries[]` (per query: `delivered`, `pages`, `status`, `stopReason`), `warnings[]`.

---

## Google Shopping: `google-shopping-scraper`

Price: USD 0.005 per product, start USD 0.006 (256 MB). Up to 50 queries; `maxResults` 1 to 100 per query (Google lists about 60 distinct products). About 6 seconds per query.

Input:
```json
{
  "searchQueries": ["delonghi dedica ec685"],
  "maxResults": 20,
  "countryCode": "us",
  "languageCode": "en",
  "location": "New York,New York,United States",
  "sortBy": "relevance"
}
```
- `countryCode`: `us`, `gb`, `de`, `fr`, `ca`, `au`, `jp`, `in`, `br`, `mx`, `es`, `it`, `nl`, `se`, `no`, `dk`, `fi`, `pl`, `sg`, `ae`. `languageCode` to match.
- `sortBy`: `relevance` | `price_low` | `price_high` | `review_score`. A sort cannot be combined with `minPrice` or `maxPrice` (Google drops the sort), so send one or the other.

Dataset row (camelCase): `title`, `price` (text), `priceValue`, `currency`, `oldPrice`, `oldPriceValue`, `source` (the merchant, for example `Target`), `productUrl` (a Google Shopping link), `productId`, `imageUrl` (often an embedded data image; do not show it), `rating`, `ratingCount`, `delivery`, `position`, `searchQuery`, `scrapedAt`.

Key-value record `OUTPUT`: `status`, `delivered`, `queries[]` (per query: `delivered`, `status`), `country`, `location`, `stopReason`, `warnings[]`.

---

## Shopify stores: `shopify-store-scraper`

Price: USD 0.005 per product, USD 0.005 per collection, USD 0.01 per contact record, USD 0.01 per store-intel record, USD 0.0019 per review; start USD 0.006 (256 MB). `maxProducts` 1 to 10,000 per store. A catalog-only run takes seconds to a minute per store; with `includeReviews` on, every product page is read too (about 15 seconds per product in testing).

Input:
```json
{
  "storeUrls": [{"url": "https://www.allbirds.com"}],
  "maxProducts": 50,
  "includeReviews": false,
  "maxReviewsPerProduct": 0,
  "scrapeCollections": false,
  "scrapeContactInfo": false,
  "scrapeTechStack": true,
  "requestDelayMs": 500
}
```
- `storeUrls` are objects with `url`; product links are reduced to the store. It does not discover stores: the user brings the list. Stores locked to visitors and non-Shopify sites return no products.
- Always set `includeReviews` explicitly: `false` for a catalog and pricing audit (fast), `true` only when ratings or sales estimates are wanted. `maxReviewsPerProduct` above 0 also returns review rows.
- `scrapeTechStack: true` adds one store-intel row (apps by category, theme); `scrapeContactInfo: true` adds one contact row (public store email, phone, social links); `scrapeCollections: true` adds collection rows.

Dataset rows (snake_case) by `recordType`:
- `product`: `store_url`, `product_id`, `title`, `handle`, `brand`, `category`, `tags[]`, `description`, `product_url`, `current_price`, `original_price`, `min_price`, `max_price`, `discount_percentage`, `available`, `fully_out_of_stock`, `variant_count`, `options[]`, `variants[]`, `image_count`, `main_image`, `rating`, `review_count`, `estimated_monthly_sales`, `sales_estimate_basis`, `currency`, `published_at`, `created_at`, `updated_at`.
- `collection`: title, handle, description, product count, image.
- `contact`: `merchant_name`, `merchant_email`, `merchant_phone`, `merchant_address`, `social_facebook`, `social_instagram`, `social_twitter`, `social_tiktok`, `social_youtube`, `social_pinterest`, `contact_page_url`. Phone numbers without a tel: link are pattern matches and can be wrong.
- `storeIntel`: `shop_name`, `theme_name`, `theme_id`, `apps_installed[]`, `apps_by_category` (for example `{"SMS Marketing": ["Attentive"]}`), `apps_count`, `total_products`, `domain`.

`currency` on product rows is often `null`; prices are in the store's own currency, so say "in the store's currency" unless the storefront shows it. `estimated_monthly_sales` is the Actor's estimate from review counts (2 percent of buyers review by default), not real sales; always label it an estimate.

Key-value record `SUMMARY`: `stores_requested`, `products_scraped`, `collections_scraped`, `reviews_scraped`, `contacts_scraped`, `store_intel_scraped`, `stopped_by_charge_limit`, `stores_failed`, `stores_blocked`, `stopped_by_timeout`.

---

## TikTok Shop: `tiktok-shop-product-scraper`

Price: USD 0.01 per product, start USD 0.01 (256 MB). `maxResults` 1 to 500; `maxPages` 1 to 20 per keyword or store. US TikTok Shop only. About 5 to 10 seconds for 20 products. The run stops 20 seconds before its timeout (240 seconds by default) and keeps the products already saved; set a longer `callOptions.timeout` for several stores or many pages.

Input:
```json
{
  "mode": "search",
  "queries": ["phone case", "magsafe wallet"],
  "productUrls": ["https://www.tiktok.com/shop/pdp/1729587769570529799"],
  "shopUrls": ["https://www.tiktok.com/shop/store/goli-nutrition/7495794203056835079"],
  "sortBy": "top",
  "maxResults": 20,
  "maxPages": 1,
  "enrichProducts": false
}
```
- `mode`: `search` (`queries`, up to 20), `products` (`productUrls`, up to 100), `shop` (`shopUrls`, up to 20 store catalogs; `sortBy`: `top` for best sellers, `new_releases`). Send only the list the mode uses.
- `enrichProducts: true` adds variants, stock, category and seller rating at the same price, but is slower.

Dataset row (camelCase): `productId`, `title`, `url`, `region`, `price`, `originalPrice`, `currency`, `soldCount`, `rating`, `reviewCount`, `sellerId`, `sellerName`, `sellerUrl`, `sellerRating`, `sellerSoldCount`, `sellerProductCount`, `sellerFollowersCount`, `images[]`, `category`, `variants[]`, `stock`, `mode`, `query`, `inputSource`. Shop mode fills the seller fields; search rows often leave them and the rating `null`.

Key-value record `OUTPUT` (ignore `STATE`): `status` (`DATA` | `EMPTY` | other), `delivered`, `sourceErrors`, `warnings[]`, `stopReason`.

---

## Lazada (Southeast Asia): `lazada-products-scraper`

Price: USD 0.0027 per row, start USD 0.005 (256 MB). `maxResults` 1 to 1,000; `maxPagesPerQuery` 1 to 10 (40 products per page). About 10 to 60 seconds.

Input:
```json
{
  "searchQueries": ["usb c charger"],
  "country": "SG",
  "maxResults": 20,
  "maxPagesPerQuery": 1
}
```
- `country`: `SG` | `MY` | `TH` | `PH` | `ID` | `VN` (prices in SGD, MYR, THB, PHP, IDR or VND). `searchQueries` up to 20 per run. `productIds` (the number after `-i` in a product link) or `productUrls` for known items, up to 200 together; a product link is read on the storefront it names, whatever `country` says.

Dataset row (camelCase): `productId`, `skuId`, `country`, `storefront`, `title`, `url`, `imageUrl`, `price`, `priceText`, `originalPrice`, `currency`, `discountText`, `discountPercent`, `rating`, `reviewCount`, `soldText`, `soldCount`, `sellerName`, `sellerId`, `brandName`, `location`, `inStock`, `isSponsored`, `isLazMall` (official brand store), `highlights[]`, `searchQuery`, `position`.

Key-value record `OUTPUT`: `status`, `delivered`, `country`, `inputCounts`, `inputs[]`, `stopReason`, `warnings[]`.

---

## MercadoLibre (Latin America): `mercadolibre-product-seller-scraper`

Price: USD 0.025 per product, start USD 0.083 (512 MB, one event). `maxResults` 1 to 200 per run; **free Apify plans get at most 20 products per run**. Slow: every product page is rendered, about 60 to 100 seconds each, a few at a time. The run stops 20 seconds before its timeout (default 300 seconds), so always set `callOptions.timeout` to about 90 × products + 120 seconds (at most 3,600) and keep runs to 10 products or fewer unless the user accepts a long wait. Since build 1.0.28 (2026-11-25) it reads the current price, not the crossed-out one; the live build on 2026-12-11 is 1.0.30.

Input:
```json
{
  "startUrls": ["https://listado.mercadolibre.com.mx/cafetera-espresso"],
  "maxResults": 10,
  "maxPages": 1,
  "includeSellerDetails": true
}
```
- `startUrls` is required: search pages or product pages. Build a search URL as `https://listado.mercadolibre.<domain>/<keywords-joined-with-hyphens>`, for example `listado.mercadolibre.com.mx/cafetera-espresso`, `listado.mercadolibre.com.ar/iphone-17`, `listado.mercadolibre.cl/zapatillas-running`. Domains: `com.mx` (Mexico), `com.ar` (Argentina), `com.co` (Colombia), `cl` (Chile), `com.pe` (Peru), `com.uy` (Uruguay), `com.ec` (Ecuador), `co.cr` (Costa Rica) and the other `mercadolibre.com.<cc>` sites. Brazil (mercadolivre.com.br) is not accepted.
- Product pages: `…/p/MLA1055308917` catalog links or `…/MLM-123456789-title` item links. Search terms are best in the country's language (Spanish).
- `maxPages` 1 to 10 search pages (about 48 products each); a further page opens only when earlier pages did not fill `maxResults`.

Dataset row (camelCase): `productId` (for example `MLM2883102053`), `title`, `priceAmount` (the current price, in `currency`), `currency` (`MXN`, `ARS`, `COP`, `CLP`, `PEN`, `UYU`, `USD` for dollar listings, and others), `condition` (`Nuevo`, `Usado`, `Reacondicionado`), `availableQuantity` (a listing that says "+50 disponibles" gives 50, meaning 50 or more), `description`, `imageUrls[]`, `attributes` (object of the listing's specification table, for example `Marca`, `Modelo`), `seller` (`{name, profileUrl, reputation, salesText}`; `reputation` such as `MercadoLíder Platinum`, `salesText` such as `+10 mil ventas` is the seller's total, not this product's), `productUrl`, `sourceSearchUrl`, `scrapedAt`, `detailsFetched`, `warnings[]`. No rating or review count.

Key-value record `RUN_SUMMARY`: `outcome` (`data` | `empty` | `rejected` | other), `recordsDelivered`, `customResultEventsCharged`, `chargeLimitReached`, `freePlanLimitApplied`, `stopReason` (for example `maxResults (10) reached`, or `run time limit reached with N page(s) not opened; raise the run timeout for more products`), `blockedUrls[]`, `warnings[]`. When the stop reason is the run time limit, report the products delivered and offer a re-run with a longer `callOptions.timeout`.

---

## Magazine Luiza (Brazil): `magazineluiza-products-scraper`

Price: USD 0.002 per row; a row read from a product page (product codes, product links, and search or category rows when `includeProductDetails` is on) adds a USD 0.0015 product-page fee; start USD 0.005 (256 MB). `maxResults` 1 to 1,000; `maxPagesPerQuery` 1 to 25 (about 40 to 60 products per page, default 3). magazineluiza.com.br (Magalu) only; prices in BRL. In the listing's test runs a results page took about 5 seconds and a product page about 16 seconds.

Input:
```json
{
  "searchQueries": ["cafeteira expresso"],
  "productIds": ["240733300"],
  "includeProductDetails": false,
  "maxResults": 20,
  "maxPagesPerQuery": 1
}
```
- `productIds`: the code after `/p/` in a product link, 9 digits for items Magalu sells itself (`240733300`) or 10 letters and digits for marketplace items (`dd08bcehbf`). `productUrls`: product links. Each is one product-page row.
- `searchQueries`: keywords in Portuguese or English. `categoryUrls`: category (`…/s/…`) or department (`…/l/…`) links; filters in the link are kept.
- `includeProductDetails: true` reads each search or category result's product page for the description, specifications, model and all images, and adds the product-page fee per row. Keep it `false` unless the user needs those fields.

Dataset row (camelCase): `productId`, `title`, `url`, `brand`, `price` (card price), `listPrice` (the "de" price; equal to `price` when there is no discount), `pixPrice`, `pixDiscountPercent`, `installmentCount`, `installmentAmount`, `installmentTotal`, `installmentInterestFree`, `currency` (`BRL`), `available`, `sellerId`, `sellerName`, `soldByMagalu` (`false` for marketplace sellers), `rating`, `reviewCount`, `category`, `subcategory`, `variant`, `imageUrl`, `sponsored`, `model`, `description`, `specifications`, `images[]`, `source` (`productPage` | `searchPage` | `categoryPage`), `input`, `searchQuery`, `listingUrl`, `page`, `position`, `scrapedAt`. `model`, `description`, `specifications` and `images` come from product-page rows only.

Data notes from the listing: prices are online prices without a delivery CEP, so there are no shipping costs or delivery dates. `price` is the card price (often split into installments) and `pixPrice` the lower price for paying with Pix; show both when they differ.

Key-value record `OUTPUT`: the outcome, rows delivered from product pages and from lists, charged events, the stop reason, rejected inputs and warnings. Unknown codes come back as not found and keywords with no products as empty; neither is charged.

---

## Rakuten Ichiba (Japan): `rakuten-japan-product-scraper`

Price: USD 0.005 per product, start USD 0.006 (512 MB, one event). `maxResults` 1 to 500 (default 50); `maxPagesPerQuery` 1 to 20 (default 3). Keyword or search-link results on search.rakuten.co.jp only; there is no lookup by product ID or product link. Prices in JPY.

Input:
```json
{
  "searchQueries": ["コーヒーメーカー"],
  "maxResults": 20,
  "maxPagesPerQuery": 1,
  "includeDetails": false
}
```
- `searchQueries`: up to 20 Japanese or English keywords. `startUrls`: up to 20 objects with `url`, search result links from `https://search.rakuten.co.jp/` (for a filtered or category search); when given, `searchQueries` is ignored. Always send one of the two: with both empty the Actor runs its own sample search.
- `includeDetails: true` opens each product page to add the description, category, availability and more images: one more request per product at the same price, so the run is slower.

Dataset row (camelCase): `productId`, `title`, `productUrl`, `searchUrl`, `shopName`, `price`, `priceText`, `currency` (`JPY`), `imageUrl`, `imageUrls[]`, `rating`, `reviewCount`, `shippingText`, `availabilityText`, `category`, `description`, `scrapedAt`. `category` and `description` are optional and filled by `includeDetails`. Each row names the shop that lists the product in `shopName`.

Key-value record `SUMMARY`: the run diagnostics. A run Rakuten blocks reports an error and returns no products.

---

## Daraz (Pakistan, Bangladesh, Sri Lanka, Nepal): `daraz-product-scraper`

Price: USD 0.0056 per product, start USD 0.006 (256 MB). `maxItems` 1 to 500 (default 20). Product page links from daraz.pk, daraz.com.bd, daraz.lk and daraz.com.np only: no keyword, category or store search. The Actor sends at most 12 page requests per minute, so allow about 5 to 45 seconds per product (in the listing's test runs three links took 17 seconds and five took 224 seconds); the default run timeout is 3,600 seconds.

Input:
```json
{
  "productUrls": [{"url": "https://www.daraz.pk/products/10-12-pvc-i880911068-s3900974109.html"}],
  "maxItems": 5
}
```
- `productUrls` are objects with `url`. Always send it: its default is the Actor's own sample product link. Category, store and search links are skipped.

Dataset row (camelCase): `recordType` (`product`), `productId`, `sku`, `title`, `productUrl`, `marketplace` (the Daraz domain), `imageUrl`, `imageUrls[]`, `price`, `originalPrice`, `currency` (for example `PKR`), `discountPercent`, `rating`, `reviewCount`, `soldCount`, `inStock`, `sellerName`, `sellerUrl`, `brand`, `categories[]`, `description`, `sourceType`, `searchQuery`, `scrapedAt`, `warnings[]`.

Data notes from the listing: Daraz loads the sale price, rating, review count, sold count and seller with a separate request that cloud runs often do not get. `price` is then the list price from the page data, `originalPrice` and `discountPercent` stay empty, and `warnings` says so. Report such a price as "list price; a discount may apply", and say the rating and seller were not available rather than that the product has none.

Key-value record `OUTPUT`: the outcome, the number of records pushed and charged, failed requests, the stop reason and warnings. A link Daraz answers with "not found" is listed there and not charged.

---

## Wildberries: `wildberries-scraper`

Price: USD 0.005 per product, start USD 0.006 (512 MB, one event). `maxResults` 1 to 500 (default 25). Product IDs (article numbers) or product links on wildberries.ru only: no keyword, category or seller search. About 3 products per second.

Input:
```json
{
  "productIds": ["176251700"],
  "startUrls": [{"url": "https://www.wildberries.ru/catalog/176251700/detail.aspx"}],
  "maxResults": 10
}
```
- `productIds`: numeric article numbers as strings. `startUrls`: objects with `url`, links in the form `https://www.wildberries.ru/catalog/<id>/detail.aspx`. The two lists are merged and deduplicated. Always send one: with both empty the Actor fetches its own sample product.

Dataset row (camelCase): `productId`, `groupId`, `name` (usually Russian), `brand`, `vendorCode`, `supplier` (the seller's shop name), `supplierId`, `supplierLegalName`, `productUrl`, `imageUrl`, `images[]`, `lastRecordedPrice`, `lastRecordedPriceDate`, `priceHistory[]` (`{date, price}`, weekly, in RUB), `currency`, `rating`, `reviewCount`, `color`, `category`, `parentCategory`, `categoryId`, `characteristics[]` (`{name, value}`), `description`, `createdAt`, `updatedAt`, `scrapedAt`, `sourceUrl`. `rating` and `reviewCount` cover every colour variant of the product card.

Data notes from the listing: the Actor does not read live prices or stock. `currentPrice`, `originalPrice`, `discountPercent`, `soldOut` and `availableQuantity` are always `null` and `sizes` is always empty. The only price is `lastRecordedPrice`, the newest entry of the public weekly price history, which can be several weeks old: always give it with `lastRecordedPriceDate` and never call it today's price.

Key-value record `SUMMARY`: the outcome (`DATA`, `EMPTY`, `BLOCKED`, `FAILED` or `REJECTED`), product IDs, products not found, charged product events, the stop reason and warnings. An ID with no product card is listed as not found and not charged.

---

## AliExpress: `aliexpress-products-reviews-sellers`

Price: USD 0.004 per record (product, review or seller rows are each one record), start USD 0.005 (512 MB, one event). `maxProducts` 1 to 500 unique products. About 5 to 10 seconds for 10 products.

Input:
```json
{
  "searchQueries": ["espresso machine"],
  "productUrls": [{"url": "https://www.aliexpress.com/item/1005008082049439.html"}],
  "maxProducts": 20,
  "includeReviews": false,
  "maxReviewsPerProduct": 5,
  "includeSellers": false,
  "currency": "USD",
  "shipToCountry": "US"
}
```
- `searchQueries` up to 20; `productUrls` are objects with `url` for exact product pages.
- Reviews and sellers are extra records at the same price each: keep `includeReviews` and `includeSellers` off unless the user wants them, or the row count (and cost) multiplies.
- `currency`: `USD` | `EUR` | `GBP` | `CAD` | `AUD` | `JPY` | `PKR`. `shipToCountry`: two-letter code.

Dataset rows (camelCase) by `recordType`: `product` (`productId`, `productUrl`, `title`, `imageUrl`, `price`, `originalPrice`, `currency`, `discountPercent`, `rating`, `reviewCount`, `soldCountText`, `sellerName`, `sellerId`, `storeId`, `sellerUrl`, `properties[]`, `skuProperties[]`, `searchQuery`), `review` (`productId`, `reviewId`, `reviewerName` masked, `reviewerCountry`, `rating`, `reviewText`, `reviewDate`, `options[]`, `imageUrls[]`, `sellerReply`), `seller` (store metrics when available: `sellerId`, `sellerName`, `sellerUrl`, `country`, `positiveFeedbackRate`, `totalFeedbackCount`, `topRatedSeller`, `metrics`).

Data notes: AliExpress often answers product-detail requests with a verification challenge. The run then ends with `OUTPUT.status` `PARTIAL`: products still come from search data (title, price, discount, sold count) but without seller details or localized pricing, and seller rows may be missing. Report it as partial, not as an error.

Key-value record `OUTPUT`: `status` (`SUCCEEDED` | `PARTIAL` | other), `products`, `reviews`, `sellers`, `totalRecords`, `warnings[]`.

---

## Alibaba (suppliers): `alibaba-products-suppliers-scraper`

Price: USD 0.0025 per product row; rows read from a product page (`productUrls`) add a USD 0.002 product-page fee; start USD 0.005 (256 MB). `maxResults` 1 to 15,000. A search page (about 60 products) takes from half a minute to three minutes (25 to 36 seconds for 25 products in the listing's December 2026 runs); product pages 20 to 90 seconds each, three at a time.

Input:
```json
{
  "searchQueries": ["espresso machine"],
  "productUrls": ["1601043752113"],
  "maxPages": 1,
  "maxResults": 20
}
```
- `searchQueries`: buyer keywords, up to 20 per run. `maxPages` 1 to 10; pages after the first are best-effort (Alibaba often refuses them), so prefer more specific keywords over more pages.
- `productUrls`: alibaba.com product links or bare product IDs, up to 100, for full details (price tiers, lead times, certifications, supplier facts).

Dataset row (camelCase): `productId`, `source` (`search` | `productPage`), `title`, `url`, `searchQuery`, `position`, `isSponsored`, `priceText`, `priceMin`, `priceMax`, `currency`, `priceTiers[]` (`{minQuantity, maxQuantity, price}`, product pages), `minOrderQuantity`, `minOrderUnit`, `soldCount`, `imageUrl`, `categoryPath[]`, `attributes[]`, `leadTimes[]` (`{minQuantity, maxQuantity, days}`), `certifications[]`, `supplierName`, `supplierUrl`, `supplierCountry`, `supplierYears`, `supplierVerification`, `supplierBadges[]`, `supplierBusinessType`, `supplierRating`, `supplierReviewCount`, `supplierResponseTime`, `supplierOnTimeDeliveryRate`, `supplierOnlineRevenue` (the supplier's online revenue band over the last 180 days, product pages), `productRating` and `productReviewCount` (the product's own review score, when the product page shows one), `originalPriceText`, `discountText`. Search rows leave tiers, lead times, certifications and some supplier facts `null`.

Key-value record `OUTPUT`: `status`, `delivered`, `resultEvents`, `productFeeEvents`, `inputCounts`, `inputs[]`, `stopReason`, `warnings[]`.

---

## Cost formula

cost = runs × start fee + charged rows × per-row price (+ product-page or record-type fees where listed).

Examples on the FREE tier: 20 Amazon search results ≈ USD 0.055; offers for 5 ASINs at 10 offers each ≈ USD 0.13; 20 Walmart results ≈ USD 0.055; 20 Target search results ≈ USD 0.035, 5 Target product pages ≈ USD 0.0275; 20 eBay listings ≈ USD 0.206; 20 Google Shopping products ≈ USD 0.106; a Shopify store audit of 100 products with tech stack ≈ USD 0.516; 20 TikTok Shop products ≈ USD 0.21; 20 Lazada products ≈ USD 0.059; 10 MercadoLibre products ≈ USD 0.333; 20 AliExpress products ≈ USD 0.085; 20 Alibaba products from search ≈ USD 0.055; 20 Lowe's or Menards search rows ≈ USD 0.045, 5 Lowe's product pages ≈ USD 0.03, 5 Menards product pages ≈ USD 0.0325; 20 Magazine Luiza search rows ≈ USD 0.045, 5 Magazine Luiza product pages ≈ USD 0.0225; 20 Rakuten products ≈ USD 0.106; 10 Daraz products ≈ USD 0.062; 20 Wildberries products ≈ USD 0.106.

Quote costs as "about": searches often return fewer rows than requested, and the user's Apify plan tier may be discounted.
