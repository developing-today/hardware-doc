# ARCHIVED: `2AN3WM5CAPCC1101-aitdg-260609002w5-fcc-rf-exposure-20cm.pdf`

> This file was **moved out of the repository**, not deleted.
> Archived **2026-09-11** by the round-2 index merge.

**Reason:** bulk FCC exhibit — rf exposure info, 196,253 B (0.19 MiB). The round-2 artifact split keeps internal photographs and ID-label exhibits in the repository (they are the identification and teardown evidence) and archives the full test reports, RF-exposure annexes, users manuals and external-photo sets, which are bulky and repetitive.

## Identity

| Field                     | Value                                                                                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Original repo path        | `devices/m5stack/cap-cc1101/artifacts/certification/2AN3WM5CAPCC1101-aitdg-260609002w5-fcc-rf-exposure-20cm.pdf`                                                         |
| Archived to               | `/home/user/repo-archive/hardware-doc/devices/m5stack/cap-cc1101/artifacts/certification/2AN3WM5CAPCC1101-aitdg-260609002w5-fcc-rf-exposure-20cm.pdf`                    |
| Type                      | file (PDF, magic-byte validated `%PDF`)                                                                                                                                  |
| Size                      | 196,253 B (0.19 MiB)                                                                                                                                                     |
| SHA-256                   | `253c5be1e0ff6fa0c12c534433414093134fbcb4fc5f739a58536d8ce96d8c42`                                                                                                       |
| FCC ID                    | **`2AN3WM5CAPCC1101`**                                                                                                                                                   |
| Exhibit type              | **RF Exposure Info**                                                                                                                                                     |
| Exhibit title, as filed   | AiTDG-260609002W5_FCC RF EXPOSURE 20cm                                                                                                                                   |
| FCC document id           | 9617200                                                                                                                                                                  |
| Upstream publication date | 2026-09-02                                                                                                                                                               |
| Grant date                | 2026-09-02                                                                                                                                                               |
| Equipment class           | M5Cap CC1101, 902.3-923.4 MHz                                                                                                                                            |
| Applicant                 | M5Stack Technology Co.,Ltd 🇨🇳                                                                                                                                            |
| Test firm                 | Dongguan Yaxu (AiT) Technology Limited                                                                                                                                   |
| Retrieved                 | 2026-09-11                                                                                                                                                               |
| Licence                   | **US Government public record.** FCC equipment-authorisation exhibits are published by a federal agency under 47 CFR §2.1033 and carry no copyright claim by the agency. |
| Redistribution status     | **`allowed`**                                                                                                                                                            |
| Disposition               | `archive`, placeholder in repository                                                                                                                                     |

## How to get it back

Independent reacquisition URLs, most reliable first:

- <https://fccid.io/2AN3WM5CAPCC1101/RF-Exposure-Info/AiTDG-260609002W5-FCC-RF-EXPOSURE-20cm-9617200.pdf>  
  fccid.io mirror — **200**, but only to a non-browser UA (`curl/8.5.0`, `WhatsApp/2.23.20.0`, `ChatGPT-User/1.0`, `ClaudeBot/1.0`). A Chrome UA gets a Cloudflare 403. The `.pdf` suffix is required.

- <https://apps.fcc.gov/eas/GetApplicationAttachment.html?id=9617200>  
  official FCC Equipment Authorization System attachment — the primary record. **403 to all five UAs tried from this host on 2026-09-11**; try from another network.

- <https://fcc.report/FCC-ID/2AN3WM5CAPCC1101/9617200.pdf>  
  fcc.report mirror. **403 to all five UAs tried on 2026-09-11.**

- <https://fccid.io/2AN3WM5CAPCC1101>  
  the filing's exhibit index — re-read the row to recover a changed document slug.

- <https://web.archive.org/web/2/https://fccid.io/2AN3WM5CAPCC1101/RF-Exposure-Info/AiTDG-260609002W5-FCC-RF-EXPOSURE-20cm-9617200.pdf>  
  Wayback Machine, if every live route is dead.

Restore from the local archive, if you have one:

```bash
mv "/home/user/repo-archive/hardware-doc/devices/m5stack/cap-cc1101/artifacts/certification/2AN3WM5CAPCC1101-aitdg-260609002w5-fcc-rf-exposure-20cm.pdf" \
   "devices/m5stack/cap-cc1101/artifacts/certification/2AN3WM5CAPCC1101-aitdg-260609002w5-fcc-rf-exposure-20cm.pdf"
```

Or re-download and verify — note the User-Agent, which is not optional:

```bash
curl -fsSL -A "curl/8.5.0" "https://fccid.io/2AN3WM5CAPCC1101/RF-Exposure-Info/AiTDG-260609002W5-FCC-RF-EXPOSURE-20cm-9617200.pdf" -o "2AN3WM5CAPCC1101-aitdg-260609002w5-fcc-rf-exposure-20cm.pdf"
echo "253c5be1e0ff6fa0c12c534433414093134fbcb4fc5f739a58536d8ce96d8c42  2AN3WM5CAPCC1101-aitdg-260609002w5-fcc-rf-exposure-20cm.pdf" | sha256sum -c -
```

The archive path above is a **convenience**. Everything needed to recover this file without the archive — hash, byte size, FCC ID, exhibit type, document id, publication date and 5 URLs — is in this file.
