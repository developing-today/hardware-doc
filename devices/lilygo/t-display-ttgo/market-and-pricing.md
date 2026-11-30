# Market and pricing — t-display-ttgo

## Dated price observations — 2026-09-11 (certification/market pass)

Added **2026-09-11**, append-only. Earlier sections above are another session's work and are left exactly as written.

> ⚠ **Date note.** The session brief for this pass said 2026-09-07. The host clock, the `date:` response headers from two independent servers, and the `updated_at` field on every live product below all say **2026-09-11**. The later date is used because it is what actually happened. See `scratch/market-and-certification/README.md`.

### Method and source

Single request to the vendor's Shopify catalogue endpoint, `https://www.lilygo.cc/products.json?limit=250&page=<n>`, retrieved **2026-09-11**. This is the **strongest available evidence**: it returns `published_at`, `updated_at`, every variant, SKU, price and stock flag in one response, with no rendering and no scraping heuristics.

- **MSRP vs street price:** these are the **vendor's own list prices** — MSRP, not street. No discount, coupon or quantity break is reflected.
- **Currency:** USD as served by the store. No conversion was applied, so no conversion date applies. ⚠ LilyGO's USD prices carry odd cents (e.g. 8.04, 98.79), which is consistent with **machine conversion from CNY**; the underlying CNY price and its conversion date are **not exposed by the endpoint** and are therefore unknown.
- **Ships from:** Shenzhen, CN.
- **Stock evidence:** the per-variant `available` boolean, quoted verbatim below.
- **Condition:** new. **Genuine** — this is the manufacturer's own storefront.
- **Tax/duty:** not shown by the endpoint; not established.

### Observations

| Product (store title) | Published  | Variant                             | SKU    | Price         | In stock |
| --------------------- | ---------- | ----------------------------------- | ------ | ------------- | -------- |
| T-Display             | 2023-08-04 | 4MB [Q224]                          | `Q224` | **USD 8.04**  | ✅ yes   |
| T-Display             | 2023-08-04 | 16MB [Q125]                         | `Q125` | **USD 8.94**  | ✅ yes   |
| T-Display             | 2023-08-04 | 4MB With Shell [K163]               | `K163` | **USD 11.99** | ✅ yes   |
| T-Display             | 2023-08-04 | 16MB With Shell Soldered [K198]     | `K198` | **USD 12.99** | ❌ no    |
| T-Display             | 2023-08-04 | 16MB With Shell Non-Soldered [K164] | `K164` | **USD 12.99** | ✅ yes   |
| T-Display Case        | 2022-08-19 | T-Display Case [L925]               | `L925` | **USD 2.17**  | ✅ yes   |

Citation form required by [`guides/markets/vendor-comparison.md`](../../../guides/markets/vendor-comparison.md) § _A note on prices_, for the first row:

> _USD 8.04, 1 unit, retrieved 2026-09-11, `https://www.lilygo.cc/products/t-display`, ships from Shenzhen, CN_

### Normalisation and caveats

The original ESP32 T-Display: 4 MB USD 8.04, 16 MB USD 8.94, with shell USD 11.99–12.99. Case alone USD 2.17. **Still in stock in 2026** — an unusually long life for this class of board.

### Coverage not achieved, and why

The task asked for AliExpress, Amazon/eBay, Taobao/JD and used/refurbished sampling. **None was obtained.** Measured 2026-09-11 from this host:

| Channel                  | Result                                                          |
| ------------------------ | --------------------------------------------------------------- |
| AliExpress search        | HTTP 200 but **bot-wall page**                                  |
| `m5stack.aliexpress.com` | HTTP 200 but **bot-wall page**                                  |
| eBay search              | **HTTP 403**                                                    |
| Amazon search            | HTTP 200, **zero prices in the HTML** (JS shell)                |
| Taobao search            | HTTP 200, **34 KB SPA shell**, no listings                      |
| JD search                | HTTP 200, **2.7 KB shell**, no listings                         |
| Used / refurbished       | **not attempted** — every marketplace above was already blocked |

**No marketplace, clone or used-market price is reported, because none was observed.** A 200 response containing no prices is a failure, not a datum. This leaves the sweep's gap _partially_ open: official-store pricing is now dated and complete; **street, clone and used pricing remain unsampled.**

### Sample size

Inspected catalogue: **664 products** (`shop.m5stack.com`), **214** (`www.lilygo.cc`), **25** (`xteink.com`), enumerated in full on 2026-09-11. Statements of the form "no such product exists" above are against that complete enumeration, not against a search-result page.
