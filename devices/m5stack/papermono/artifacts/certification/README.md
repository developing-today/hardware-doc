# FCC equipment-authorization exhibits — `2AN3WM5PAPERMONO`

Retrieved **2026-09-11** from `fccid.io` with a non-browser User-Agent
(`curl/8.5.0`); every file magic-byte validated (`%PDF`) and SHA-256 re-verified
after the move. Filed here out of
[`archive/guides/research/artifacts/certification-and-market-2026-09-11/fcc/2AN3WM5PAPERMONO/`](../../../../../archive/guides/research/artifacts/certification-and-market-2026-09-11/fcc/2AN3WM5PAPERMONO/)
on **2026-09-20**.

> **This filing overturns a headline claim of the PaperMono record.** Until this
> pass, every document here stated that _no certification identifier of any kind
> exists for this board_. That was a correct reading of M5Stack's own site and a
> false conclusion about the world. The extraction is in
> [`../../certification.md`](../../certification.md), which is the document to
> read — not these PDFs.

| Field           | Value                                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| FCC ID          | **`2AN3WM5PAPERMONO`**                                                                                   |
| Grantee code    | `2AN3W`                                                                                                  |
| Product code    | `M5PAPERMONO`                                                                                            |
| Applicant       | M5Stack Technology Co.,Ltd 🇨🇳 (FRN `0026912345`)                                                         |
| Granted         | **2026-08-12** (application dated the same day)                                                          |
| Equipment class | **DTS** — Digital Transmission System · and **DXX** — Part 15 Low Power Communication Device Transmitter |
| Frequencies     | 2402–2480 · 2412–2462 · 2422–2452 · 903–914.9 · 13.56 MHz                                                |
| Test firm       | Shenzhen Accurate Technology Co., Ltd. (A2LA cert. **4297.01**)                                          |
| TCB             | Bay Area Compliance Laboratories Corp., Sunnyvale CA                                                     |
| Source page     | <https://fccid.io/2AN3WM5PAPERMONO>                                                                      |

## Retained in the repository

| File                                                                                             |     Bytes | SHA-256                                                            | Exhibit type           | Why it is kept                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------ | --------: | ------------------------------------------------------------------ | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`2AN3WM5PAPERMONO-internal-photos.pdf`](2AN3WM5PAPERMONO-internal-photos.pdf)                   | 1,368,012 | `e13d44bc9304b68568d3af83788749d66e5d92849bdfc2ce17303566ac4bd250` | Internal Photos        | **The only PCB photographs of this board that exist publicly.** 13 images, 944×708 at 200 ppi, 7 pp. Closes the record's standing "no imagery" gap                                                                                                                                       |
| [`2AN3WM5PAPERMONO-label-and-label-location.pdf`](2AN3WM5PAPERMONO-label-and-label-location.pdf) |   402,449 | `15ba1bf1127f1ea53d522c5336b741d07df00dbfe47d5263c005e5eafd60bb8b` | ID Label/Location Info | **Not a compliance label — M5Stack filed its full architecture-and-pinout diagram as the label artwork.** A 775×832 vector-quality raster naming every rail, regulator, I²C address and GPIO assignment, plus the Japanese MIC number. Second independent primary source for the pin map |

Retained total: **2 files, 1,770,461 B (1.69 MiB)**.

