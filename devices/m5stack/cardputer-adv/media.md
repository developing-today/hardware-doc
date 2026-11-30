# Cardputer ADV — images and provenance

> Snapshot **2026-09-04**. Machine-readable form: [`media/manifest.json`](media/manifest.json).

## Rights position

**No M5Stack product photograph or render is retained in this repository.**
[`vendors/m5stack`](../../../vendors/m5stack/README.md) §8 records that M5Stack product imagery
carries **no redistribution licence**; the PaperMono pass reached the same conclusion and
retained none either. Redistribution status for every vendor image below is therefore
**`unknown`** and disposition **`reference-only`** — URL, description and provenance recorded,
bytes not committed.

**Schematic sheet renders** are a different case only in degree: they are also unlicensed, but
they are _technical_ documents rather than marketing assets, and reading them was necessary to
produce this record. They were fetched into **scratch** (which lives in the separate archive
repository), used to make the crops that every transcribed value came from, and **not** committed
here. The schematic **PDF** itself _is_ retained under `artifacts/schematic/`, matching how this
repository already treats M5Stack schematics elsewhere.

## Vendor product imagery — recorded, not retained

| #    | URL                                                                                | Shows                                                                                                                               | Retrieved  | Rights                   |
| ---- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------ |
| 1–13 | `m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1178/Cardputer-Adv_{01..13}.webp`        | product renders: front, back showing the **CAP header**, edge with the **3.5 mm jack**, keyboard detail, base magnets, lanyard hole | 2026-09-04 | unknown / reference-only |
| 14   | `…/1178/K132-Adv-weight.jpg`                                                       | scale photo establishing **81.0 g**                                                                                                 | 2026-09-04 | unknown                  |
| 15   | `…/1178/Cardputer-Adv_14.jpg`                                                      | charging illustration accompanying the "switch must be ON" note                                                                     | 2026-09-04 | unknown                  |
| 16   | `…/1178/Cardputer-Adv_operation_01.jpg` + `…_operation.gif`                        | download-mode procedure                                                                                                             | 2026-09-04 | unknown                  |
| 17   | **`…/1178/IMU-Cardputer-Adv.jpg`**                                                 | **BMI270 axis orientation** — the only vendor image with information not available in text                                          | 2026-09-04 | unknown                  |
| 18   | `…/1127/K132_v11_04.webp`, `…/1127/K132-V11_21.jpg`                                | v1.1 comparison and charging images                                                                                                 | 2026-09-04 | unknown                  |
| 19   | `static-cdn.m5stack.com/resource/docs/products/core/Cardputer/img-a02d6727-….webp` | v1.0 render used in the comparison table — note the **different CDN host** for older assets                                         | 2026-09-04 | unknown                  |

⚠ Image 17 is the one worth fetching if you need it: IMU axis conventions differ between M5Stack
boards, and the orientation is **not** stated in text anywhere.

## Schematic sheet renders — in scratch, not committed

| File                                 | Source URL                                     | Size                   | Used for                                                                                                        |
| ------------------------------------ | ---------------------------------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------- |
| `adv-sch-page_01.png`                | `…/1178/Sch_M5CardputerAdv_v1.0_…_page_01.png` | 5848×4132, 1 053 746 B | power train: TP4057, CN809J, SY7088 + FB divider, LP3218DT1G ×3, **the DNP marking on R3/D3**                   |
| `adv-sch-page_02.png`                | `…_page_02.png`                                | 679 172 B              | **TCA8418 pinout, three explicit no-connects, R27–R34 22 Ω, the switch matrix, ROW-bus pairing, S1→Y7 / S2→Y3** |
| `adv-sch-page_03.png`                | `…_page_03.png`                                | 540 294 B              | ES8311, NS4150B, MSM381A3729H9BP, BMI270 with its printed `7-bit Address 69H`, PJ-342                           |
| `adv-sch-page_04.png`                | `…_page_04.png`                                | 205 150 B              | the EXT/CAP header P3                                                                                           |
| `v11-sch_01.png`, `v11-sch_02.png`   | `…/1127/Sch_M5Cardputer_sch_0{1,2}.png`        | 1 157 389 / 570 484 B  | **74HC138 pinout and the identical Y-net structure**                                                            |
| `stamps3a-sch_01.png`                | `…/1150/Sch_StampS3_v0.3.3_page_01.png`        | 1 483 535 B            | **AW35122FDR gating `BL_3V3`, WS2812 on `BL_3V3`, JW5712, USB front end with no bridge**                        |
| `522/Sch_M5StampS3_v0.2_page_01.png` | —                                              | **402 B, not a PNG**   | **does not exist** — recorded as a dead URL                                                                     |

### Crops derived from them

Nine crops made with `archive/devices/m5stack/shared-artifacts/cardputer/research-scratch/pngcrop.py`. Each is a **mechanical crop and
min-pool downscale** of a vendor render — **no annotation, no rotation, no watermark removal**.
Listed with their exact arguments in [`commands.md`](commands.md) §6, so any of them can be
regenerated byte-for-byte from the source PNG.

| Crop                      | Region (px)         | den   | What it established                         |
| ------------------------- | ------------------- | ----- | ------------------------------------------- |
| `crop-adv-kbd-u9.png`     | 200,800–1900,2150   | 2     | complete TCA8418 pin table                  |
| `crop-adv-kbd-matrix.png` | 1650,1300–3300,2900 | 2     | switch-array structure, `Y0..Y7` bus        |
| `crop-adv-kbd-s1s2.png`   | 1650,1380–2560,1800 | **1** | **S1→Y7, S2→Y3**                            |
| `crop-adv-kbd-rowbus.png` | 1600,850–3300,1420  | 2     | `ROW`_n_ → column pair (2n, 2n+1)           |
| `crop-v11-kbd-u7.png`     | 200,1350–1900,2150  | 2     | 74HC138 pin table, same R27–R34             |
| `crop-adv-pwr1.png`       | 200,200–2450,1300   | 3     | TP4057 + R1/R5, CN809J + R7, Q1–Q3          |
| `crop-adv-pwr2.png`       | 2400,200–4700,1300  | 3     | SY7088 + FB 75 k/22 k, **greyed-out R3/D3** |
| `crop-stamp-a.png`        | 200,200–3000,2200   | 4     | ESP32-S3FN8, antenna network, X1 40 MHz     |
| `crop-stamp-b.png`        | 2800,200–5800,2200  | 4     | **AW35122FDR → `BL_3V3` → WS2812**          |

## Images that would improve this record

| Wanted                                                            | Why                                                                                    |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Underside photo showing the **CAP header** with a scale reference | the only way to confirm the physical pin-1 marking against the three numbering schemes |
| **PCB photograph, board removed**                                 | would let a reader confirm the designator census independently and settle U1–U4        |
| **Silkscreen revision marking**, v1.0 vs v1.1                     | would settle conflict C3                                                               |
| A 1:1 crop of ADV sheet 3 around **U7 pins 4 and 9**              | would settle whether the BMI270 interrupts are routed                                  |
| A 1:1 crop of ADV sheet 1 around **P1**                           | would settle the Grove SCL/SDA conflict                                                |

The last two need no new hardware or rights — only another pass over PNGs already identified.
