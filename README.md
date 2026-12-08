# KaBuM Scraper - Price, Coupons, Cheapest Seller, Cart Saver

KaBuM (kabum.com.br) without login: keyword or photo search, product price (PIX and card), every coupon that works on each product, the same product for less, the live coupon list with rules and eligible products, and a cart saver that ranks the coupons for your whole cart.

**[Run it on Apify](https://apify.com/pomlabs/kabum-scraper?utm_source=github&utm_medium=readme&utm_campaign=kabum-scraper)**: no install, free credit on a new Apify account.

Get data from **KaBuM!** (kabum.com.br) **without login or cookies**: search by **keyword or photo**, any **product page** with the PIX and card price, list price, seller and **every coupon that works on it** with the price after the coupon, the **same product for less**, the **live coupon list** with dates, rules, quantity and eligible products, and a **cart saver** that takes several links and ranks every coupon for your whole cart.

## Why this one

- **One field for everything:** keywords, product links (`kabum.com.br/produto/...`) and product codes in the same list; auto mode picks the right action for each.
- **Coupons that really apply:** the coupon on the product badge, the coupons whose eligible list has the product and the store-wide ones (category exclusions checked), each with the saving in R$ on the PIX price and on the card price, and the price after the coupon.
- **Live coupon list:** every coupon on the KaBuM coupon page and on product badges, with start and end, status, quantity issued, first-purchase flag, full rules and the eligible products with prices.
- **Cart saver:** up to 30 links; for each item the cheapest same product and the best rated, and for the whole cart every coupon ranked by saving (KaBuM takes one coupon per cart, 1 unit per item), the best coupon and the final total.
- **Same product for less:** other listings and marketplace sellers of the same product, checked title by title (brand, model, capacity), with saving in R$ and %.
- **Photo search:** send a product photo and get the matching products.
- Clean fields in English, prices as numbers in R$. Failed lookups are free.

## Input

| Field | What it does |
|---|---|
| `queries` | Keywords, product links or product codes, one per line. Add ` x2` after a cart item for a quantity. |
| `mode` | `auto` (default), `search`, `image`, `product`, `cheaper`, `cart`, `coupons`. |
| `imageUrl` | Photo mode: a public image link or a `data:image/...;base64` string. |
| `maxResults` | Products per keyword, listings in cheaper, eligible products per coupon. |
| `keyword` | Coupons mode: only coupons with this word in the rule or in an eligible product title. |
| `ai` | Cheaper and cart: check the matches with AI (default on). |

## Output

Product row (part):

```json
{"type": "product", "id": "621162", "title": "SSD Kingston NV3, 1TB, M.2 2280, PCIe 4.0 x4, NVMe", "price": 1149.99, "listPrice": 1352.93, "priceWithCoupon": 1034.99, "seller": "KaBuM!", "coupons": [{"code": "SSDPROMO", "percent": 10.0, "saving": 115.0, "savingInstallments": 135.29, "priceWithCoupon": 1034.99, "end": "2026-12-08T23:59:00-03:00"}]}
```

`price` is the PIX (cash) price and `listPrice` the card price; `saving` is the coupon on the PIX price and `savingInstallments` on the card price.

Cart row (part): `items[]` with `product`, `choice`, `cheapest`, `bestRated`, `mostReviewed` and `options`, then `coupons[]` (each code with its saving over the whole cart and the eligible items), `currentTotal`, `newTotal`, `bestCoupon`, `couponSaving`, `totalWithCoupons` and `saving`.

Coupon row: `code`, `percent` or `amount`, `condition`, `couponStatus` (active or upcoming), `start`, `end`, `quantity`, `firstPurchaseOnly`, `terms`, `itemCount` and `items[]` with prices.

## Pricing

Pay per event: each product, comparison, cart, coupon or photo row is one event. Failed lookups are not charged.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~kabum-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["ssd 1tb"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/kabum-scraper").call(run_input={"queries": ["ssd 1tb"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add kabum-scraper "https://mcp.apify.com?tools=pomlabs/kabum-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=kabum-scraper)
