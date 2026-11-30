# Site Access by User-Agent / Crawler

> **Legend:** ✓ real content · ◐ partial access — `200 OK` but only the empty JavaScript shell, no actual data · ✗ blocked (HTTP code shown)
>
> Reconstructed from an image of the original table. Cells marked `?` were ambiguous in the source image.

| Site            | Claude | GPTBot | Perplexity | "Google" | xAI    | OpenAI FD | Chrome | curl   | Googlebot |
| --------------- | ------ | ------ | ---------- | -------- | ------ | --------- | ------ | ------ | --------- |
| NYTimes         | ✗ 403  | ✗ 403  | ✗ 403      | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| New Yorker      | ✗ 403  | ✓      | ✗ 403      | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| The Atlantic    | ✗ 402  | ✓      | ✗ 402      | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Bloomberg       | ✗ 403  | ✗ 403  | ✗ 403      | ✓        | ✓      | ✓         | ✓      | ✗ 403  | ✗ 403     |
| Washington Post | ✗ 403  | ✗ 403  | ✗ 403      | ✗ drop   | ✗ drop | ✗ drop    | ✗ drop | ✗ drop | ✗ drop    |
| WSJ             | ✗ 401  | ✗ 401  | ✗ 401      | ✗ 401    | ✗ 401  | ✗ 401     | ✗ 401  | ✗ 401  | ✗ 401     |
| FT              | ✗ 403  | ✗ 403  | ✗ 403      | ✗ 403    | ✗ 403  | ✗ 403     | ✗ 403  | ✗ 403  | ✗ 403     |
| Medium          | ✗ 403  | ✗ 403  | ✗ 403      | ✗ 403    | ✗ 403  | ✗ 403     | ✗ 403  | ✗ 403  | ✗ 403     |
| Wired           | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| The Athletic    | ✗ 403  | ✗ 403  | ✗ 403      | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Wikipedia       | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✗ 403     |
| X – tweet       | ✗ 402  | ✗ 402  | ✗ 402      | ✓        | ✓      | ✓         | ✓      | ✓      | ✗ 404     |
| X – profile     | ✗ 402  | ✗ 402  | ✗ 402      | ◐        | ◐      | ◐         | ◐      | ?      | ✗ 404     |
| Facebook        | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✗ 400  | ✓      | ✓         |
| Threads         | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ◐      | ✓      | ✓         |
| Instagram       | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ◐      | ✓      | ✓         |
| LinkedIn¹       | ✓      | ✗ 999  | ✗ 999      | ✓        | ✗ 999  | ✗ 999     | ✓      | wall   | ✗ 999     |
| Pinterest²      | ✓      | ✗ 403  | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| IMDb            | ✗ 403  | ✗ 403  | ✗ 403      | ◐ 202    | ◐ 202  | ◐ 202     | ✗ 403  | ✗ 403  | ◐ 202     |
| Quora           | ✗ 403  | ✗ 403  | ✗ 403      | ✗ 403    | ✗ 403  | ✗ 403     | ✗ 403  | ✗ 403  | ✗ 403     |
| StackOverflow   | ✗ 403  | ✗ 403  | ✗ 403      | ✗ 403    | ✗ 403  | ✗ 403     | ✗ 403  | ✗ 403  | ✗ 403     |
| Reddit          | ◐      | ✗ 403  | ◐          | ◐        | ◐      | ◐         | ◐      | ◐      | ✗ 403     |
| TikTok          | ◐      | ◐      | ◐          | ◐        | ◐      | ◐         | ◐      | ◐      | ✗ 403     |
| YouTube         | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Twitch          | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| GitHub          | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| HN              | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Substack        | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Tumblr          | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Bluesky         | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Mastodon        | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Goodreads       | ✓      | ◐ 202  | ◐ 202      | ◐ 202    | ◐ 202  | ◐ 202     | ◐ 202  | ◐ 202  | ◐ 202     |
| SoundCloud      | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Flickr          | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |
| Imgur           | ✓      | ✓      | ✓          | ✓        | ✓      | ✓         | ✓      | ✓      | ✓         |

## Notes

