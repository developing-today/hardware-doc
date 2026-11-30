# Xteink S4 — acquisition

**No artifact was acquired, and none is known to be publicly available.**

## Clean-clone commands

None.

## Wanted artifacts

| Artifact                                                          | Reacquisition | Notes                                                                                                                                |
| ----------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Any S4 firmware image or `getprop` dump                           | **`manual`**  | Requires an owner with ADB. Would establish the SoC, board name and Android build — the single largest gap                           |
| AliExpress / JD listing capture                                   | **`manual`**  | Would give price, dimensions, resolution and the charging connector. Chinese marketplaces were a **declared exclusion** this session |
| Vendor announcement image (the ¥299/¥339 spec sheet)              | **`manual`**  | Referenced by [r/XTEINK `1stni9p`](https://old.reddit.com/r/XTEINK/comments/1stni9p/); the image itself was not retrieved            |
| "Todo lo que se sabe hasta hoy del Xteink S4"                     | **`manual`**  | Spanish community round-up, [r/microreaders `1t6yeou`](https://old.reddit.com/r/microreaders/comments/1t6yeou/), 2026-05-08          |
| Xiaohongshu / Douyin vendor posts                                 | **`manual`**  | **The vendor's primary channel.** Not searched                                                                                       |
| YouTube `youtube.com/shorts/-5-tvnOeOk0` and the associated video | **`manual`**  | Linked from [r/xteinkereader `1sqawqd`](https://old.reddit.com/r/xteinkereader/comments/1sqawqd/), 2026-04-20                        |
| Teardown                                                          | **`lost`**    | None exists                                                                                                                          |

## Verification

`manifest.json` carries an **empty `artifacts` list and a populated `wanted`
list**, so a verifier can distinguish "nothing fetched" from "nobody looked".
