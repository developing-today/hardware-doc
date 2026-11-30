# Xteink X4 — community reception

From **2,136** deduplicated Reddit posts retrieved **2026-09-04**. Evidence types:
**O** firsthand ownership · **M** firsthand measurement · **P** demonstrable
project · **I** informed interpretation · **Op** opinion · **H** hearsay.

**The X4 is the device that built this community.** It has more owner reports,
more projects and more cross-subreddit spillover than the rest of the family
combined.

## Where it began — a Chinese group buy, not a product launch

The earliest English-language sighting predates the vendor's international store
by **four months**:

> "**Xteink Star Pupil X4 (星瞳X4), 4.3" display, 74g, 5.9mm thin, strong magnetic
> back, it was €30 on a group-buy** … It's from group-buy. Search 星瞳X4"
> — [r/ereader `1leohjp`](https://old.reddit.com/r/ereader/comments/1leohjp/), **2025-06-18, 295 pts, 62 c** · **O**

Two things in that title are **not** what later sources say. It gives **74 g and
5.9 mm**; a February 2026 owner measured **80 g and ~7 mm**
([r/Ultralight `1r1jfny`](https://old.reddit.com/r/Ultralight/comments/1r1jfny/) · **M**).
Either two different builds exist, or one measurement includes a screen protector
(the later one says it does) and a case. **Unresolved** — see
[`gaps-and-conflicts.md`](gaps-and-conflicts.md).

The same thread explains the distribution model:

> "Group buying is a way that people use to buy small batch produced niche stuff
> as a group. … There's no link to buy because it's not available for sale to
> people outside the group yet. **The group is made up of mandarin speaking
> ereader fans from mainland China and Taiwan mostly.**" · **I**

and contains a claim that is **wrong** and worth flagging:

> "No, it also reads epubs and **it's running Linux**." · **H — incorrect**

It is not. The factory dump is an **Arduino-framework ESP-IDF 4.4.7 build** on an
ESP32-C3 with no MMU-capable OS. A confident, upvoted, false technical claim in
the single earliest thread — a good reason this tree treats forum technical
assertions as hearsay until they meet firmware.

## Reach

The X4 escaped the e-reader subreddits entirely:

| Subreddit                                                                              | Notable                                                                                                                                          |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| r/kindle                                                                               | _"Eink combo with button. Basic 4th vs Xteink X4. 2011 vs 2025"_ (45 pts); _"Funny size comparison picture of my two e-readers"_ (**1,156 pts**) |
| r/EDC                                                                                  | _"EDC as 18M student who hates the way tech has manifested in our lives"_ (**287 pts**)                                                          |
| r/writerDeck                                                                           | Someone built a two-screen writing deck from **two X4s** and a TMKB T63 keyboard (**230 pts**)                                                   |
| r/Ultralight                                                                           | 80 g mattered enough to review it there                                                                                                          |
| r/PaperRepublic                                                                        | An X4 magnet-mounted **inside an A6 leather portfolio** (88 pts)                                                                                 |
| r/PHBookClub, r/deinfluencingPH, r/kindleindia, r/Livros, r/pirataria, r/NepalBookClub | Genuinely global reach for a vendor with no distributor                                                                                          |
| r/koreader                                                                             | Multiple KOReader-sync threads                                                                                                                   |

## What owners actually say

**Positive, and consistently about the same thing — size and focus:**

> "This little guy singlehandedly got me out of my reading slump! … I'd say the X4
> is the perfect size for my big hands. **My phone screen time has probably
> dropped by like 40%**"
> — [r/XTEINK `1tsvz03`](https://old.reddit.com/r/XTEINK/comments/1tsvz03/), 581 pts · **O + Op**

Also: _"Very happy with my Xteink X4"_ (181 pts), _"Absolutely loving my Xteink
X4"_ (120 pts), _"After 2 weeks of use, I love it!"_ (107 pts), _"My Xteink X4
finally arrived, and it's fantastic"_ (83 pts).

**The USB-C loyalty**, which is the single most consistent X4-specific opinion:

> "Call me stubborn, but I'm **sticking with my X4 just because of the usb c
> port**. If it dies, I'm looking elsewhere. In the 8/9 months of me owning and
> using it extensively, I basically already got my money's worth and then some."
> — [r/XTEINK `1vw6haq`](https://old.reddit.com/r/XTEINK/comments/1vw6haq/), 2026-08-23 · **O + Op**

**And the counterweight**, from an owner of all three:

> "As someone with all 3, **the pro makes the other two feel obsolete.**"
> — same thread, 15 pts · **O**
>
> "I also have all 3. **The regular X4 definitely feels obsolete (and also
> literally discontinued).** The x3 is still a better form factor for carrying on
> the back of the phone… I do use the X4 Pro almost exclusively now"
> — same thread, 7 pts · **O**

## Reliability and failure

Three distinct signals, none of which supports a rate:

| Report                                                                                     | Date       | Type                    |
| ------------------------------------------------------------------------------------------ | ---------- | ----------------------- |
| _"**Do not step full body weight on your new XTEINK**"_ — r/ereader, **144 pts**           | 2026-05-02 | **O**, self-explanatory |
| _"**Received defective Xteink X4**"_ — r/ereader, 40 pts, 19 c                             | 2026-05-15 | **O**                   |
| _"**XTEINK 4 died: What's next?**"_ — r/ereader                                            | 2026-06-22 | **O**                   |
| _"micro SD card stuck in Xteink X4"_ — r/eink                                              | 2025-11-19 | **O**                   |
| _"After less than 3 months, the device decided to self-destruct"_ — r/XTEINK, 81 pts, 50 c | 2026-07-11 | **O**                   |

**Five failure anecdotes across 2,136 posts establishes that failures occur.** It
does not establish a failure rate, and this record does not claim one.

## Vendor relations — genuinely mixed

The founder's own introduction is the community's most-upvoted Xteink post:

> "I'm Crusoe, founder of Xteink, **a small team based in Shenzhen**."
> — [r/ereader `1o2203h`](https://old.reddit.com/r/ereader/comments/1o2203h/), **1,477 pts** · **O**

Xteink also entered a **commercial affiliate relationship with the third-party
firmware project** that replaces its own software — an unusual posture:

> "xteink has a 20% off sale happening right now and… you can now support
> CrossPoint by buying the **developer unlocked version** via crosspointreader.com.
> **We've been working with xteink for the past couple of weeks** to get an
> official link from our site where every purchase helps us fund development"
> — [r/xteinkereader `1uan67g`](https://old.reddit.com/r/xteinkereader/comments/1uan67g/), 338 pts · **P**

But not all of it is warm — _"Xteink appears to be all-in on corporate
self-immolation"_ (r/eink, 2026-04-30, 31 pts, 25 c · **Op**),
_"Xteink rip off?"_ (r/ereader, 23 pts, 35 c),
_"Don't leave them a review for a coupon, it doesn't work."_
(r/xteinkereader, 2026-08-13, 28 pts, 20 c · **O**).

**Weighting note:** one of the three subreddits is **vendor-operated**.
_"r/xteinkreader is the main sub and **it's run by the company**; there's another
one r/XTEINK which is opened by supporters"_ — and r/xteinkHax exists partly
because a post was **removed from the official sub**
([r/xteinkHax `1sbjsr3`](https://old.reddit.com/r/xteinkHax/comments/1sbjsr3/) · **I**).

## Third-party sales channels — contradicting "vendor-direct only"

Owners report buying X3/X4 units from **Amazon.ca**, **Amazon**, **AliExpress**
and **Xianyu** (Chinese eBay), with **different USB-lock states by channel**:

> "X3 from **Amazon**, light grey text, **unlocked** / X3 from their **official
> website**, light grey text but **locked** for some reason / X4 from
> **Aliexpress**, dark text, **locked**"
> — [r/XTEINK `1vkuhbi`](https://old.reddit.com/r/XTEINK/comments/1vkuhbi/), 2026-08-10 · **O**

That is a **firsthand, three-unit observation that lock state does not correlate
with channel in the obvious way**, and it directly contradicts any assumption that
"official = locked, marketplace = unlocked". Recorded because it is actionable:
**you cannot predict lock state before purchase.**

## An X4 v2 is coming

> "**Xteink told me the new X4 version 2 is coming in September.** I asked their
> Instagram and they were kind enough to answer me. No exact date though."
> — [r/xteinkereader `1vxsr0x`](https://old.reddit.com/r/xteinkereader/comments/1vxsr0x/), **2026-08-25**, 52 pts, 42 c · **I** (vendor-relayed)

Wishlist and rumour in that thread, all **H**: _"I think this is the rumored pogo,
no frontlight, larger battery model?"_; _"Leaked versions shows the X4 v2 with
pogos and another X4 with pogos, backlight and no touch."_ The most-upvoted reply
(32 pts) is a plea for exactly what the X4 already is, plus a light:

> "The only way I'd buy the X4 V2 is if it has: **1. USB-C 2. Front light 3. No
> touchscreen**. Basically, keep everything I like about the current X4, just add
> a front light. … I have a feeling they might switch to a pogo charger though,
> and if they do, **that would be a dealbreaker for me**." · **Op**

**Nothing about the X4 v2 is confirmed** beyond the vendor saying one is coming.

## Regulatory — an explanation for a gap

> "With the XTEink **lacking CE and FCC labels**, can they even legally sell it in
> the EU and US? Is this the reason we're not seeing any regional resellers?"
> — [r/xteinkereader `1rcjtb4`](https://old.reddit.com/r/xteinkereader/comments/1rcjtb4/), 2026-02-23 · **O**

and, from an X3 owner:

> "**Regulatory info is in software on mine, back is clean.**"
> — [r/XTEINK `1vkuhbi`](https://old.reddit.com/r/XTEINK/comments/1vkuhbi/) · **O**

**This explains why no FCC ID could be found for any Xteink device**: there is
apparently no external marking to read. See [`gaps-and-conflicts.md`](gaps-and-conflicts.md).

---

## ⚠ Correction, 2026-09-11 — Xteink FCC grants exist

The line(s) below, still present above and deliberately unedited, are **refuted**:

> _line 174:_ **This explains why no FCC ID could be found for any Xteink device**: there is

**Xteink is an FCC grantee.** Applicant **Shenzhen Xiaohu Xingtong Technology Co., Ltd.**, grantee code **`2BTR9`**, registered 2025-12-21, holding **five granted Original Equipment authorisations**:

| FCC ID           | Granted    | Device            |
| ---------------- | ---------- | ----------------- |
| `2BTR9-X4L`      | 2026-08-13 | XTEINK X4 Light   |
| `2BTR9-X4C`      | 2026-07-20 | XTEINK X4 Classic |
| `2BTR9-X4PRO`    | 2026-06-16 | XTEINK X4 Pro     |
| `2BTR9-XTEINKX4` | 2026-01-05 | XTEINK X4         |
| `2BTR9-XTEINKX3` | 2025-12-26 | XTEINK X3         |

The original finding confused **"no mark visible in a product photograph"** with **"no grant exists"**. Those are different claims, and only the first was tested.

- ✅ **Survives:** no FCC ID was legible on the exteriors photographed. Not re-tested.
- ❌ **Refuted:** any reading that these devices are uncertified or unauthorised for the US.

47 CFR §2.935 permits an **e-label** in software instead of a printed mark, which is ordinary for a device with a screen. **That is a likely explanation and it was not verified.**

The absence was never re-searched in 2026-09-04 because **no FCC ID was known and the grantee code had not been found**. Enumerating the grantee — not searching the product name — is what resolved it. Method: [`guides/research/finding-certification-records.md`](../../../guides/research/finding-certification-records.md).

Full record, with controls: [`certification-and-compliance.md`](certification-and-compliance.md).

Listed in [`research/passes/index-merge/corrections-requiring-review.md`](../../../research/passes/index-merge/corrections-requiring-review.md).