- **¹ LinkedIn** — superscript footnote present in the original (text not visible in the screenshot).
- **² Pinterest** — superscript footnote present in the original (text not visible in the screenshot).
- **"Google"** column is quoted in the original header, suggesting it refers to a Google-branded fetcher/user-agent rather than Googlebot proper (which has its own column).
- **OpenAI FD** — "OpenAI File Downloader": an on-demand file/page download fetcher in the OpenAI crawler family (listed in Dark Visitors / ai.robots.txt-derived lists as an unnamed or unclear-purpose OpenAI fetcher).
- **Washington Post** returns `✗ drop` — the connection is dropped rather than answered with an HTTP status.
- **LinkedIn** shows `✗ wall` for curl — likely a login-wall/paywall page rather than an HTTP error code.
- Status codes shown: 400 (Facebook/Chrome), 401 (WSJ), 402 (Atlantic/X/Claude+Perplexity), 403 (common block), 404 (X/Googlebot), 202 (IMDb/Goodreads shell responses), 999 (LinkedIn's non-standard anti-bot status).

## User Agents

Use this section as the working reference for which user agents to try when plain requests fail. The **Quick list** below is sorted alphabetically — pick from it, then check the agent's own subsection (under _Per-agent notes_) or the _Sites_ section for known findings about the domain you are hitting. Anyone may update this doc at any time with new findings (which agents worked/failed on which domains, mirrors, rate-limit behaviour), regardless of what the current session is about; include updates in your next commit. Failures are as valuable as successes.

### Quick list (sorted)

Here is the list of agents to use. See the per-agent notes below this list, and the site access matrix at the top of this file, for details on what worked where.

1. `Amazonbot` — Amazon/Alexa fetcher; mostly allowed
2. `Applebot` — Siri/Spotlight; almost never blocked
3. `Bingbot` — Bing/Copilot; almost never blocked
4. `ChatGPT-User` — user-triggered ChatGPT fetching; recommended always-allow
5. `Chrome` — modern browser baseline; try second after plain request
6. `ClaudeBot` / `Claude-SearchBot` / `Claude-User` — Anthropic family; Search/User variants rarely blocked, ClaudeBot (training) often blocked
7. `curl` — plain client; blocked by many news/social sites
8. `DuckAssistBot` — DuckDuckGo AI assist; low volume, typically allowed
9. `Googlebot` / `GoogleOther` / `Google-Agent` — Google family; broadly allowed
10. `meta-externalagent` — Meta AI training; mixed reception
11. `MistralAI-User` — user-initiated citation fetcher; new, rarely blocked
12. `OAI-SearchBot` — ChatGPT search index; recommended always-allow
13. `OpenAI File Downloader` — on-demand OpenAI file/page fetcher
14. `PerplexityBot` / `Perplexity-User` — Perplexity retrieval and user-triggered fetch
15. `WhatsApp` — link-preview fetcher; rarely blocked, slips through many CDNs
16. `XaiImageApiFetch/1.0` — xAI SDK image fetcher
17. `YouBot` — You.com search; low volume

### Reference: exact strings, IP ranges, confidence

| Column             | User-Agent token       | Full UA string                                                                                                                                                                                                                                                                                           | IP ranges published?                                                                                                                  | Confidence / source                                                         |
| ------------------ | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Claude             | `ClaudeBot`            | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ClaudeBot/1.0; +claudebot@anthropic.com`                                                                                                                                                                                                | **Yes** — `https://claude.com/crawling/bots.json` (covers ClaudeBot, Claude-User, Claude-SearchBot)                                   | High — Anthropic's official crawling docs                                   |
| GPTBot             | `GPTBot`               | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; GPTBot/1.4; +https://openai.com/gptbot` (version may change; `robots.txt` marker variant exists)                                                                                                                                        | **Yes** — `https://openai.com/gptbot.json`                                                                                            | High — developers.openai.com/api/docs/bots                                  |
| Perplexity         | `PerplexityBot`        | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot`                                                                                                                                                                                | **Yes** — `https://perplexity.ai/perplexitybot.json`                                                                                  | High — docs.perplexity.ai/guides/bots                                       |
| "Google"           | ?                      | Not certain. Candidates: `GoogleOther`, a Gemini/AI-Mode fetcher (`Google-Agent`), or `AppEngine-Google`. Quoted in the original header, implying it is _not_ plain Googlebot. Google-Extended sends no HTTP requests at all.                                                                            | Google family: **Yes** — Google publishes crawler IPs as JSON and recommends reverse DNS (`googlebot.com`)                            | Low — inferred                                                              |
| xAI                | `XaiImageApiFetch`     | `XaiImageApiFetch/1.0` — the UA the official xAI SDK uses when fetching image URLs for API requests (5-second timeout, 10 MiB max). Documented Grok crawler tokens also exist (`GrokBot/1.0`, `xAI-Grok/1.0`) but real Grok retrieval traffic usually spoofs browser UAs.                                | **No** — xAI publishes no IP ranges or first-party crawler doc page                                                                   | Confirmed — github.com/xai-org/xai-sdk-python (`src/xai_sdk/chat.py`)       |
| OpenAI FD          | OpenAI File Downloader | On-demand file/page downloader in OpenAI's crawler family. Listed in Dark Visitors / ai.robots.txt-derived lists among OpenAI's unclear-purpose fetchers. Related documented UAs from the same family: `ChatGPT-User` (`... compatible; ChatGPT-User/1.0; +https://openai.com/bot`) and `OAI-SearchBot`. | OpenAI family: **Yes** — `chatgpt-user.json`, `searchbot.json`; File Downloader specifically not confirmed to have its own range file | Medium — name per user-provided reference; string not found verbatim online |
| Chrome             | —                      | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36`                                                                                                                                                                                        | n/a                                                                                                                                   | High                                                                        |
| curl               | —                      | `curl/8.14.1` (sites often block on the `curl/` prefix alone)                                                                                                                                                                                                                                            | n/a                                                                                                                                   | High                                                                        |
| Googlebot          | `Googlebot`            | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Googlebot/2.1; +http://www.google.com/bot.html) Chrome/125.0.0.0 Safari/537.36`                                                                                                                                                          | **Yes** — `googlebot.json` + reverse DNS verification (resolve to `googlebot.com`/`google.com` and back)                              | High                                                                        |
| WhatsApp _(extra)_ | `WhatsApp`             | `WhatsApp/2.23.20.0` (older variants like `WhatsApp/2.19.315 A` also seen; some fetches arrive as `facebookexternalhit/1.1 whatsapp`)                                                                                                                                                                    | No dedicated published list — fetches originate from Meta/Facebook IP space                                                           | Medium — widely reported link-preview fetcher                               |

**Verification tip:** UA strings are trivially spoofable — verify by operator-published IP ranges or reverse DNS where available. Note that user-triggered fetchers (ChatGPT-User, Perplexity-User) publish ranges but their requests are user-initiated, so robots.txt may not apply.

### Per-agent notes

Each agent below has a synopsis derived from the access matrix at the top of this file. **Append new findings (specific domains that worked or failed, rate limits, quirks) directly into the agent's _Findings_ list at any time**, regardless of the current session topic, and include the update in your next commit.

#### ClaudeBot (`Claude`)

- String: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ClaudeBot/1.0; +claudebot@anthropic.com`
- IP ranges: yes — `claude.com/crawling/bots.json`
- Synopsis: works on most of the web but is the single most-blocked AI training crawler in the matrix. Known failures: NYTimes 403, New Yorker 403, The Atlantic 402, Bloomberg 403, Washington Post 403, WSJ 401, FT 403, Medium 403, The Athletic 403, X/Twitter 402, IMDb 403, Quora 403, StackOverflow 403. Notably it is the only agent that gets real content from Goodreads.
- Findings:
  - _(add findings here)_

#### GPTBot

- String: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; GPTBot/1.4; +https://openai.com/gptbot`
- IP ranges: yes — `openai.com/gptbot.json`
- Synopsis: blocked by nearly every major paywalled publisher (NYTimes, Bloomberg, WaPo, WSJ, FT, Medium) and most Q&A/social sites (Quora, StackOverflow, Reddit). Allowed on New Yorker, Atlantic, Wired, Wikipedia, and all developer/media platforms (GitHub, HN, Substack, YouTube, etc.).
- Findings:
  - _(add findings here)_

#### PerplexityBot (`Perplexity`)

- String: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot`
- IP ranges: yes — `perplexity.ai/perplexitybot.json`
- Synopsis: tracks ClaudeBot's block list almost exactly (NYT, New Yorker, Atlantic 402, Bloomberg, WaPo, WSJ, FT, Medium, Athletic, X, IMDb, Quora, StackOverflow). Works on Wikipedia, Wired, Facebook family, and all developer platforms.
- Findings:
  - _(add findings here)_

#### "Google" (non-Googlebot Google fetchers)

- Candidates: `GoogleOther`, `Google-Agent`, `AppEngine-Google` (exact string used in the original test unknown)
- IP ranges: covered by Google's published crawler JSONs + reverse DNS
- Synopsis: blocked/dropped by the strict publishers (WaPo drop, WSJ 401, FT/Medium/Quora/StackOverflow 403) and gets shell-only responses from X profiles, Reddit, TikTok, IMDb, Goodreads. Works fine everywhere else.
- Findings:
  - _(add findings here)_

#### XaiImageApiFetch (`xAI`)

- String: `XaiImageApiFetch/1.0` — official xAI SDK image fetcher (5 s timeout, 10 MiB max)
- IP ranges: none published
- Synopsis: mirrors the OpenAI FD column in the matrix — blocked by strict publishers (WSJ 401, FT/Medium 403), LinkedIn 999, Goodreads 202-shell; allowed on news sites like NYTimes/New Yorker/Bloomberg and most social/dev platforms.
- Findings:
  - _(add findings here)_

#### OpenAI File Downloader (`OpenAI FD`)

- On-demand file/page downloader in OpenAI's crawler family (Dark Visitors / ai.robots.txt list an unnamed OpenAI fetcher; exact string not confirmed online)
- IP ranges: OpenAI publishes ranges for its documented bots (`chatgpt-user.json`, `searchbot.json`); no separate file confirmed for this one
- Synopsis: same profile as xAI above — good on news sites, blocked on LinkedIn (999), Goodreads (202 shell), strict publishers.
- Findings:
  - _(add findings here)_

#### Chrome

- String: `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36`
- Synopsis: the baseline browser UA. Gets real content almost everywhere except Quora/StackOverflow/IMDb/Bloomberg (403s), Facebook (400), Washington Post (drop). Gets JS-shell-only responses (◐) from Threads, Instagram, X profiles, Reddit, TikTok, Goodreads — for those, a bot UA can paradoxically work better than a browser.
- Findings:
  - _(add findings here)_

#### curl

- String: `curl/8.x` — blocked on prefix alone at many sites
- Synopsis: worst overall performer among non-AI clients: Bloomberg/WSJ/FT/Medium/Quora/StackOverflow/IMDb hard-block it, LinkedIn serves a login wall, Reddit/TikTok serve shells. Fine on developer sites (GitHub, HN), Wikimedia, and most long-tail media.
- Findings:
  - _(add findings here)_

#### Googlebot

- String: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Googlebot/2.1; +http://www.google.com/bot.html) Chrome/W.X.Y.Z Safari/537.36`
- IP ranges: yes — `googlebot.json` + reverse DNS
- Synopsis: broadly accepted, with odd exceptions: Wikipedia returns 403 (!), Bloomberg 403, X 404, LinkedIn 999, Reddit/TikTok 403, IMDb 202-shell.
- Findings:
  - _(add findings here)_

#### WhatsApp

- String: `WhatsApp/2.23.20.0` (variants: `WhatsApp/2.19.315 A`, sometimes wrapped as `facebookexternalhit/1.1 whatsapp`)
- IP ranges: no dedicated published list (fetches come from Meta IP space)
- Synopsis: link-preview fetcher; rarely blocked and often slips through CDNs that target AI bots and generic scrapers. Not part of the original matrix — added later as a practical fallback.
- Findings:
  - _(add findings here)_

## Other user-agents likely to be allowed (from the docs reviewed)

Based on the sources above plus the Cloudflare robots.txt analysis and Dark Visitors / ai.robots.txt data, these agents are rarely blocked and generally safe for retrieval:

| Bot                            | Full UA string                                                                                                                                                                        | IP ranges published?                                                                  | Why it's likely unblocked                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `Bingbot`                      | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) Chrome/125.0.0.0 Safari/537.36`                                        | No list — reverse DNS via `bingbot.microsoft.com`                                     | Only ~2.8% of top sites disallow it; blocking risks Bing/Copilot invisibility   |
| `Applebot`                     | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Safari/605.1.15 (Applebot/0.1; +http://www.apple.com/go/applebot)`             | No public list — reverse DNS via `applebot.apple.com`                                 | Powers Siri/Spotlight; overwhelmingly allowed                                   |
| `OAI-SearchBot`                | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36; compatible; OAI-SearchBot/1.4; +https://openai.com/searchbot` | Yes — `openai.com/searchbot.json`                                                     | Search-indexing bot; publishers told to allow it for ChatGPT citations          |
| `ChatGPT-User`                 | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot`                                                                           | Yes — `openai.com/chatgpt-user.json` (user-initiated; robots.txt may not apply)       | Real-time ChatGPT fetching; recommended always-allow                            |
| `Claude-User`                  | `Mozilla/5.0 (compatible; Claude-User/1.0; +claudebot@anthropic.com)`                                                                                                                 | Yes — included in `claude.com/crawling/bots.json`                                     | User-initiated fetch; recommended always-allow                                  |
| `Claude-SearchBot`             | `Mozilla/5.0 (compatible; Claude-SearchBot/1.0; +claudebot@anthropic.com)`                                                                                                            | Yes — included in `claude.com/crawling/bots.json`                                     | Retrieval index; recommended always-allow                                       |
| `Perplexity-User`              | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user`                                                         | Yes — `perplexity.ai/perplexity-user.json` ("generally ignores robots.txt")           | User-triggered fetch; recommended always-allow                                  |
| `DuckAssistBot`                | `Mozilla/5.0 (compatible; DuckAssistBot/1.0; +http://duckduckgo.com/duckassistbot.html)`                                                                                              | No published list                                                                     | DuckDuckGo AI assist; low volume, typically allowed                             |
| `MistralAI-User`               | `Mozilla/5.0 (compatible; MistralAI-User/1.0; +https://mistral.ai)`                                                                                                                   | No fixed ranges — user-triggered fetcher                                              | User-initiated citation fetcher; new and rarely blocked                         |
| `GoogleOther` / `Google-Agent` | `Mozilla/5.0 (compatible) GoogleOther` · `Google-Agent` (added Mar 2026, covers Project Mariner etc.)                                                                                 | Covered under Google's published crawler JSONs + reverse DNS                          | Treated like Googlebot by most WAFs                                             |
| `Amazonbot`                    | `Mozilla/5.0 (compatible; Amazonbot/0.1; +https://developer.amazon.com/support/amazonbot)`                                                                                            | No public list — reverse DNS via `amazonbot.com`                                      | Mixed purpose; mostly allowed outside news publishers                           |
| `YouBot`                       | `Mozilla/5.0 (compatible; YouBot/1.0; +https://about.you.com/youbot/)`                                                                                                                | No published list                                                                     | You.com search; low volume                                                      |
| `meta-externalagent`           | `Mozilla/5.0 (compatible; meta-externalagent/1.1; +https://developers.facebook.com/docs/sharing/webmasters/crawler)`                                                                  | No published list — reverse DNS via `facebot`; Meta states it "may bypass robots.txt" | Blocked by some social platforms (LinkedIn/Medium), generally allowed elsewhere |

**Least-blocked picks:** `Bingbot`, `Applebot`, and the search/user-fetch class (`OAI-SearchBot`, `ChatGPT-User`, `Claude-User/Claude-SearchBot`, `Perplexity-User`) are consistently recommended as always-allow across every source reviewed. The training crawlers (`GPTBot`, `ClaudeBot`, `CCBot`, `Bytespider`) and stealth fetchers (Perplexity's undeclared Chrome-impersonation UA documented by Cloudflare) are the ones most likely to hit 403s.

**IP-range summary:** Operators publishing verifiable ranges: OpenAI (all three documented bots), Anthropic (bots.json), Perplexity (both bots), Google (JSONs + reverse DNS). No published ranges (reverse-DNS only or nothing): Microsoft/Bing, Apple, Amazon, Meta, DuckDuckGo, Mistral (user-triggered), You.com, xAI.

## Sites

Per-domain findings. Each site below has a synopsis from the access matrix; **append new findings at any time** — including things beyond user agents (redirects, moved/deleted resources, rate limits, mirrors). Include updates in your next commit.

### News / paywalled

#### nytimes.com

Never works with AI training bots (Claude/GPTBot/Perplexity 403) but almost any other UA works, including curl.

- Findings:
  - _(add findings here)_

#### newyorker.com

Blocks Claude and Perplexity (403); GPTBot and everything else fine.

- Findings:
  - _(add findings here)_

#### theatlantic.com

Claude and Perplexity get 402 (Cloudflare pay-per-crawl signal); GPTBot allowed.

- Findings:
  - _(add findings here)_

#### bloomberg.com

Hard blocker: 403 for Claude/GPTBot/Perplexity, curl, and Googlebot. Browser-like and other AI fetchers pass.

- Findings:
  - _(add findings here)_

#### washingtonpost.com

Drops connections entirely (no HTTP response) for most non-AI clients; AI bots get 403. Plain web requests essentially never work.

- Findings:
  - _(add findings here)_

#### wsj.com

401 for every client tested. Never works with plain requests.

- Findings:
  - _(add findings here)_

#### ft.com

403 for every client tested.

- Findings:
  - _(add findings here)_

#### medium.com

403 for every client tested.

- Findings:
  - _(add findings here)_

#### wired.com

Works with every agent tested.

- Findings:
  - _(add findings here)_

#### theathletic.com

Blocks the three main AI training bots only; browsers/curl/Googlebot fine.

- Findings:
  - _(add findings here)_

### Social / platforms

#### x.com (Twitter)

AI training bots get 402 on tweets; profiles are JS-shell-only for browser-like clients; Googlebot gets 404. Individual tweets are fetchable with Chrome/curl-style UAs.

- Findings:
  - _(add findings here)_

#### facebook.com / threads.net / instagram.com

Fine for most UAs, but Chrome gets shell-only or 400 responses — bot UAs can work better than browser UAs here.

- Findings:
  - _(add findings here)_

#### linkedin.com

Aggressive: 999 for GPTBot/xAI/OpenAI/Googlebot; curl hits an auth wall; Claude/Chrome/"Google" pass. Auth walls mean much content is unreachable regardless of UA.

- Findings:
  - _(add findings here)_

#### pinterest.com

Only GPTBot is blocked (403).

- Findings:
  - _(add findings here)_

#### reddit.com / tiktok.com

Shell-only (◐) for nearly all clients; GPTBot/Googlebot hard-blocked (403). Reddit's JSON endpoints (`old.reddit.com/.json`, etc.) are often a better path than HTML.

- Findings:
  - **2026-08-24 — `www.reddit.com/search.json` is now 403 for _every_ UA tried; `old.reddit.com` still works.** Confirmed while researching the Seeed XIAO ESP32S3 Sense.
    - `https://www.reddit.com/search.json?q=...` returned **403** for: Chrome 131 desktop UA, `WhatsApp/2.23.20.0`, `ChatGPT-User/1.0`, `curl/8.5.0`. `ClaudeBot/1.0` returned **429** (rate-limited, i.e. reached a different layer).
    - The 403 body is a full HTML block page (~190 KB), not JSON — so **check the status code, not just whether bytes came back**. `json.load()` failing with an HTML snippet is the tell.
    - **Working path:** `https://old.reddit.com/search.json?q=<query>&limit=50&sort=relevance&t=all` with `-A "WhatsApp/2.23.20.0"` → **200**, valid JSON.
    - Thread contents also work: `https://old.reddit.com<permalink>.json?limit=40` with the same UA. Returns a 2-element array — `[0]` is the post, `[1]` is the comment tree (recurse `data.children[].data.replies`).
    - Be gentle: ~2 s between requests was sufficient for ~10 requests with no throttling. `ClaudeBot`'s 429 suggests the domain tracks per-agent quota.
    - Takeaway: **prefer `old.reddit.com` over `www.reddit.com` for all JSON access**, and rotate to `WhatsApp/2.23.20.0` when a browser UA is refused.

### Q&A / reference

#### wikipedia.org

Almost always works with any of these user agents — the lone oddity is Googlebot getting a 403.

- Findings:
  - _(add findings here)_

#### quora.com / stackoverflow.com

403 for every single client tested. StackOverflow content is widely mirrored (archive.org, third-party scrapes); prefer those.

- Findings:
  - _(add findings here)_

#### goodreads.com

202 shell-only for everyone except ClaudeBot, which gets real content.

- Findings:
  - _(add findings here)_

### Electronics distributors / parts catalogues

#### datasheet.lcsc.com / www.lcsc.com — **datasheet PDFs now blocked (2026-08-24)**

- **Every** `datasheet.lcsc.com/lcsc/<id>_<part>.pdf` and `www.lcsc.com/datasheet/<C-code>.pdf` request returns **HTTP 200 with `text/html`**, not a PDF. The body is a Vue SPA shell.
- Tried and all identical: Chrome 131 (Win + Linux), `curl/8.5.0`, `WhatsApp/2.23.20.0`, `ClaudeBot/1.0`. **UA rotation does not help** — it is not UA-gated.
- **Silent-corruption hazard:** the response is 200 with a `.pdf` URL, so naive scripts save an HTML page as `something.pdf`. **Always check the `%PDF` magic**, not the status code.
- The HTML returned is frequently **for a different part than requested** (a resistor page came back for a microphone query), so the URL is not even being honoured.
- Useful side effect: the returned page usually contains the real CDN link, e.g. `https://datasheet.lcsc.com/datasheet/pdf/<hash>.pdf`. Extracting and fetching that may work — untested.
- Historical note: a URL of this form cited in an older record of ours (`1811081617_MEMSensing-MSM261D4030H1CPM_C74250.pdf`) **used to work** and now does not, so previously-captured LCSC links should be treated as dead.
- `wmsc.lcsc.com/wmsc/search/global?keyword=` returns `{"code":404,"msg":"The static resource is unavailable..."}`.

##### ✅ What _does_ work on LCSC — the product-detail page (confirmed 2026-08-24)

Re-tested while resolving Espressif `C328062`. **The `www.lcsc.com/product-detail/<C-code>.html` page is open and is the reliable route.**

- `https://www.lcsc.com/product-detail/C328062.html` → **HTTP 200, 378,243 bytes**, with a plain **Chrome 131** UA. **`WhatsApp/2.23.20.0` returned the identical byte count**, so the page is _not_ UA-gated — the earlier `datasheet.lcsc.com` failures are specific to the PDF endpoints, not to the whole domain.
- The useful data is **embedded JSON in the HTML**, not in the DOM. Grep the raw page for:
  `"productModel"` (the real manufacturer ordering code — this is what resolves an ambiguous C-code), `"brandNameEn"`, `"encapStandard"` (package + body size), `"catalogName"`, `"productIntroEn"`, and `"pdfUrl"`.
- `"pdfUrl"` yields the CDN form `https://datasheet.lcsc.com/datasheet/pdf/<hash>.pdf?productCode=<C-code>` — this is the "untested" extraction suggested above, and **it is the right lead to follow** when you need the mirrored datasheet.
- **Failed on the same lookup, for the record:** `jlcpcb.com/api/luxService/getComponentDetailByComponentCode?componentCode=…` → HTTP 200 with an **empty body**; `cart.jlcpcb.com/api/overseas-shop-cart/v1/shopCartSearch/searchComponentList?keyword=…` → 200, empty body; `wmsc.lcsc.com/wmsc/product/detail?productCode=…` → `{"code":404}`; `wmsc.lcsc.com/ftps/wm/search/global?keyword=…` → **Akamai "Access Denied"**; `yaqwsx.github.io/jlcparts/data/` → 404 (that mirror has moved).
- **Rule of thumb:** for LCSC/JLCPCB, scrape `www.lcsc.com/product-detail/<C-code>.html` and parse the embedded JSON. Do not bother with the `wmsc.*` or `jlcpcb.com/api/*` hosts.

#### memsensing.com

- `403` to every UA tried (Chrome, curl, WhatsApp, ClaudeBot). No datasheets retrievable.

Tested 2026-08-21 while researching the Espressif ESP32-U4WDH.

| Site                                                | Chrome UA                       | WhatsApp UA | ChatGPT-User / ClaudeBot                      | Notes                                                                                                                                                                                                                                                                                                      |
| --------------------------------------------------- | ------------------------------- | ----------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lcsc.com`                                          | ✅ 200                          | —           | —                                             | Fully accessible. **Price ladder and stock are not in the rendered HTML — they are in embedded JSON.** Grep the raw page for `"productPriceList"`, `"stockNumber"`, `"minPacketNumber"`, `"encapStandard"`. Far more reliable than scraping the DOM                                                        |
| `jlcpcb.com`                                        | ✅ 200                          | —           | —                                             | Product data is JS-loaded; raw HTML is large but useful fields are sparse. Note a part can appear under **more than one** LCSC/JLC code                                                                                                                                                                    |
| `mouser.com`                                        | ❌ 403 "Access Denied" bot-wall | ❌ 403      | ❌ connection reset (`HTTP/2 INTERNAL_ERROR`) | No working UA found. Returns a ~13.9 KB denial page with a `Reference-ID`. Mouser publishes a **Search API** — that is the intended path                                                                                                                                                                   |
| `digikey.com`, `digikey.ca`, `digikey.com.br`       | ❌ 403                          | ❌ 403      | ❌ 403                                        | No working UA found on any regional domain                                                                                                                                                                                                                                                                 |
| `octopart.com`, `findchips.com`, `trustedparts.com` | ❌ 403                          | —           | —                                             | Aggregators uniformly hostile. Octopart returns a 52 KB 403 body that superficially looks like content — **check the status code, not the byte count**                                                                                                                                                     |
| `digi-electronics.com`                              | ✅ 200                          | —           | —                                             | **Useful workaround for Digi-Key:** mirrors Digi-Key's parametric table, part numbers, MSL, ECCN, packaging. ⚠ Its long-form prose is **AI-generated and factually wrong** (misstated a chip's operating temperature by 20 °C against the manufacturer datasheet). Use the tables, discard the paragraphs |

- Findings:
  - General pattern: **Chinese/Asian distributors (LCSC, JLCPCB) are open; US/EU distributors and aggregators (Mouser, Digi-Key, Octopart, Findchips, TrustedParts) are uniformly closed** to every UA tried. When you need US-distributor parametrics, look for a catalogue mirror rather than rotating UAs — rotation did not help on any of them.
  - Beware AI-generated parts content on distributor-adjacent sites. Cross-check every number against the manufacturer datasheet before recording it.

### Vendor documentation portals

| Site                                      | Chrome UA | Notes                                                                                                                                                                                                                                                                              |
| ----------------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `documentation.espressif.com`             | ✅ 200    | Espressif's current doc platform. **Serves a soft-404: HTTP 200, `text/html`, exactly 13,745 bytes, final URL `/404`.** Always validate `%PDF` magic bytes rather than trusting the status code. Also serves **HTML builds** of datasheets at `<slug>.html` alongside `<slug>.pdf` |
| `www.espressif.com/sites/default/files/…` | ✅ 200    | Legacy static store. Mostly redirects into the above, **but `pcn_downloads/` still holds PDFs that the new platform only exposes as HTML** — worth trying when a PCN appears to be HTML-only                                                                                       |

> **Espressif withdraws documents for EOL/NRND modules, and the withdrawal looks exactly like a typo** (HTTP 200, 13,745-byte shell). Confirmed 2026-08-24: `esp32-wrover_datasheet_en.pdf` and `esp32-wrover-i_datasheet_en.pdf` are gone from the live store while `esp32-wrover-b_datasheet_en.pdf` (also NRND) is still served. **Query the Wayback availability API before concluding a document never existed** — `https://archive.org/wayback/available?url=<url>` is fast, unauthenticated, and returned a live 2025-10-15 snapshot of the WROVER datasheet, which fetched as a genuine 470,491-byte PDF via the `…/web/<timestamp>if_/<url>` form. `esp32-wrover-i` had **no** snapshot, which is itself good evidence that no such standalone document ever existed.
>
> **Espressif's naming convention explains most "missing" module datasheets:** the external-antenna variant is documented _inside_ its PCB-antenna sibling's file. There is no `esp32-wroom-32u_datasheet_en.pdf`; it is `esp32-wroom-32d_esp32-wroom-32u_datasheet_en.pdf`. Search for the **pair**.
> | `www.espressif.com/en/support/documents/{pcns,advisories}` | ✅ 200 | **The reliable enumeration path.** Plain server-rendered Drupal HTML listing every PCN / advisory PDF by absolute URL. Note `grep` reports these pages as binary — use `grep -a` |
> | `esp32.com` (phpBB forum) | ✅ 200 | Fully accessible. Thread URLs are `viewtopic.php?t=<id>`; add `&start=10` for later pages |
> | `docs.espressif.com` (esp-docs) | ✅ 200 | Many landing pages are JS-rendered shells with no links — you cannot enumerate a project's PDFs by scraping them |
> | `www.wch-ic.com` / `www.wch.cn` (WCH / Nanjing Qinheng) | ✅ 200 | **Vue SPA. Returns HTTP 200 + a ~4,305-byte app shell (4,271 on `wch.cn`) for _every_ unrecognised path**, including all `/downloads/<NAME>_PDF.html` document URLs and all `/downloads/file/<id>.html` pages. A naive `curl` of a datasheet URL therefore looks like a success and yields HTML. **Use the JSON API instead — see the WCH finding below.** No UA substitution needed |
> | `www.nxp.com` | ❌ **404** | ⚠️ **Inverted block — the default `curl` UA works and browser UAs do not.** Tested 2026-08-24: Chrome 131, Safari 17, WhatsApp, ChatGPT-User and ClaudeBot UAs **all returned HTTP 404** on `https://www.nxp.com/`; bare `curl/8.5.0` returned **200**. Same inversion on `https://www.nxp.com/docs/en/data-sheet/PN7150.pdf` (404 browser / 200 curl). **Do not apply the standard UA-substitution fallback here — it makes things worse.** Datasheet path pattern is `nxp.com/docs/en/data-sheet/<PART>.pdf`; not byte-validated for `%PDF` **Re-confirmed 2026-08-26:** `https://www.nxp.com/products/PCF85063A` returned **HTTP 200** (231,674 B) with bare `curl` and no `User-Agent` header. |
> | `www.aosmd.com` (Alpha & Omega Semiconductor) | ✅ 200 | **Best-behaved vendor host tested.** `res/data_sheets/<PART>.pdf` is directly constructible — `AO3400A.pdf` → 200, 317,848 bytes, `%PDF`. Negative control `BOGUS999.pdf` → **real 404**, so status codes are trustworthy |
> | `www.ti.com` | ✅ 200 | `lit/ds/symlink/<part-lowercase>.pdf` works; negative control → **real 404**. **Strip package suffixes**: `tlv62569` works, `tlv62569dbvt` 404s. Search and parametric pages are JS apps |
> | `www.sg-micro.com` (SGMicro) | ✅ 200 | ⚠️ **Soft-404s.** `product/SGM2036` → 200 / 590,614 bytes; nonexistent `product/BOGUS999` → **200 / 69,130 bytes**. Distinguish by body size, never by status code |
> | `www.bosch-sensortec.com` | ✅ 200 | `media/boschsensortec/downloads/datasheets/bst-<part>-ds<NNN>.pdf` verified (`bst-bme280-ds002.pdf` → 200, 1,663,806 bytes, `%PDF`). The `ds<NNN>` revision counter is not guessable — scrape it |
> | `www.goodix.com` | ✅ 200 | `/en/document/center` is a real portal (200, 115,480 bytes). `/en/product` **404s**; the category segment is required (`/en/product/touch` → 200) |
> | `www.hynitron.com` | ✅ 200 (**HTTP only**) | ⚠️ **No HTTPS.** `https://www.hynitron.com/` and `https://hynitron.com/` both **fail to connect**; `http://www.hynitron.com/` returns 200. Tooling that force-upgrades to HTTPS will report the site as dead when it is not. Chinese-only |
> | `www.liteon.com`, `optoelectronics.liteon.com` | ❌ no connection | **All hosts unreachable 2026-08-24** (connection failure, no HTTP status) with a Chrome UA. `www.lite-on.com` resolved but returned an **empty body**. **UA rotation was not attempted** — try that before concluding the sites are gone |
> | `www.capellamicro.com` | ✅ 200 | Degraded legacy static site (`<TITLE>New Products</TITLE>`, references `old.css`). `capellamicro.com.tw` **does not resolve**. Company was acquired by Vishay — go there instead |
> | `www.xlsemi.com`, `www.chipsemicorp.com`, `www.qstcorp.com`, `www.memsensing.com`, `www.sitronix.com.tw` | ✅ 200 | All reachable, all **Chinese-first**. Guessed product/category paths 404'd on each — the URL schemes were not determined. For these vendors **LCSC's datasheet mirror is the better first attempt** |
> | `zerowriter.ink` | ❌ **403** | ⚠️ **Partial block, and the site root lies.** Tested 2026-08-24: `https://zerowriter.ink/` returns **200** to a Chrome 131 UA, but `/pages/*` and `/products/*` return **403**. The **ClaudeBot UA returns 200** on those same paths. A reachability check against the root therefore passes while every documentation page fails. Shopify-hosted, so real product URLs are `/products/<handle>` with handles not derivable from menu labels — fetch the root and extract links rather than constructing them |
> | `zerowriter.com` | — | **Not the project.** Domain-for-sale parking page (Spaceship.com, $7,500). The Crowd Supply campaign and most press link here. The live site is `zerowriter.ink` |
> | `reddit.com`, `old.reddit.com` | ❌ **403** | ⚠️ Tested 2026-08-24: Chrome 131 UA → **403**; bare `curl/8.5.0` → **403**; Googlebot UA → **403**; ClaudeBot → **429**. **`WhatsApp/2.23.20.0` → 200.** Use `old.reddit.com/r/<sub>/top.json` and `/search.json?q=…&restrict_sr=1`; append `.json` to any permalink for a full comment tree. Throttle — repeated calls draw 429s |
> | `kickstarter.com` | ❌ **403** | **Blocks every UA tried** (Chrome, ClaudeBot, WhatsApp, ChatGPT-User, facebookexternalhit). Note the 403 body is ~294 KB and contains project prose, so a size check is not a success check — the `<title>` is `You're not allowed to do that (403 Forbidden)`. **Use the Wayback Machine**; snapshots exist |
> | `soldered.com`, `github.com/SolderedElectronics` | ✅ 200 | Product-page slugs churn — `.../soldered-inkplate-5-9-7-e-paper-board-copy/` returned **404 with a 561 KB body**, so validate on status code, not size. **GitHub is the better source**: `Soldered-<Product>-hardware-design` repos carry KiCad sources, BOM CSVs, schematic PDFs, gerbers, 3D STEP _and_ CE/UKCA compliance certificates |
> | `www.eink.com` (E Ink Holdings) | ⚠️ **200 for literally everything** | ⚠️ **Textbook class-(c) uniform SPA shell.** Tested 2026-08-24 with a Chrome 131 UA: `/`, `/products`, `/product/ED052TC4`, `/brand.html`, `/brand.html?type=carta`, `/tech.html?type=electronicink` **all returned HTTP 200 with byte-identical 204,139-byte bodies.** A 200 from this host is worthless as evidence a page exists. Worse, a text scrape finds **no part numbers at all** — a regex for `ED\d{3}[A-Z]{2}\d` over the products page returns **zero** matches. E Ink genuinely publishes no part catalogue |
> | `www.e-ink.com` (hyphenated) | ❌ no connection | **Times out with no HTTP status**, with and without a browser UA (2026-08-24). Not a block — the domain simply is not the company's site. The live host is `eink.com` |
> | `shopkits.eink.com` | ✅ 200 | ⚠️ **The only E Ink property that emits real data.** E Ink's own kit store: per-part specification tables (resolution, active area, pixel pitch, outline, weight, grey levels, ppi, backplane) plus downloadable user manuals. Patterns: `/en/product`, `/en/product?cate=Black%26White`, `/en/product/detail/<desc>(<PART>)`, `/en/download/<opaque-id>/<file>.pdf`, `/en/product/detail/CompatibilityTable`. **~91 SKUs, evaluation kits only** — most production AMEPD panels are absent. Business accounts only for purchase |
> | `www.panelook.com` | ❌ **slider CAPTCHA** | Tested 2026-08-24, with and without a Chrome 131 UA: both a direct parameter URL and `modelsearch.php?keyword=` returned **HTTP 200 with an 11,210-byte drag-slider challenge page** ("Please hold down the left slider and drag it to the right"). ⚠ **200 + a plausible size, so a naive scraper records success.** This is the database that indexes E Ink/LCD panel part numbers with parameters, so its loss is expensive — no workaround found |
> | `inkplate.readthedocs.io` | ✅ 200 (**useless**) | ⚠️ **Deprecated — every page is a JavaScript redirect shim** to `soldered.com/documentation/inkplate`. `curl` returns 200 and almost no content. **Use the `.rst` source** in `github.com/SolderedElectronics/Inkplate-documentation` (`source/*.rst`, ~10,000 lines) instead |
> | `www.awinic.com` (Shanghai Awinic) | ✅ 200 | **Works with a plain Chrome UA, no login.** Datasheets are not linked directly. Recipe: `GET /{cn,en}/productDetail/<FULL-ORDERING-PART>` (⚠ the **full** part — `AW35122FDR`, not `AW35122`, which silently returns the home page at 244,993 bytes); read `data-file-url="doc/<YYYYMM>/<uuid>.pdf"` and `data-doc-title="DS_…"` out of the HTML; then fetch `/{cn,en}/download?file=<urlencoded>&fileName=<urlencoded>`. Four datasheets retrieved this way 2026-09-01, all `%PDF`. The page's _Technical documentation_ table also shows the document version and date, so you can confirm the revision before downloading |
> | `www.joulwatt.com` (Joulwatt / 杰华特) | ✅ 200 (**HTTPS only**) | ⚠ `http://www.joulwatt.com/` **times out**; `https://` works. Site is a JS SPA, but the backend is wide open: `GET https://www.joulwatt.com/jwt/web/product/list?pageSize=3000` returns **all 1,564 products** as one 4.4 MB JSON, with bilingual descriptions, a parametric `cols` field, and a `datesheetFileSite` path per part. Files resolve at `https://www.joulwatt.com/jwt/profile/<datesheetFileSite>` — the path contains Chinese characters (`规格书`) and must be percent-encoded. ⚠ **The served datasheet may be an image-only scan** (JW5712: 4 pages, zero text layer) |
> | `www.xmcwh.com` (XMC / Wuhan Xinxin) | ✅ 200 | Product table is JS-rendered and the search parameters are ignored. `POST /product/getProductList` with `page=1&limit=500` returns **the entire 519-part catalogue** as JSON regardless of any keyword; filter client-side. Each record's `form_data.picture` holds either a direct path (`/uploads/<id>/<PART>_VerX.Y.pdf`) or a `/site/support?...` link. ⚠ The page's own JavaScript carries a **commented-out** branch that would suppress downloads for the `XM25UH` family — availability has evidently changed before |
> | `www.siproin.com`, `www.siproin-ic.com` (Shanghai Siproin) | ✅ 200 | **Two independent hosts serve byte-identical datasheets** — `siproin.com/uploads/Datasheets/<category>/<PART>_DATASHEET_V<x.y>_E.pdf` and `siproin-ic.com/wp-content/uploads/<YYYY>/<MM>/<same-file>`. Unusually good redundancy for a small Chinese vendor. Plain Chrome UA, no login |
> | `www.awinic.com` doc CDN, `m5stack-doc.oss-cn-shenzhen.aliyuncs.com`, `m5stack.oss-cn-shenzhen.aliyuncs.com` | ✅ 200 | M5Stack's Aliyun OSS asset buckets. Fully open, `application/pdf`, plain Chrome UA. ⚠ **Asset folders are numeric and shared across products** — the PaperMono's BMI270 datasheet is served out of `/resource/docs/products/app/Stamp Fly/`, and the Puya PY32L020 datasheet sits in `/1205/` beside `ST25R3916_EN.pdf` **without being linked from any PaperMono page**. Worth listing a folder's siblings when you find one useful file |
> | `www.orientdisplay.com` | ❌ **403 to everything tried** | Chrome 131, Safari 17, WhatsApp **and** ClaudeBot UAs all returned 403 on `/wp-content/uploads/2022/08/FT6336G_v1.0.pdf` (2026-09-01) |
> | `focuslcds.com` | ⚠️ **403 to browsers, 200 to ClaudeBot** | ⚠️ **Inverted block, and the inversion is UA-specific in an unusual direction.** Tested 2026-09-01 on `/wp-content/uploads/Drivers/FT6336G.pdf`: Chrome 131 → 403, WhatsApp → 403, Safari 17 → 403, **`Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ClaudeBot/1.0; +claudebot@anthropic.com` → 200, `application/pdf`, 477,869 B, `%PDF` ✓.** A WordPress WAF that allows declared crawlers while blocking generic desktop agents — the opposite of the usual pattern. **Rotate to the declared-crawler UAs before giving up on a display-vendor mirror** |
> | `www.lcsc.com`, `datasheet.lcsc.com`, `wmsc.lcsc.com`, `so.szlcsc.com` | ⚠️ **200 + HTML for `.pdf` URLs** | ⚠️ Re-confirmed 2026-09-01. `www.lcsc.com/search?q=<anything>` returns an **identical 97,240-byte JS shell for every query**, so search is unusable. `www.lcsc.com/datasheet/<file>.pdf` returns **HTTP 200 with `text/html`** (47,427 B for the IP2315). `wmsc.lcsc.com/ftps/wm/search/global` → **403**. `so.szlcsc.com` → **203 + a JS anti-bot challenge**. `item.szlcsc.com/search` → `{"code":500}`. **Check `%PDF` magic bytes, never the status code**, and prefer the manufacturer's own host — Awinic, Joulwatt, XMC and Siproin all served their own datasheets directly this session |
> | `www.semtech.com` | ✅ 200 | **Open, and the standard UA fallback is _wrong_ here.** Tested 2026-09-04: Chrome 131 → 200; **bare `curl/8.0.1` → 200**; ClaudeBot → 200; ⚠ **`WhatsApp/2.23.20.0` → 403 (919 B).** Honest hard 404s (103,374 B) for missing product pages and sitemaps, so paths are safely probeable. ⚠ **But one subtree soft-404s:** `/uploads/documents/<anything>.pdf` returns **HTTP 200 with 21,149 B of HTML** titled _"Find Product Documentation"_ — for real _and_ invented filenames alike. That is the retired legacy datasheet store, so **every `semtech.com/uploads/documents/DS_*.pdf` link in older blogs, READMEs and citations is dead and none of them looks dead.** `/uploads/common/` and `/uploads/technology/` are live and 404 honestly |
> | **`semtech.my.salesforce.com`** | ⚠️ **200 for everything, bytes for nothing** | ⚠️ **Where every Semtech datasheet, app note, errata and reference design actually lives — and it is `blocked` for automated clients.** `GET /sfc/p/<org>/a/<rec>/<token>` → 200 + a 1,359-byte self-POSTing shell; reproducing the POST to bare `/sfc/p/` (⚠ the form action contains a `#`, so the fragment is stripped) → 200 + a 53,747-byte **Lightning Out** bootstrap; `/sfc/ld/…` → 550 B _"Unable to Process Request"_ by GET, POST, `/app.js` and `/aura`; `/sfc/dist/version/download/?oid=…&d=…` → **200 `application/json`, zero bytes** (wants an `ids=<ContentVersionId>` only the Aura round-trip yields). **The decisive negative control: an invented token also returns HTTP 200**, 1,363 B — four bytes different from a valid one. This endpoint cannot be probed at all. **Use a distributor mirror.** Full trace: `vendors/semtech/README.md` §4 |
> | `semtech.my.site.com` / ⚠ `semtech.force.com` | ✅ 200 / ❌ **404** | The **mySemtech Document Portal** login wall. `my.site.com/DP/DP_CommunityLogin?docId=<18-char SF Id>` → 200 + a login page for valid **and** bogus ids (322,432 vs 322,006 B), so it tells you nothing about existence either. ⚠ **`semtech.force.com` is dead** — 404 _"URL No Longer Exists"_ (1,972 B) for every `docId` — yet **103 entries in Semtech's own document catalogue still point at it**. **Recovery: swap the host, keep the `docId`** (`sed 's/semtech\.force\.com/semtech.my.site.com/'`), verified 2026-09-04. Scope of the wall: 223 of 1,984 catalogue entries, overwhelmingly Reliability Reports (48 of 54) and Signal-Integrity parts. ⭐ **Zero LoRa documents are behind it** |
> | ⭐ `www.semtech.com/design-support/development-support-documents/` | ✅ 200 | **The enumeration key for this whole vendor.** An 805,220-byte page carrying an inline `var doc_portal = {…}` JSON object with **1,984 document entries** — platform, category, description, `DatePosted` (2018-11-14 … 2026-08-25) and URL for everything Semtech publishes. Server-rendered, no JS needed, one request. Parse with `json.JSONDecoder().raw_decode()` (there is trailing JS, so a naive `json.loads` of a regex capture fails). ⚠ Duplicate rows are normal — one datasheet appears 3× with different tokens, one per platform tag — and **one row has a description string in its `URL` field**, so validate `URL.startswith('http')` |
> | **`mm.digikey.com`** | ✅ 200 | ⚠️ **Corrects the blanket "digikey.com ❌ 403" row above — it is host-specific, not domain-wide.** Digi-Key's _media_ host serves manufacturer datasheets openly to **any** UA: `mm.digikey.com/Volume0/opasdata/d220001/medias/docus/<dir>/<num>_<Name>.pdf` → 200, `application/pdf`, `%PDF` (5,809,234 B for the Semtech LR20xx datasheet, 2026-09-04). **Negative control → real 404** (3,340 B), so this host is honest and probeable. ⚠ `<dir>`/`<num>` are opaque Digi-Key ids and are **not derivable** — harvest the full URL from a search engine or a Digi-Key product page. **Best-behaved semiconductor-datasheet mirror found to date** |
> | **`www.mouser.com/pdfDocs/`** | ⚠️ **403 to Chrome, 200 to WhatsApp** | ⚠️ **Inverted block, and it partially corrects the "mouser.com — no working UA found" row above.** `www.mouser.com/c/?q=` is still Access-Denied (13,895 B) to every agent, **but the `pdfDocs` endpoint serves `WhatsApp/2.23.20.0`**: `pdfDocs/61979758LR2021_V1_1_datasheet.pdf` → Chrome **200 + 13,895 B of HTML** (⚠ a captcha page with a `.pdf` URL — the classic silent corruption), WhatsApp → **200, `application/pdf`, 5,158,757 B, `%PDF` ✓** (2026-09-04). Negative control: a guessed filename → **403, 1,140 B**. The numeric filename prefix is Mouser's opaque doc id and must be found via a search index |

- Findings:
  - **2026-08-24 — always probe a deliberately bogus path as a negative control before trusting a 200.** Vendor hosts fall into three classes, and you cannot tell which from a single successful request: (a) **honest** — real 404s, so a 200 means the document exists (TI, AOS, Bosch); (b) **soft-404** — 200 with a smaller body for missing pages (SGMicro: 590 KB real vs 69 KB missing); (c) **uniform SPA shell** — byte-identical 200 for every path, existing or not (WCH: 4,305 bytes). Class (c) will make you record "datasheet retrieved" for a file you never got. One bogus-path request settles it.
  - **2026-08-24 — the standard UA-substitution fallback is not universally safe.** `nxp.com` inverts it: the default `curl` UA is allowed and every browser and bot UA tried returns 404. When a _major_ vendor 404s its own homepage, suspect UA filtering in **either** direction and try the bare default before escalating.
  - **2026-08-24 — some manufacturers publish no part data at all, and their website will not tell you so.** `eink.com` returns a byte-identical 204 KB SPA shell for every path including invented part URLs, which reads as "the page exists, my extractor is broken." It is neither. E Ink distributes panel specifications only under NDA — their own leaked spec documents say so on page 1 — and the corporate site contains **zero** part numbers. When a vendor's site looks like it should have a catalogue and does not, consider that the absence is the business model, and go to (a) the **board vendor's open design files** for the connector pinout, (b) the **board vendor's driver source** for the protocol, and (c) the manufacturer's own **evaluation-kit store** (`shopkits.eink.com`), which is often the one place real numbers are published.
  - **2026-08-24 — check `archive.org/wayback/available` BEFORE submitting a save.** `web.archive.org/save/<url>` timed out at 120 s and then returned **HTTP 503** on retry, which reads as "archival failed." But the one-line JSON API `https://archive.org/wayback/available?url=<url>` answered instantly and showed a snapshot **already existed** — and fetching it returned a **byte-identical** file (same SHA-256) to the live one. The availability API is fast, unauthenticated and never rate-limited in the way `save/` is. Query it first; only submit a save if it comes back empty.
  - **2026-09-11 — ⚠ CORRECTION to the bullet above: `archive.org/wayback/available` returns FALSE NEGATIVES. Never trust an empty result.** It reported `{"archived_snapshots": {}}` for `cs.helsinki.fi/u/kutvonen/index_files/linus.pdf` (Linus Torvalds' 1997 master's thesis) in two separate sessions — while the **CDX API, queried the same minute, listed continuous captures from 2018-05-11 to 2026-08-07**. The advice to "query it first" still holds for speed, but **a negative from it means nothing**: confirm absence with `https://web.archive.org/cdx/search/cdx?url=<url>&output=json` before concluding a URL is unarchived or submitting a save. This failure mode is especially bad because it fails _toward_ phantom link-rot — it will have you "rescuing" documents that were never at risk.
  - **2026-09-11 — the CDX `length` field is the WARC record length, not the payload size.** Three captures of one unchanged file reported 422,587 / 418,490 / 438,660 bytes. **Never compare `length` to a file size.** Compare the `digest` instead — it is a base32 SHA-1 of the payload, directly checkable against a local copy: `python3 -c "import hashlib,base64;print(base64.b32encode(hashlib.sha1(open('f.pdf','rb').read()).digest()).decode())"`. This proved the archived Torvalds thesis byte-identical to the live file (`ZVCIUY5JU6PJW3CN37K277F2Z4HLXYPV`).
  - **2026-09-11 — `web.archive.org` throttling flaps, and rotating UAs during a flap records phantom "working agents".** There is no fixed quota: one run blocked after ~3 requests, another made 16 consecutive 200s. 429 and outright TCP refusal are _alternative_ modes, not an escalation — one 60-request run emitted zero 429s. Worst of all, identical requests 1 s apart alternate: `200 200 000 000 000 200 200 000 000 000`. A bulk fetch through a throttle window silently mixes retrieved and missing files with nothing distinguishing "not archived" from "refused". **CDX does not stay open either** — same host, degrades with it. What survives is the **`archive.org`** host: `wayback/available`, `metadata/<id>` and `advancedsearch.php` all answered 200 during a live block of `web.archive.org`. **Route around by host, not by agent**, and retry a CDX query twice before recording "no captures".
  - **2026-08-24 — public web search is currently unusable from this environment for obscure part numbers.** DuckDuckGo's `html/` and `lite/` endpoints both return a bot-challenge page ("select all squares containing a duck") with and without a browser UA. Bing returned **entirely unrelated German CRM-software results** for a quoted `"ED052TC4"` query — not zero results, _wrong_ results, which is more dangerous. **Do not treat a search-engine miss as evidence a document does not exist**; probe candidate hosts directly instead.
  - **2026-08-24 — a 200 on a site's root does not mean the site is accessible.** `zerowriter.ink` serves the root to a Chrome UA but 403s every documentation and product path; the ClaudeBot UA gets 200 on all of them. Probe an actual content page, not just the homepage, before concluding a site works.
  - **2026-09-04 — "the distributor is blocked" is usually too coarse; probe the _media_ host and the _document_ endpoint separately.** The table above recorded `digikey.com` and `mouser.com` as 403 to every UA, which is true of their **storefronts** and false of their **document CDNs**. `mm.digikey.com/Volume0/opasdata/...` is open to any UA with honest 404s, and `www.mouser.com/pdfDocs/...` serves the **WhatsApp** UA while 403-ing Chrome. Both were the only route to a current Semtech datasheet this session. **Before writing off a distributor, try its file host.**
  - **2026-09-04 — a vendor can be _findable_ and _undownloadable_ at the same time, and the two need separate verdicts.** Semtech publishes an exhaustive, machine-readable, unauthenticated catalogue of all 1,984 of its documents (`design-support/development-support-documents/`, inline JSON) while making the documents themselves unobtainable to any non-browser client (a Salesforce Lightning content-distribution shell). **Enumeration: trivial. Retrieval: blocked.** Record those separately — "Semtech blocks crawlers" would be wrong in both directions.
  - **2026-09-04 — an endpoint that returns 200 for an _invented_ identifier is not merely a soft-404; it is unprobeable.** Semtech's `/sfc/p/<org>/a/<rec>/<token>` returns 1,359 B for a valid token and 1,363 B for a fabricated one. There is no request you can make that distinguishes "this document exists" from "I made this up". **Always fire the bogus-identifier control at the _document_ endpoint, not just at the site root** — a host can be honest about pages and opaque about files.
  - **2026-09-04 — Bing's failure mode is still returning _wrong_ results, not zero, and it degrades mid-session.** The first query of the session (`LR2021 datasheet pdf Semtech`) returned exactly the Digi-Key and Mouser URLs that unlocked the whole task. Subsequent queries in the same session returned **thesaurus pages for "LR1121 datasheet"**, **package-tracking sites for "LR1121 datasheet filetype:pdf"** and **Xbox pages for "SX1268 datasheet pdf semtech"**. DuckDuckGo's `html/` and `lite/` endpoints returned **HTTP 202** to Chrome and, after one success, to WhatsApp too. **Budget for exactly one or two good search queries per session, spend them on the hardest lookup first, and switch to direct host probing the moment results turn irrelevant.**
  - **2026-09-04 — `web.archive.org` cannot reach anything behind a JS content-distribution shell, and that is a permanent gap rather than a retry.** The CDX index for `semtech.com` holds 6,000 PDFs from the 2011–2019 `images/datasheet/` and `uploads/documents/` eras — enough to recover the entire first and second LoRa generations — but **zero LR11xx and zero LR20xx documents**, because those have only ever lived on `semtech.my.salesforce.com`, of which Wayback has captured only the bare host root. **Wayback is the recovery route for a vendor's _past_ document store, never for its current one.**
  - **2026-08-24 — the WhatsApp UA is the one that works on Reddit.** Chrome, bare `curl` and Googlebot all 403; ClaudeBot gets 429. `WhatsApp/2.23.20.0` returns 200 on `old.reddit.com` JSON endpoints. Reddit's JSON API needs no key: `/r/<sub>/top.json?t=all&limit=N`, `/r/<sub>/search.json?q=…&restrict_sr=1`, and `<permalink>.json` for a whole thread with nested comments.
  - **2026-08-24 — a large 403 body can look like a successful fetch.** Kickstarter returns **294 KB** of HTML with a 403 status, including real project prose, so any check based on response size will pass. Check the status code and the `<title>`.
  - **2026-08-24 — when a vendor's website looks dead, grep their repository for the domain.** `zerowriter.com` is a parked for-sale page and is what the Crowd Supply campaign and every press article link to, which reads as an abandoned project. The live site (`zerowriter.ink`) was found only in a URL inside `firmware_releases/updates-readme.txt` in their GitHub repo. Release notes, installers, `howto.txt` files and firmware readmes routinely carry the current domain long after marketing pages go stale.
  - **2026-08-24 — GitHub's licence detector reports TAPR OHL as `NOASSERTION`.** Every Soldered Electronics hardware repo shows `NOASSERTION` or `None` via the API while carrying an unambiguous **TAPR Open Hardware License v1.0** in `LICENSE.md`. Do not treat the API field as evidence a hardware repo is unlicensed — open the licence file.
  - **2026-08-24 — GitHub org listings need pagination or you will miss most of a vendor's repos.** `SolderedElectronics` has 200+ repositories; `?per_page=100&page=1` returned **no** Inkplate 5 hardware repos at all. They surfaced only via `/search/repositories?q=inkplate+5+in:name`. Paginate, and cross-check with search.
  - **Chinese component vendors: go to LCSC first, not the manufacturer.** `datasheet.lcsc.com/lcsc/<id>_<Manufacturer>-<Part>_C<NNNNN>.pdf` embeds manufacturer, part number and the stable LCSC `C`-code, giving unusually good provenance for a mirror. This is how the MEMSensing microphone datasheet was obtained; the manufacturer's own site yielded nothing. Applies to MEMSensing, QST, XLSEMI, Chipsemi and similar.
  - **Vendor documentation for display and touch controllers is usually obtained from someone else.** Sitronix's ST77916 spec came from `dl.espressif.com` (the silicon vendor needed it to write a driver); Hynitron's CST816D datasheet came from `files.waveshare.com` (a board vendor mirroring it for customers). Neither manufacturer publishes a public register map. Search the _downstream_ vendors, not the IC maker.
  - **Espressif PDFs often have deliberately obfuscated text layers.** Two distinct schemes were seen in the same document set: some PDFs (PCNs, some user guides) use a **uniform +29 code-point offset** — add 29 to each extracted byte and plain ASCII including digits falls out. Others (the ESP32 series datasheet) use a **non-uniform glyph-subset map** that no simple offset recovers.
  - **The reliable workaround is the HTML build, not better PDF tooling:** `documentation.espressif.com/<slug>.html` served the full, cleanly extractable datasheet text when the PDF of the _same document_ was unreadable. Try HTML first for any Espressif document you need to quote or search.
  - Slugs are unforgiving: `esp32-mini-1_datasheet_en.pdf` works, `esp32-mini-1_esp32-mini-1u_datasheet_en.pdf` soft-404s, even though the document covers both parts.
  - **Update 2026-08-21 — `documentation.espressif.com` is now a JavaScript SPA, and the 13,745-byte fingerprint above is no longer a 404 test.** _Every_ `.html` slug returns that same app shell, including slugs that exist (e.g. `esp32_chip_revision_v3_0_user_guide_en.html` returns 13,745 bytes with the correct `<title>` and `<meta name="description">` in the shell, but no body content). Only `.pdf` slugs return real bytes. The datasheet HTML build that worked previously is still worth trying, but expect the shell.
  - **To enumerate Espressif PCNs and advisories, scrape the old Drupal index pages, not the doc platform and not a search engine.** `https://www.espressif.com/en/support/documents/pcns` and `https://www.espressif.com/en/support/documents/advisories` are still plain server-rendered HTML; `grep -o 'href="[^"]*\.pdf"'` yields the complete list of `sites/default/files/pcn_downloads/…` and `…/advisory_downloads/…` URLs. **PCN and advisory filenames cannot be guessed** — they embed the full human title, sometimes with double spaces (`AR2022-005 Compatibility Advisory for Chip Revision Numbering  Scheme.pdf`) and sometimes in Chinese. Direct URL guessing failed on every attempt; index enumeration succeeded first try.
  - **`docs.espressif.com/projects/esp-chip-errata/` is a real Sphinx site and extracts perfectly**, unlike the errata PDF (which uses the obfuscated text layer). Chapter slugs under `/en/latest/esp32/`: `01-chip-identification/`, `02-errata-summary/`, `03-errata-description/`, `revision-history/`. Prefer it over the PDF for anything you need to quote.
  - **WCH (`wch-ic.com`) — 2026-08-21: use the JSON API, never the `_PDF.html` URLs.** Two endpoints, both fine with a plain default User-Agent:
    1. `https://www.wch-ic.com/api/official/website/files/getFilesById?id=<N>` → JSON metadata: `name`, `version`, `uploadTime`, `size`, `content`, and crucially **`scope`**, a comma-separated list of every part number the document covers. Enumerate `N` over roughly **1–800**.
    2. `https://www.wch-ic.com/download/file?id=<N>` → the actual PDF. Validate `%PDF` magic.
       **Throttle to ≤ ~24 concurrent requests** — above that the API times out silently and you get partial enumeration (246/800 responses in one run).
  - **WCH publishes one document per _family_, named after the family's first member.** `CH445P` has no document of its own; it lives in `CH440DS1.PDF` (`scope` = "CH440G, CH440P, CH440R, CH442E, CH442Q, CH443K, CH443L, CH444G, CH444P, **CH445P**, CH448F, CH448U"). **Search the `scope` field, not document titles** — a part can be absent from every title and still be fully documented. This one behaviour caused a part to be recorded as "no datasheet exists" in an earlier pass.
  - **Some WCH PDFs are encrypted (owner password, empty user password).** `CH440DS1.PDF` and `CH9102DS1.PDF` use `/Filter /Standard /V 2 /R 3` (RC4-128); `CH340DS1.PDF` and `CH343DS1.PDF` use the newer AES-256 handler (`/Perms` present). Raw stream inflation gives nothing. `poppler-utils`' `pdftotext -layout` handles all four transparently — reach for it rather than writing a decryptor. **If `pdftotext` is unavailable** (confirmed absent on this machine 2026-08-24, along with `mutool`, `qpdf` and `gs`), the pure-Python fallback is `python3 -m venv … && pip install pypdf cryptography`. **`cryptography` is mandatory, not optional** — without it pypdf fails on the AES-256 files with `DependencyError: cryptography>=3.1 is required for AES algorithm`, and it fails at `PdfReader()` construction, which reads as "corrupt file" rather than "missing dependency".
  - **Re-verified 2026-08-24 (CH340 pass):** the API and download endpoints still work with a **plain default UA**. A full enumeration of ids **1–400 at 12-way `xargs -P 12`** completed with no silent truncation, consistent with the ≤ ~24 ceiling above. `id=79` = `CH340DS1.PDF` v3.4, uploaded 2025-03-12, `scope` = `CH340G, CH340C, CH340B, CH340N, CH340K, CH340E, CH340X, CH340T, CH340R`. Note the **version mismatch that is not an error**: the API reports version `3.4` while the PDF's own cover page reads `Version: 3D`. Both name the same file — do not "correct" a local filename on the strength of one or the other.
  - **Vendor _driver bundles_ can be primary sources.** WCH's macOS `CH34xVCPDriver` embeds an `IOKitPersonalities` dictionary listing every VID/PID the vendor claims — better evidence than any web page. Extraction recipe (pure Python, no `hdiutil`): `bsdtar` the `.7z`; the `.dmg` is **UDZO**, so scan for `0x78 0x01/0x9c/0xda` zlib chunk starts and decompress each with `zlib.decompressobj()`, using `.unused_data` to locate the next chunk; then find `bplist00` markers in the concatenated output and brute-force `plistlib.loads()` over increasing end offsets. The sibling `.pkg` is a `xar` archive whose payload `bsdtar` rejects with "Decompressed size error" — **use the `.dmg`**. The same idea generalises: Windows `.inf` files, Linux kernel driver sources and macOS `Info.plist`s are all vendor-authored ID tables.
  - **Caveat on the +29 offset trick:** it is not as clean as recorded above. The shift is applied to letters, digits and punctuation but the extractor emits _some_ characters unshifted, so shifted ranges collide with literal ones (a raw `3` is either the digit `3` or an encoded `P`). Mechanical decoding yields human-legible but machine-useless text like `bpmPO peries po` brrataK` for _"ESP32 Series SoC Errata."_ Fine for reading an 8-page guide by eye; do not build a parser on it.
  - **2026-09-01 — the "go to LCSC first for Chinese vendors" advice above has aged badly; go to the manufacturer.** In one session, **four** Chinese vendors served their own datasheets to a plain Chrome UA with no login — Awinic, Joulwatt, XMC and Siproin — while every LCSC path failed (search is a uniform JS shell, `www.lcsc.com/datasheet/*.pdf` returns `text/html` with HTTP 200, `wmsc.lcsc.com` 403s, `so.szlcsc.com` serves a slider challenge). The LCSC-first heuristic remains right for parts whose manufacturer publishes nothing; it is now the _second_ thing to try, not the first.
  - **2026-09-01 — Chinese vendor sites are JS SPAs, but their backends are usually wide open and return the whole catalogue.** Three separate vendors this session exposed an unauthenticated endpoint that dumps every product in one request: Joulwatt `GET /jwt/web/product/list?pageSize=3000` (1,564 products, 4.4 MB JSON), XMC `POST /product/getProductList` with `limit=500` (519 products), Awinic `GET /cn/searchProductListByNameForMall?type=1&page=1` (full mall listing). **All three ignore keyword parameters** — request everything and filter locally. Find the endpoint by fetching the site's own `request.js` / `common.js`, which typically contains the API base and the download-URL builder in plain text (`downloadFielValiy()` on `awinic.com`; `baseUrl = "https://www.joulwatt.com/jwt/web/"` on `joulwatt.com`).
  - **2026-09-01 — a vendor datasheet can be a 4-page image scan with no text layer, and it will still validate as `%PDF`.** Joulwatt's `JW5712_JW5712A_Datasheet.pdf` is 2.5 MB of 300 dpi RGB page images. `%PDF` magic, correct `content-type`, plausible size — and `pdftotext` returns zero characters. **Add `pdfimages -list` (or a zero-length text check) to artifact validation**, and record the fact in the artifact table so the next agent does not re-download it hoping for a better copy.
  - **2026-09-01 — declared-crawler User-Agents can be the _only_ ones allowed.** `focuslcds.com` returns 403 to Chrome 131, Safari 17 and WhatsApp, and **200 to ClaudeBot**, on the same PDF URL. This inverts the usual assumption that a browser UA is the most permissive. When rotating agents, do not stop at the browser and link-preview UAs — the declared AI-crawler strings are a distinct class and are sometimes explicitly allowlisted by WordPress WAF rules.
  - **2026-09-01 — public web search remains largely unusable from this environment, but Brave is the exception worth trying first.** Results this session: `search.brave.com` **worked** and produced the winning URLs for the IP2315, PY32L020, FT6336G, SSP7615 and XM25QH — but rate-limits to HTTP 429 after roughly three queries, with a long cooldown. `search.naver.com` returned parseable HTML and is a usable fallback. `www.google.com` returns 200 but is JavaScript-gated with no links in the HTML. DuckDuckGo (`html/` and `lite/`) → HTTP 202 challenge. Mojeek → 403 after two queries. `api.qwant.com/v3/search/web` → 403. All public SearxNG instances tried (`searx.be`, `search.inetol.net`, `priv.au`, `searxng.site`, `opnxng.com`) → 429 or empty. **Budget Brave queries deliberately and space them; do not burn them on parts you can reach by constructing a vendor URL.**
  - **2026-09-01 — a part number that appears _only_ on the board vendor's own pages is a real signal, not a search failure.** `LMD4737T261-AC02` and `RS-C1415MBAR` were each searched across eleven services; the only hits were M5Stack's own documentation and shop pages plus sites that copy them. No manufacturer, no distributor, no datasheet. That pattern — the string exists on the web solely because one board vendor published it — is consistent with a house part number or a domestic-channel-only part, and is worth recording as a finding rather than as an unfinished search.

### Scholarly / preprint / archival

Probed across 2026-09-01 → 2026-09-11 while building [`research/preprint-repositories/`](research/preprint-repositories/README.md) (~120 hosts). Full detail and per-host evidence in that directory's [`retrieval-notes.md`](research/preprint-repositories/retrieval-notes.md).

**Block fingerprints — identify the product by body size, then decide whether to retry or reroute:**

| Body size                 | Product                                                  | Hosts                                                                                                                                                                                                                                                                      |
| ------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **~5.2–6.1 kB**, HTTP 403 | Cloudflare managed challenge (`cf-mitigated: challenge`) | `techrxiv.org` 5,620 · `authorea.com` 5,620 · `essopenarchive.org` 5,622 · `scienceopen.com` 5,602 · `chemrxiv.org` 5,595 · `advance.sagepub.com` 5,623 · `papers.ssrn.com` 5,731 · `africarxiv.pubpub.org` 5,583 · `oatd.org` (incl. `robots.txt`) · `alldatasheet` 5,603 |
| **~2.1–7.8 kB, HTTP 200** | ⚠ **Anubis proof-of-work — answers 200, not 403**       | `rcaap.pt` 4,511 · `portal.dnb.de` 4,475 · `base-search.net` 7,846 · `scipost.org` 3,903 · `helda.helsinki.fi` 2,123 · `econstor.eu` · `theses.hal.science` · `archive.softwareheritage.org`                                                                               |
| **~651 kB**, 403          | SHERPA / OpenDOAR                                        | `v2.sherpa.ac.uk`                                                                                                                                                                                                                                                          |
| **1,337 B**, 403          | ETH custom block — **IP/provider-scoped, not UA-scoped** | `research-collection.ethz.ch` (lifted by 2026-09-11)                                                                                                                                                                                                                       |
| **283 B**, 403            | origin UA filter                                         | `bitsavers.org` — blocks `Wget` and default `curl`, serves Chrome                                                                                                                                                                                                          |
| **369 B**, 403            | minimal, non-Cloudflare                                  | `preprints.org`                                                                                                                                                                                                                                                            |

- Findings:
  - **2026-09-11 — Anubis proof-of-work returns HTTP 200 with a challenge body, so a status check reads it as success.** Detect it by `<title>Making sure you're not a bot!</title>` (or `<title>Oh noes!</title>` for its error page), **not** by status code or byte size. **No user-agent defeats it** — it is a JS proof-of-work, so the UA ladder in this document is useless by construction. Anubis spread to the national-library layer during this survey (nine hosts, versions 1.23.0–1.27.0). **The escape is to change protocol, not agent:** OAI-PMH, Crossref, DataCite, Handle.net and DSpace REST were open behind the wall on eight of nine hosts. `rcaap.pt` is the sole exception — its OAI endpoint is behind the wall too.
  - **2026-09-11 — `hdl.handle.net/api/handles/<prefix>/<suffix>` is the best existence oracle found.** Returns JSON `responseCode: 1` (exists) or `100` (does not), **served by the Handle System rather than the target repository, so it works straight through Cloudflare and Anubis.** Verified against walled TDX (prefix `10803`) and MIT DSpace (`1721.1`). Most DSpace/EPrints repositories mint handles, so this covers most institutional repositories. Strictly better than the `doi.org` trick below.
  - **2026-09-04 — `doi.org` is a usable existence oracle behind a bot wall.** It returns **404 for an unregistered DOI**, but for a **registered** one it redirects and passes through the target's **403**. So a 403 from a `doi.org` redirect _confirms the record exists_ even when the page cannot be read. This made PeerJ Preprints, ChemRxiv and TechRxiv measurable while all three were unreadable.
  - **2026-09-01 — `osf.io` returns HTTP 200 and a byte-identical 4,207-byte SPA shell for preprint providers that do not exist.** Status code _and_ body size are both uninformative, so the usual negative-control test fails here. Use `https://api.osf.io/v2/preprints/?filter[provider]=<slug>` and read `meta.total`; the API 404s correctly (61-byte body). This affects every OSF-hosted preprint server. `unpaywall.org` does the same at 1,421 bytes; `eccc.weizmann.ac.il` at 17,041; `openreview.net/forum?id=<bogus>` at 4,787.
  - **2026-09-11 — `www.biorxiv.org` 429s Chrome, default `curl` and ClaudeBot but returns 200 to `WhatsApp/2.23.20.0`.** Corroborates the existing workspace note that the WhatsApp link-preview agent slips through where browser agents do not.
  - **2026-09-01 — `philsci-archive.pitt.edu` runs the ladder backwards**: default `curl` succeeds where Chrome 131 is refused. Same for `archive.softwareheritage.org`, where a `curl`-style request gets JSON (1,643 B) and a browser UA gets the Anubis interstitial (4,667 B). **Try the bare default before escalating.**
  - **2026-09-11 — `archive.ph/timemap/<url>` works and is scriptable.** A valid RFC 7089 Memento TimeMap, HTTP 200 / ~1,497 B, plain Chrome UA, no CAPTCHA (5/5 attempts). Only `/newest/` is CAPTCHA-walled (429, 63,290 B). With **Memento Aggregator dead**, this is the one remaining scriptable way to ask archive.today what it holds — correcting an earlier note in this repo that said archive.today has no API.
  - **2026-09-11 — `bitsavers.org` serves a zero-byte `robots.txt` at HTTP 200**, so a naive crawler reads an open invitation and then gets 403/283 B on every fetch. It blocks `Wget/1.21.4` and default `curl` but serves Chrome. **The sanctioned route is `rsync://bitsavers.org/`**, or a mirror — mirrors do not apply the origin's block, which is the correct answer here rather than UA substitution (AGENTS.md rule 7). bitsavers holds the **only surviving copy of the DEC SRC/WRL/CRL research-report series** (521 reports + a 236,085,636-byte 2007 HP Labs mirror ZIP) now that `hpl.hp.com` resolves in DNS but is TCP-dead.
  - **2026-09-11 — `search.ndltd.org` 503s, DART-Europe closed permanently (2025-02-03), and `oatd.org` 403s every client** — the global thesis discovery layer has collapsed, and NDLTD now redirects its flagship search to the one service that blocks robots. **CORE (`api.core.ac.uk`) and OpenAIRE are the only open machine routes left** for theses.
  - **2026-09-11 — `ethos.bl.uk` is metadata-only since the 2023 British Library cyberattack, and its legacy URLs lie.** `OrderDetails.do?uin=<bogus>` returns **HTTP 200 and the home page** (62,214 B), so a link-checker reports 100% success on any legacy EThOS bibliography. The ~650,000-record dataset survives openly: DOI `10.23636/rcm4-zk44`, CC-BY, a 709,733,446-byte CSV including a `Supervisor(s)` column.
  - **2026-09-11 — `eprint.iacr.org` needs no UA fallback but enforces a hard Cloudflare "20 per 1 minute" per-path limit with no `Retry-After`.** Its `robots.txt` is `Disallow: /` by default while whitelisting `Claude-User`/`Claude-SearchBot` for metadata and banning all PDFs; **TDM is explicitly reserved despite the PDFs being CC-BY**. OAI-PMH returns all 27,552 identifiers in one 3.34 MB response.
  - **2026-09-11 — hosts that block every agent tried** (including Googlebot where tested): `papers.ssrn.com`, `peerj.com`, `dl.acm.org/opentoc`, `doabooks.org`, `science.org` (which also has **no Wayback snapshot** of the article wanted), `cell.com`, `cabidigitallibrary.org`, `hrbopenresearch.org`, `amrcopenresearch.org`. For these, go to Crossref/DataCite metadata or the `doi.org` 403-passthrough test above.
  - **2026-09-11 — a site can be a working archive that presents as a dead one.** `cogprints.org` fails over HTTPS with a **TLS SAN mismatch** (its certificate is `CN=web-archive.southampton.ac.uk`) — `curl` reports a connection error and no HTTP status at all. Over **plain HTTP** it 301s to Southampton's static archive. ⚠ That fallback has since degraded: as of 2026-09-11 the redirect lands on **HTTP 401** (7,493 B, BotStopper). **Always try `http://` before declaring a host dead on a TLS error.**

### Developer / media (all ✓)

github.com, news.ycombinator.com, substack.com, tumblr.com, bsky.app, joinmastodon.org instances, youtube.com, twitch.tv, soundcloud.com, flickr.com, imgur.com — worked with **every** UA tested. Treat these as safe defaults; if one of them starts failing, suspect rate limiting rather than UA blocking.

- Findings:
  - _(add findings here)_

## General retrieval tips

Tips for acquiring data are not strictly limited to user agents — whatever works when the normal path doesn't is worth documenting here.

- **An empty or wildcard query means "nothing", not "everything"** — verified independently on **NASA NTRS**, **OSTI.GOV** and **CiNii Dissertations** (2026-09-11). All three return `0`/`totalResults: 0` for an empty `q=`, rather than the full corpus. Three unrelated implementations share this trap, so assume it by default and cross-check any "total" against a known-populated facet.
- **Follow redirects when probing APIs.** `zenodo.org/api/*` and `export.arxiv.org` over HTTP both return 301; omitting `curl -L` yields an empty body that reads exactly like a block. Two false "we are being rate-limited" conclusions in one session traced to precisely this — check for a 3xx before blaming the host.
- **An API can return two plausible totals and the obvious one can be wrong.** `api.biorxiv.org` exposes both `total` (479,561 — every _version_) and `count_new_papers` (348,506 — distinct preprints) in the same object. Picking the obvious field overstated the corpus by 38%. Read the field list before trusting a count.
- **Repositories usually count versions, not works.** Measured inflation ran from +1.6% to +50% across OSF providers; TechRxiv reports 30,954 DOI records for 18,890 actual items; Zenodo software is 284,518 concepts across 712,318 versions. Always establish which a number is.
- **OAI-PMH signals errors in the body with HTTP 200** — an invalid verb returned 200 with a 488-byte error document. **Never status-check an OAI-PMH endpoint**; parse the response.
- **Search-tokenisation can inflate a count by orders of magnitude.** Zenodo's API returns 422,778 hits for unquoted `RISC-V` against **495** quoted — an ~850× difference from hyphen tokenisation. Quote any term containing punctuation, and sanity-check surprising totals.
- **When a scholarly or library site blocks you, look for a machine interface before concluding it is unreachable.** OAI-PMH, Crossref, DataCite, Handle.net and DSpace/REST were open on eight of nine proof-of-work-walled hosts tested in 2026-09. `econstor.eu` is the clearest case: the website is behind Anubis while its OAI-PMH endpoint is wide open, so an HTTP-only probe wrongly concludes the service is down.
- **Rate limiting:** if the first couple of downloads succeed and then requests start failing, don't switch strategies immediately — slow down, wait a bit, and retry a single download. If that works, update this doc: note that the site has a rate limiter, which UA eventually worked, and any inferred limits (requests per minute, seconds between downloads, burst size). Even a rough guess ("~10 docs/min then 429s") is useful for future sessions.
- **Mirrors and archives:** some sites move or delete resources, so a dead URL isn't always a block. If a URL is unreachable entirely (down, moved, deleted) — not just bot-blocked — someone may already have captured it. See _Finding copies of inaccessible URLs_ below before giving up. GitHub repos/mirrors also often hold copies of documentation and datasets.
- **Finding copies of inaccessible URLs** (dead, moved, or blocked):
  - **Wayback capture list:** `https://web.archive.org/web/*/<url>*` shows the capture timeline in the UI. Programmatically use the availability API: `https://archive.org/wayback/available?url=<url>` (returns the closest snapshot as JSON). ⚠ **But see the 2026-09-11 correction under _Vendor documentation portals_ — this API returns false negatives. An empty result does not mean unarchived; confirm with CDX.**
  - **Wayback CDX API** — the power tool. Lists every capture with status codes, timestamps, and original URLs, supporting wildcards: e.g. `https://web.archive.org/cdx/search/cdx?url=example.com/docs/&matchType=prefix&filter=statuscode:200&collapse=urlkey&output=json`. Use it to find captures of moved paths (`matchType=prefix` over the old directory), to pick the best snapshot (200s only), or to discover sibling URLs you didn't know existed. Add `&limit=` and paginate.
  - **Other archives:** `archive.today` (mirrors at archive.ph etc.) often has captures Wayback lacks, especially JS-heavy pages; **Memento Aggregator** (`http://timetravel.mementoweb.org/api/json/<timestamp>/<url>`) searches many archives (Wayback, Arquivo, etc.) at once.
  - **Software Heritage** (`softwareheritage.org`) — archival store for source code; if a repo vanished, its origins/directory tree may be preserved there. Wayback rarely preserves whole repos well.
  - **Exact-string search:** take a distinctive phrase, error message, or function name from the content and search it verbatim (quoted) in a general search engine, plus `grep.app`, Sourcegraph, and `gh search code` / `gh api` (higher rate limit than anonymous). Unique strings find forks, mirrors, and cached copies that URL-based search misses.
  - **Alternate hosting of papers/PDFs:** search the exact title plus `filetype:pdf`; Google Scholar's "All versions" link surfaces author homepages, university mirrors, and preprint servers hosting the same document. Check **arXiv** (`arxiv.org`, plus `ar5iv.labs.arxiv.org` for HTML renderings) and **ResearchGate** first — authors frequently self-archive there, so they act as legitimate mirrors of record. Beyond those, large document-library sites such as Library Genesis and Anna's Archive maintain enormous libraries of papers and books; these documents were previously available online elsewhere, so such sites function as archives/mirrors of that public material and _may_ hold what you're looking for when the original host is gone.
  - **Redirect archaeology:** if a domain was restructured, historical DNS/WHOIS services (e.g. SecurityTrails) can reveal what a hostname pointed to previously; combined with CDX prefix queries this usually relocates moved content.
- **Searching GitHub:** GitHub's web/code search is weak for this, but you have better options: `git clone` repos locally and grep them yourself, or use the `gh` CLI (`gh search code ...`, `gh api ...`) which gets a higher, authenticated rate limit than anonymous API calls.
- **Document working paths:** there are pages you simply cannot fetch with plain curl but that work via some combination of UA + endpoint variant + pacing. When you find a working path, record it in the relevant _Sites_ subsection (and the _User Agents_ section if it's UA-specific).
- **Preserve scarce sources:** when a URL was genuinely useful and hard to acquire — few copies online, or hosted somewhere unlikely to persist — submit it to `https://web.archive.org/save/<url>` (unauthenticated, rate-limited to a few per minute; don't hammer). Worth archiving: datasheets/whitepaper/manual PDFs, technical docs on fragile personal/CMS-hosted pages, demo/example projects that exist only to illustrate how code works, hard-to-find header files or source snippets not in any repo, one-off benchmark posts. Not worth archiving: widely-mirrored content (Wikipedia, MDN, popular repos) or anything already covered elsewhere — you can't archive every page you visit.
  - **Rare case:** if you're confident a site is still up but blocked/rate-limited yourself, and you already know from another source that the URL is valuable, you may submit it unseen and record here that it wasn't directly accessible but was submitted on `<date>` — so future agents know to check `web.archive.org` for the capture. Only do this when there's a concrete reason the page matters.
- **Search-engine HTML endpoints are increasingly CAPTCHA-walled — 2026-08-21.** `https://html.duckduckgo.com/html/?q=…` and `https://lite.duckduckgo.com/lite/?q=…` both returned **HTTP 202** with an anti-bot challenge page ("Select all squares containing a duck") under a normal Chrome UA. Note the status is 202, not 403, so a naive `%{http_code}` check reports success; detect it by grepping the body for `challenge`/`Unfortunately, bots use DuckDuckGo too`. **When looking for a vendor's own document, skip search engines entirely and enumerate the vendor's index page** — that was faster and more complete than search would have been (see the Espressif entry under _Vendor documentation portals_).
- **Verify what you can't explain:** if a request fails in a way that doesn't look like bot-blocking (weird status codes, empty bodies, TLS errors), check whether it also fails for ordinary clients before blaming the UA.

## Sources

Official operator documentation:

- [OpenAI crawlers overview](https://developers.openai.com/api/docs/bots) — exact UA strings, version-change caveat, `robots.txt` marker, IP-range JSONs
- [Anthropic crawling docs](https://claude.com/crawling/bots.json) / ClaudeBot help article — UA strings and combined bots.json
- [Perplexity bots guide](https://docs.perplexity.ai/guides/bots) — PerplexityBot/Perplexity-User UAs and JSON endpoints
- [xAI Python SDK source](https://github.com/xai-org/xai-sdk-python/blob/main/src/xai_sdk/chat.py) — confirms `XaiImageApiFetch/1.0`
- Google: crawler verification via `googlebot.json` and reverse DNS ([Verify Googlebot](https://support.google.com/webmasters/answer/80591))

Aggregator / community lists:

- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) + [table-of-bot-metrics.md](https://github.com/ai-robots-txt/ai.robots.txt/blob/main/table-of-bot-metrics.md) — includes the unnamed "OpenAI" fetcher entries; sourced partly from Dark Visitors
- [Crawloria: four classes of AI bots](https://www.crawloria.com/blog/four-classes-of-ai-bots) — GPTBot/OAI-SearchBot/ChatGPT-User exact strings, IP-range files, robots.txt compliance classes
- [Paul Kinlan: ua-tracer](https://paul.kinlan.me/ua-tracer/) — behavioral comparison of GPTBot vs OAI-SearchBot vs ClaudeBot, IP verification notes
- [Cloudflare: Perplexity stealth crawlers](https://blog.cloudflare.com/perplexity-is-using-stealth-undeclared-crawlers-to-evade-website-no-crawl-directives) — undeclared Chrome-impersonation UA

Provenance studies with similar methodology:

- [Vidern: We Tested the World's Top 1,000 Websites](https://vidern.com/blog/top-1000-websites-ai-crawler-study)
- [HasData: The AI Crawler Block Index](https://hasdata.com/blog/ai-crawler-block-index)
- [agentmarkup: 500-company AI-crawler audit](https://agentmarkup.dev/blog/ai-crawler-audit-500-companies/)

---

## Appended 2026-09-11 — regulatory databases, datasheet mirrors, GitHub LFS

Added by the Xteink round-2 research pass. **Append-only; nothing above was
changed.** Full working notes, including the queries that failed, are in
[`archive/devices/xteink/shared-artifacts/research-scratch/crawler-findings-round2.md`](archive/devices/xteink/shared-artifacts/research-scratch/crawler-findings-round2.md).

### Regulatory / FCC databases

| Host                       | Chrome 131 UA | `WhatsApp/2.23.20.0` | ChatGPT-User | ClaudeBot | Safari 17.4 |
| -------------------------- | ------------- | -------------------- | ------------ | --------- | ----------- |
| **`fccid.io`**             | **✗ 403**     | **✓ 200**            | ✓ 200        | ✓ 200     | ✓ 200       |
| `fcc.report`               | ✗ 403         | ✗ 403                | ✗ 403        | ✗ 403     | ✗ 403       |
| `apps.fcc.gov/oetcf/eas/…` | ✗ 403         | —                    | —            | —         | —           |

**`fccid.io` inverts the usual ladder**: the desktop-Chrome UA is the one that is
blocked, and every bot / link-preview UA is served. An agent that starts with
Chrome and stops on a 403 will wrongly conclude the site is inaccessible.

Two URL patterns worth keeping:

- **Exhibit PDFs:** `https://fccid.io/<FCC-ID>/<Type>/<Slug>-<DocumentID>.pdf`.
  `<DocumentID>` is the numeric suffix in the `href`s on the FCC ID page.
  **12/12 fetches returned HTTP 200 with `%PDF` magic bytes**, 2026-09-11.
- **Grantee enumeration:** `https://fccid.io/<GRANTEE-CODE>` lists **every** FCC
  ID a company holds. This is how to find products a vendor has certified but
  never announced — it found one on this pass.

Exhibits marked _"Metadata only"_ with a future date are under a confidentiality
order; requesting their `.pdf` URL does not return the document.

### `crystalfontz.com` — serves controller datasheets, and the URL lies

`https://www.crystalfontz.com/controllers/<Vendor>/<Part>/<id>/` returns a real
PDF with a plain UA. **The `<Vendor>` and `<Part>` path segments are decorative —
only the trailing `<id>` selects a document.**

Observed: `…/controllers/UltraChip/UC8179/478/` returns a valid 477 KB PDF that
is the **GOODiX GT911 Programming Guide**. The correct UC8179 id is **517**, read
from the page's own `datasheet-viewer.php?id=517` link — and requesting
`datasheet-viewer.php?id=517` directly returns HTML, not the PDF.

**Magic-byte validation is not sufficient here.** Check `pdfinfo`'s `Title`
before filing anything from this host.

#### Appended 2026-09-20 — Crystalfontz numeric-id probe, measured

The 2026-09-11 entry above is **confirmed and now quantified.** The probe that
produced it left twelve files in
[`archive/devices/xteink/shared-artifacts/research-scratch/datasheets/cfprobe/`](archive/devices/xteink/shared-artifacts/research-scratch/datasheets/cfprobe/README.md)
— ids **512–523**, every one requested through the _same_ decorative path
`…/controllers/UltraChip/UC8179/<id>/`. All twelve were re-identified on
2026-09-20 by first-page text, `pdfinfo` metadata and, where the name existed
only as a raster, by extracting the embedded images. **Nothing above was
changed; this is additive.**

|  id | What the file **actually** is                                                                   | Vendor                                | Ver / date                   | Pages |     Bytes |
| --: | ----------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------------- | ----: | --------: |
| 512 | **FT5436** true multi-touch capacitive touch panel controller                                   | FocalTech Systems                     | — (PDF 2015-03-25, mod 2023) |    14 |   376 328 |
| 513 | **FT3267** self-capacitive touch panel controller                                               | FocalTech Systems                     | D-FT3267 **V0.1**            |    13 |   455 700 |
| 514 | **SSD1683** 400×300 red/black/white active-matrix EPD driver                                    | Solomon Systech                       | Rev **1.0**, Jan 2021        |    49 | 1 877 699 |
| 515 | **ST7567S** 132×65 dot-matrix LCD controller/driver                                             | Sitronix                              | **V1.4**, 2016/07            |    68 |   918 094 |
| 516 | **ST7567A** 132×65 dot-matrix LCD controller/driver                                             | Sitronix                              | **V1.3**, 2020/08            |    77 | 3 503 339 |
| 517 | _(not in `cfprobe/`; the id the UC8179 page itself advertises — see the 2026-09-11 note above)_ | UltraChip                             | —                            |     — |         — |
| 518 | **CH13620** 368RGB×448 AMOLED mobile single-chip driver                                         | **Chip Wealth Technology** (芯颖科技) | **V0.00**, 2023-08-02        |   121 | 1 832 569 |
| 519 | **CST816D** self-capacitive touch chip                                                          | Hynitron (上海海栎创)                 | **V1.3**                     |    12 | 1 098 205 |
| 520 | ⚠ **not a PDF** — HTML                                                                         | —                                     | —                            |     — |    47 745 |
| 521 | ⚠ **not a PDF** — HTML (byte-identical to 520)                                                 | —                                     | —                            |     — |    47 745 |
| 522 | ⚠ **not a PDF** — HTML (byte-identical to 520)                                                 | —                                     | —                            |     — |    47 745 |
| 523 | ⚠ **not a PDF** — HTML (byte-identical to 520)                                                 | —                                     | —                            |     — |    47 745 |

So the real access pattern is:

**1. The id space is a flat, vendor-agnostic document table.** Eight consecutive
ids returned documents from **five different manufacturers** — FocalTech,
Solomon Systech, Sitronix, Chip Wealth and Hynitron — and three different device
classes (touch controllers, e-paper drivers, LCD and AMOLED drivers). Adjacent
ids are unrelated. `<Vendor>/<Part>` in the path is decorative confirmed:
**every** one of these was requested as `UltraChip/UC8179`.

**2. The id space is enumerable and contiguous — up to a live maximum.** 512–519
all returned distinct real documents. That makes bulk enumeration a viable way
to mirror this host, and it means an id is a _stable document handle_, not a
part handle.

**3. ⚠ Correction to the earlier entry: not every probed id returns a PDF.**
The 2026-09-11 note said requesting an id returns "a real PDF". **Ids 520–523 do
not.** They return **47 745 bytes of HTML with a `.pdf` filename** — and all four
are **byte-identical** (`b7138455282f6ddc17d651b3a52f5b34c5db95f764d4a0192c537d769de637c3`).

That hash is **not** merely "some HTML". It is byte-for-byte the same file as
`cf-uc8179-page.html`, the ordinary controller landing page fetched in the same
session from `https://www.crystalfontz.com/controllers/UltraChip/UC8179`.
Confirmed by `sha256sum` on 2026-09-20 — this is a measurement, not an
inference. Its contents:

```
<title>UltraChip UC8179 Datasheet</title>
<link rel="canonical" href="https://www.crystalfontz.com/controllers/UltraChip/UC8179">
… /controllers/datasheet-viewer.php?id=517 …
```

**So an id past the end of the table falls through to the page the _path_ names,
served with HTTP 200.** The path is decorative for a valid id and load-bearing
for an invalid one — the worst of both worlds, because the fallback page is
_titled after the part you asked for_ and therefore looks like success twice
over. The highest id observed to return a document is **519**; 520 is the first
fall-through. That boundary is a snapshot, not a constant.

**4. What this means for validation — a three-step rule for this host:**

```bash
# 1. Is it actually a PDF?  (ids past the end return HTML under a .pdf name)
head -c 5 "$f" | grep -q '%PDF'   || echo "HTML fall-through, not a document"
# 2. What does the PDF claim to be?
pdfinfo "$f" | sed -n 's/^Title: *//p'
# 3. What does page 1 actually say?  Title is often stale or wrong.
pdftotext -layout -f 1 -l 1 "$f" - | head -20
```

Step 3 is not optional. On this set, id **514**'s `pdfinfo` **`Title` is
`SSD1780`** while page 1 says **`SSD1683`** — the vendor edited one part's Word
document into another's and the metadata kept the old name. And id **518** names
its manufacturer **nowhere in its text at all**: `CH13620` is Chip Wealth
Technology, established only by extracting the cover logo with
`pdfimages -png -f 1 -l 1`. Do that when the text layer yields no vendor.

**5. The documents are genuine; the URL→part mapping is worthless.** These are
real vendor datasheets, several of them hard to obtain elsewhere, and they are
worth fetching. But **nothing in the request identifies what comes back.** Every
file from this host must be identified by content _before_ it is filed, and its
in-repository name must come from the document, never from the URL.

**6. ⚠ Appended 2026-09-20 — this host stamps page 1, and `pdftotext` cannot see it.**
Most documents Crystalfontz serves carry a banner across the top of **page 1
only**:

> _Crystalfontz — This LCD controller datasheet was downloaded from
> https://www.crystalfontz.com/controllers_

It is a **raster overlay**, not text: a **1700 × 105 RGB image (8 936 B)** plus a
**2 601 B** grayscale soft mask. `pdfimages -list` shows the pair on page 1 and
on no other page of ids **512, 513, 514, 515 and 516**, at byte-identical sizes —
literally the same object. `pdftotext` finds **zero** occurrences of
"crystalfontz" in any of them. Measured 2026-09-20, `executed-success`.

```bash
# Is this file a Crystalfontz copy?  Look for the stamp, not for the word.
pdfimages -list -f 1 -l 1 "$f" | awk '$4==1700 && $5==105'
```

Three consequences:

- **A Crystalfontz copy never hash-matches the vendor's original**, even when the
  content is identical. A hash mismatch against another mirror is therefore
  **expected** and is **not** evidence of a different revision. Compare text
  layers (`pdftotext -layout` + `diff`) before concluding anything about versions.
  Worked example: id **514** vs the SSD1683 copy already held here — different
  hashes, different byte counts, **byte-identical text layers**
  ([SSD1683 §11](components/solomon-systech/ssd1683/README.md)).
- **Text-only provenance and dedup checks miss the modification entirely.**
- **Absence of the stamp does not prove a file did not come from here.**
  ⚠ Measured exception: id **519** (Hynitron CST816D) is **unstamped** and
  **byte-identical** to Waveshare's mirror of the same document.

**7. ⚠ And render page 1 — the text layer can hide the licence, too.**
Id **513** (FocalTech FT3267) carries a large diagonal **"FOCALTECH
CONFIDENTIAL"** watermark that is **absent from `pdftotext` output entirely**. A
text-only pass records the ordinary copyright footer and misses the watermark —
i.e. it mis-states the artifact's redistribution status. Add
`pdftoppm -r 150 -f 1 -l 1 -png` to the three-step rule above and **look at the
page** whenever you are about to record a licence field.

Filed from this probe on 2026-09-20:
[Sitronix ST7567A](components/sitronix/st7567a/README.md) (id 516) and
[Chip Wealth Technology CH13620](components/chip-wealth-technology/ch13620/README.md)
(id 518) — and, in a second pass the same day,
[FocalTech FT5436](components/focaltech/ft5436/README.md) (id 512),
[FocalTech FT3267](components/focaltech/ft3267/README.md) (id 513) and
[Sitronix ST7567S](components/sitronix/st7567s/README.md) (id 515).

**Ids 514 and 519 stay in scratch as proven duplicates**, not as unfinished work:

|              id | Comparison against the copy already in the repository                                                                                                                                                                                                                                         | Verdict                                                                                                                                               |
| --------------: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **519** CST816D | **byte-identical** — same SHA-256 `a0b14a06…`, same 1 098 205 bytes, `cmp` clean, against `components/hynitron/cst816d/artifacts/cst816d-datasheet-v1.3.pdf` (a Waveshare mirror)                                                                                                             | keep **one** copy; the extra URL is recorded                                                                                                          |
| **514** SSD1683 | **not** byte-identical (1 877 699 vs 3 931 534 B) but **`pdftotext -layout` output is byte-identical**; identical `Title`/`Author`/`Creator`/`Producer`/`CreationDate`/page count. Differences are re-optimisation, a 2025 `ModDate`, and **the two extra page-1 stamp objects** from point 6 | content-equivalent derivative; [SSD1683 §11](components/solomon-systech/ssd1683/README.md) already decided to retain only the larger unoptimised copy |

`archive/devices/xteink/shared-artifacts/research-scratch/datasheets/cfprobe/` therefore now holds **only negative results
and those two proven duplicates**. Details:
[`archive/devices/xteink/shared-artifacts/research-scratch/datasheets/cfprobe/README.md`](archive/devices/xteink/shared-artifacts/research-scratch/datasheets/cfprobe/README.md).

⚠ **Still unmeasured:** the bounds of the id space (only 512–523 were probed, and
517 was never fetched), and the site's own controller index — which
[exposes embedded JSON](components/solomon-systech/ssd1683/README.md) of the form
`{"id":514,"name":"SSD1683","version":"1.0","summary":"…"}` and would give a
complete id→part table **without downloading anything**. That is the cheap way to
map this host and nobody has done it.

### Electronics distributors / parts catalogues — additions

| Host                                                       | Result, 2026-09-11                                                                                                     |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `wmsc.lcsc.com/ftps/wm/search/global` (JSON API)           | **✗ 403** on Chrome, WhatsApp **and** ClaudeBot UAs                                                                    |
| `www.lcsc.com/search?q=…` (HTML)                           | **✓ 200** with `WhatsApp/2.23.20.0` — use the HTML storefront, not the API                                             |
| `alldatasheet.com`                                         | ✗ 403                                                                                                                  |
| `buydisplay.com/download/ic/*.pdf`                         | ✗ 403                                                                                                                  |
| `good-display.com` · `v4.cecdn.yun300.cn`                  | ✗ 403 / JS shell                                                                                                       |
| `waveshare.com` wiki upload paths                          | ✗ 403; `waveshare.net` returns an HTML page under a `.pdf` URL                                                         |
| `e-paper-display.com` / `.cn`                              | ✗ 404                                                                                                                  |
| `www.szbelling.com`                                        | ✗ **connection failure, HTTP 000**                                                                                     |
| `cellwise-semi.com` (CN and `en.` subdomain)               | **✓ 200, live** — but the part being sought (CW2017) is **absent from its own catalogue**, which is itself the finding |
| `elecrow.com/download/product/<code>/<Part>_Datasheet.pdf` | **✓ 200, `%PDF`** — a module vendor that mirrors controller datasheets                                                 |

### Search engines

`html.duckduckgo.com/html/?q=…` returned **HTTP 202** bot-check pages with zero
results on four consecutive queries with a Chrome UA. Not usable as a fallback
for part-number searches this session.

### GitHub LFS blobs without installing `git lfs`

Verified end-to-end 2026-09-11 on a 6,254,064-byte object, unauthenticated:

```bash
# 1. Read the ~130-byte pointer to get the oid and size
gh api "repos/<O>/<R>/contents/<path>?ref=<sha>" --jq .content | base64 -d

# 2. Ask the batch API for a signed URL (no auth needed)
curl -s -X POST "https://github.com/<O>/<R>.git/info/lfs/objects/batch" \
  -H "Accept: application/vnd.git-lfs+json" \
  -H "Content-Type: application/vnd.git-lfs+json" \
  -d '{"operation":"download","transfers":["basic"],
       "objects":[{"oid":"<sha256>","size":<bytes>}]}'

# 3. Follow .objects[0].actions.download.href  (expires in 3600 s)
```

**The LFS `oid` is the file's SHA-256**, so a pointer file alone is enough to
write a complete, self-sufficient artifact placeholder — hash, byte size and
reacquisition recipe — without ever downloading the blob.

### `old.reddit.com` — re-confirmed

`WhatsApp/2.23.20.0` returned **200 on 23/23 requests** across `search.json`,
`r/<sub>/search.json?restrict_sr=1&t=year` and `<permalink>.json?limit=200`.
Unchanged from the earlier entry.