The second row is the reason this directory is worth opening. FCC "ID Label"
exhibits are normally a photograph of a sticker; this one is a complete system
block diagram, and it is the only place outside the schematic where several of
these facts are published at all. It is transcribed in full in
[`../../certification.md`](../../certification.md#5--the-label-exhibit-is-an-architecture-diagram).

## Archived out of the repository

Each has a self-sufficient placeholder beside it carrying its hash, byte size,
FCC document id, publication date and five reacquisition URLs. A reader without
the archive can recover any of them from the placeholder alone.

| Placeholder                                                                                                                         |     Bytes | Exhibit type     | Mined?              |
| ----------------------------------------------------------------------------------------------------------------------------------- | --------: | ---------------- | ------------------- |
| [`…-antenna-specification.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-antenna-specification.pdf.ARCHIVED.md)                                 | 2,362,575 | Test Report      | **yes — fully**     |
| [`…-sar-test-report.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-sar-test-report.pdf.ARCHIVED.md)                                             | 1,718,829 | RF Exposure Info | **yes — fully**     |
| [`…-user-manual.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-user-manual.pdf.ARCHIVED.md)                                                     | 1,433,361 | Users Manual     | **yes — fully**     |
| [`…-sar-eut-test-position-photos.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-sar-eut-test-position-photos.pdf.ARCHIVED.md)                   | 1,248,669 | RF Exposure Info | positions recorded  |
| [`…-sar-calibration-certificates.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-sar-calibration-certificates.pdf.ARCHIVED.md)                   |   830,308 | RF Exposure Info | lab provenance only |
| [`…-sar-scan-plots.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-sar-scan-plots.pdf.ARCHIVED.md)                                               |   476,275 | RF Exposure Info | **yes — fully**     |
| [`…-sar-return-loss-impedance-measurement.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-sar-return-loss-impedance-measurement.pdf.ARCHIVED.md) |   464,511 | RF Exposure Info | lab provenance only |
| [`…-external-photos.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-external-photos.pdf.ARCHIVED.md)                                             |   358,814 | External Photos  | superseded          |
| [`…-rf-exposure-information.pdf.ARCHIVED.md`](2AN3WM5PAPERMONO-rf-exposure-information.pdf.ARCHIVED.md)                             |   100,267 | RF Exposure Info | **yes — fully**     |

Archived total: **9 files, 8,993,609 B (8.58 MiB)**.

The split follows the precedent set by the already-filed sibling M5Stack
directories ([`dinmeter`](../../../dinmeter/artifacts/certification/README.md),
[`cardputer-adv`](../../../cardputer-adv/artifacts/certification/README.md)):
internal photographs and ID-label exhibits stay, bulky test reports and annexes
go. **Every archived exhibit that carries device information was mined before it
was moved** — if the archive vanished tomorrow,
[`certification.md`](../../certification.md) would still hold every certified
radio parameter, the SAR results, the antenna specification and the manual's
component list.

## Exhibits that were never fetched

Present in the filing index but not downloaded by the 2026-09-11 harvest. All
are public and reacquirable at the URLs below; none has been read, so nothing in
this record depends on them.

| Exhibit                            | Size     | FCC doc id | URL                                                                                                    |
| ---------------------------------- | -------- | ---------- | ------------------------------------------------------------------------------------------------------ |
| Test Report (main)                 | 1.6 MB   | 9552999    | <https://fccid.io/2AN3WM5PAPERMONO/Test-Report/Test-Report-9552999.pdf>                                |
| Test Report — WIFI                 | 5 MB     | 9552976    | <https://fccid.io/2AN3WM5PAPERMONO/Test-Report/Test-Report-WIFI-9552976.pdf>                           |
| Test Report — BLE                  | 2.8 MB   | 9552977    | <https://fccid.io/2AN3WM5PAPERMONO/Test-Report/Test-Report-BLE-9552977.pdf>                            |
| Test Report — LoRa                 | 1.8 MB   | 9552978    | <https://fccid.io/2AN3WM5PAPERMONO/Test-Report/Test-Report-LoRa-9552978.pdf>                           |
| Test Setup Photos                  | 490.9 KB | 9552974    | <https://fccid.io/2AN3WM5PAPERMONO/Test-Setup-Photos/Test-Setup-Photos-9552974.pdf>                    |
| Test Setup Photos                  | 624.9 KB | 9552997    | <https://fccid.io/2AN3WM5PAPERMONO/Test-Setup-Photos/Test-Setup-Photos-9552997.pdf>                    |
| Attestation Letter                 | 618.8 KB | 9552991    | <https://fccid.io/2AN3WM5PAPERMONO/Attestation-Statements/Attestation-Letter-9552991.pdf>              |
| Attestation Letter 2.911(d)(5)(i)  | 574.8 KB | 9552992    | <https://fccid.io/2AN3WM5PAPERMONO/Attestation-Statements/Attestation-Letter-2-911-d-5-i-9552992.pdf>  |
| Attestation Letter 2.911(d)(5)(ii) | 655 KB   | 9552993    | <https://fccid.io/2AN3WM5PAPERMONO/Attestation-Statements/Attestation-Letter-2-911-d-5-ii-9552993.pdf> |
| US Agent Attestation Letter        | 708.7 KB | 9552994    | <https://fccid.io/2AN3WM5PAPERMONO/Attestation-Statements/US-Agent-Attestation-Letter-9552994.pdf>     |
| FCC Agent Authorization Letter     | 648.7 KB | 9552989    | <https://fccid.io/2AN3WM5PAPERMONO/Letter/FCC-Agent-Authorization-Letter-9552989.pdf>                  |
| FCC Confidentiality Letter         | 572.7 KB | 9552990    | <https://fccid.io/2AN3WM5PAPERMONO/Letter/FCC-Confidentiality-Letter-9552990.pdf>                      |

**The four detailed radio test reports are the highest-value unfetched items.**
The SAR report cites two of them by number for data it does not itself contain
(`2604T59815E-RF-00B` for the 802.11b duty cycle, `2604T59815E-RF-00C` for the
NFC field measurement), and they are the only route to per-channel EIRP, band
edges, spurious emissions and the LoRa duty-cycle figure. Fetching them is the
single highest-return follow-up on this filing.

## Permanently withheld

Filed but **metadata-only** under a long-term confidentiality request
(`Long-Term Confidentiality: Yes`, `Short-Term: No`) — these were never published
and there is nothing to reacquire:

| Exhibit                   | Size     |
| ------------------------- | -------- |
| **Schematics**            | 1 MB     |
| **Block Diagram**         | 104.1 KB |
| **Operation Description** | 378.3 KB |

The withheld schematic is not a loss here: M5Stack publishes the schematic
itself, and the repository already holds it at
[`../schematic/`](../schematic/).

## Licensing and disposition

| Field                 | Value                                                                                                                                                                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Redistribution status | **`allowed`** — FCC equipment-authorisation exhibits are **US Government public records**, published by a federal agency under 47 CFR §2.1033. The agency asserts no copyright and the exhibits are routinely republished by mirrors. |
| Disposition           | `repository` (2 retained files, **unstaged**) / `archive` (9 placeholders)                                                                                                                                                            |
| Licence evidence      | statutory; no notice appears in the documents themselves                                                                                                                                                                              |

Method, URL templates and the measured user-agent matrix:
[`guides/research/finding-certification-records.md`](../../../../../guides/research/finding-certification-records.md).

Cited from [`../../README.md`](../../README.md),
[`../../certification.md`](../../certification.md),
[`../../gaps-and-conflicts.md`](../../gaps-and-conflicts.md) and
[`../../media.md`](../../media.md).
