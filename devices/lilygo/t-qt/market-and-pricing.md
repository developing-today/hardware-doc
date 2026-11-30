# Market and pricing — t-qt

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

| Product (store title) | Published  | Variant                                                             | SKU       | Price         | In stock |
| --------------------- | ---------- | ------------------------------------------------------------------- | --------- | ------------- | -------- |
| T-QT Pro              | 2022-09-21 | ESP32-S3FN4R2 [H579]                                                | `H579`    | **USD 9.05**  | ✅ yes   |
| T-QT Pro              | 2022-09-21 | S3FN4R2 Solder PIN [H590]                                           | `H590`    | **USD 9.48**  | ✅ yes   |
| T-QT Pro              | 2022-09-21 | S3FN4R2 With Shell [K192]                                           | `K192`    | **USD 11.50** | ✅ yes   |
| T-QT Pro              | 2022-09-21 | ESP32-S3FN8 Solder Pin [H628]                                       | `H628`    | **USD 10.35** | ✅ yes   |
| T-QT Pro              | 2022-09-21 | ESP32-S3FN8 Not Solder Pin [H588]                                   | `H588`    | **USD 10.05** | ✅ yes   |
| T-QT Pro              | 2022-09-21 | S3N8 With Shell [K191]                                              | `K191`    | **USD 11.88** | ✅ yes   |
| T-QT Pro              | 2022-09-21 | Only Shell [L926]                                                   | `L926`    | **USD 2.00**  | ✅ yes   |
| T-QT C6               | 2024-06-13 | China [For Worldwide] / T-QT C6 With Ring [H714-01]                 | `H714-01` | **USD 21.47** | ✅ yes   |
| T-QT C6               | 2024-06-13 | China [For Worldwide] / T-QT C6 [H714]                              | `H714`    | **USD 13.25** | ✅ yes   |
| T-QT C6               | 2024-06-13 | China [For Worldwide] / T-QT C6 With Ring (Non-Soldered ) [H714-02] | `H714-02` | **USD 21.47** | ✅ yes   |
| T-QT C6               | 2024-06-13 | Germany [ For Europe only] / T-QT C6 [H714]                         | `H714DE`  | **USD 18.23** | ✅ yes   |

Citation form required by [`guides/markets/vendor-comparison.md`](../../../guides/markets/vendor-comparison.md) § _A note on prices_, for the first row:

> _USD 9.05, 1 unit, retrieved 2026-09-11, `https://www.lilygo.cc/products/t-qt-pro`, ships from Shenzhen, CN_

### Normalisation and caveats

⚠ **Two distinct products.** T-QT **Pro** (ESP32-S3) USD 9.05–11.88 across 4R2/N8/shell variants; T-QT **C6** (ESP32-C6) USD 13.25–21.47. Only the Pro is FCC-granted. `L926` USD 2.00 is a shell.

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
