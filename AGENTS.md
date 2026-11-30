# AGENTS.md — hardware-doc

This repository is the **hardware research knowledge base**. It is a standalone repo
(`developing-today/hardware-doc`) that is normally checked out **beside** the repo that
consumes it, and symlinked into place from there.

```
<repo-parent>/
├── code/                     ← consuming repo (config, infra, …)
│   └── doc/hardware  ──────────┐   symlink
├── hardware-doc/     ←─────┘   THIS REPO
└── repo-archive/       bulk artifacts moved out of this repo (separate repo, usually unpublished)
```

## Paths — always resolve, never hardcode

Two sibling directories matter, and both are located **relative to the real repository
root**, not the working directory and not `~`.

| What                  | Location                     |
| --------------------- | ---------------------------- |
| This repo             | `<repo-parent>/hardware-doc` |
| Bulk artifact archive | `<repo-parent>/repo-archive` |

The archive is **its own git repository**, typically **unpublished/private** because of its
size (multiple GB). It is not a submodule of this repo and is not required — every archived
artifact leaves a placeholder here carrying hashes and recovery URLs.

**Resolve the real root with the git _common_ directory**, which is worktree-safe:

```bash
ROOT="$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"
PARENT="$(dirname "$ROOT")"
ARCHIVE="$PARENT/repo-archive"
```

`--git-common-dir` matters: inside a linked worktree, `--git-dir` points at
`.git/worktrees/<name>` while `--git-common-dir` still points at the main `.git`. Using
`--show-toplevel` would give you the _worktree_ root, which is the wrong parent.

Historically the archive was referred to as `../repo-archive`. That happens to be
correct when the repo lives at `~/hardware-doc`, but it is wrong under worktrees and on
any machine with a different layout. **Write `../repo-archive` relative to the
repo root, or resolve it with the command above.**

## Symlinks and `--skip-worktree`

Two symlinks are **tracked**, both committed in **relative** form:

| Link                            | Committed target                       | Points at                                         |
| ------------------------------- | -------------------------------------- | ------------------------------------------------- |
| `archive` (this repo)           | `../repo-archive/hardware-doc`         | this repo's subtree of the bulk-artifact archive  |
| `scratch` (this repo)           | `../repo-archive/scratch/hardware-doc` | this repo's subtree of the archive's scratch area |
| `doc/hardware` (consuming repo) | `../../hardware-doc`                   | this repo                                         |

⚠ Both archive links end in **`hardware-doc` — the name of this repository**, not at the archive
root. `repo-archive` serves _any_ sibling repo and namespaces everything by source repo name, so
the general form is `../repo-archive/<reponame>` and `../repo-archive/scratch/<reponame>`.

The practical consequence: `archive/components/…` resolves to
`repo-archive/hardware-doc/components/…`, so a path written `archive/hardware-doc/…` repeats the
segment and **will not resolve**. It fails silently in Markdown — the link simply points at
nothing.

Relative is right for the normal sibling layout and keeps every clone identical to
`HEAD`. It breaks only where `../..` does not reach the target — most often a linked
worktree parked outside the repo parent. There, `hardware-doc-init.sh` substitutes an
**absolute** path derived from the git common dir.

Substituting makes the worktree differ from `HEAD`, so the script then marks the path
`--skip-worktree`.

> **`.gitignore` cannot do this.** It applies only to _untracked_ paths. A tracked file
> keeps reporting modifications no matter what `.gitignore` says. `--skip-worktree` is the
> only thing that suppresses it. The `archive/*` and `doc/hardware/*` ignore entries exist
> to stop the link _contents_ being committed if a link is replaced by a real directory.

### Reference archived artifacts as `archive/…` and `scratch/…`

Two tracked symlinks point into this repo's **own slice** of the shared archive:

| Link      | Target                                 | Contains                                         |
| --------- | -------------------------------------- | ------------------------------------------------ |
| `archive` | `../repo-archive/hardware-doc`         | bulky artifacts moved out of here                |
| `scratch` | `../repo-archive/scratch/hardware-doc` | raw fetches, provenance snapshots, working files |

So a placeholder reads:

```
| Archived to | `archive/devices/<vendor>/<board>/artifacts/…` |
```

— the path after `archive/` is **the same path it had in this repository**. No prefix to
remember, nothing to recompute.

The archive is namespaced by source repository:

```
repo-archive/
├── hardware-doc/          ← what `archive` points at
└── scratch/hardware-doc/  ← what `scratch` points at
```

A second repository's material would sit beside these rather than colliding. Paths are
relative to the repository root, so run restore commands from there.

The indirection is the point: **if the archive moves or is renamed, two symlinks change** and
every reference keeps working.

> Prose that explains the layout keeps the real sibling path (`../repo-archive`),
> because it describes where the directory actually is. Only followable paths use the links.

**Caveat.** While `--skip-worktree` is set, git refuses to update that path. If a committed
link target ever legitimately changes upstream, a clone carrying the flag will **not** pick
it up on pull, and merges or checkouts touching it can fail with `Entry ... not uptodate`.
Clear it with:

```bash
git update-index --no-skip-worktree archive        # or doc/hardware in the consumer
```

The script prints that exact command whenever it sets the flag, and only sets it when the
relative default genuinely does not work.

## What belongs where

| Content                                                                                                                                         | Goes in                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Authored research — device records, component records, feature guides, vendor guides                                                            | **this repo**                                                              |
| Small primary artifacts — schematics, datasheets, BOMs, firmware images, EDA sources                                                            | **this repo**, under `devices/**/artifacts/` or `components/**/artifacts/` |
| Bulky derived output — 3D STEP models, panelisation files, generated doc builds, enclosure meshes, prebuilt binaries already published upstream | **`../repo-archive/`**, with a `*.ARCHIVED.md` placeholder left behind     |
| Scratch downloads, raw HTML fetches, working files                                                                                              | `../hardware-doc-scratch/`                                                 |

Never delete an acquired artifact. Move it to the archive and leave a placeholder that
records size, SHA-256, upstream commit/author/licence and **multiple recovery URLs**.
[`tools/archive_artifact.py`](tools/archive_artifact.py) does this, verifies the move by
content fingerprint, and refuses to overwrite an existing archive entry.

## Research method

The full method lives in the skill: [`.agents/skills/hardware-device-research/SKILL.md`](.agents/skills/hardware-device-research/SKILL.md).

Points worth restating because they are repeatedly load-bearing:

- **Prefer primary machine-readable evidence.** A `.kicad_pcb` netlist beats a wiki table.
  Several findings in this repo exist only because the PCB was parsed rather than the docs read.
- **Cross-check across independent sources** and record which agree. Where they disagree,
  document the conflict rather than choosing silently.
- **Label evidence status** — `executed-success`, `reported-working`, `inferred`,
  `not-tested`. Never present an untested command as authoritative.
- **Record vendor documentation traps** in `vendors/<vendor>/README.md` — soft-404s, JS
  shells, licence mis-detection, pagination limits. They recur for every future part from
  that vendor.

## Web retrieval fallback

When retrieving public web content with `curl`, `wget`, Python HTTP clients, or similar tools:

1. Use the normal/default request first.
2. If the request returns a 403, 429, obvious bot-block page, or otherwise fails because of automated-client filtering, retry with a normal modern browser User-Agent:
   `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36`
3. If that still fails, try other well-known user agents — different sites block different agents, so it is worth rotating through several before giving up. Good next tries:
   - `WhatsApp/2.23.20.0` (link-preview fetcher; rarely blocked, often slips through news/paywall-adjacent CDNs)
   - `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot`
   - `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ClaudeBot/1.0; +claudebot@anthropic.com`
4. A full sorted list of known user-agent strings, which operators publish IP ranges for verification, and a site-by-site access matrix (which agents worked or failed on which domains) lives in [`ai-crawler-site-access-table.md`](./ai-crawler-site-access-table.md#user-agents). Check that section for details and prior findings — including notes about the specific domain you are hitting.
5. Do not use altered User-Agent headers when testing or debugging the actual HTTP behaviour of an application, API, website, authentication flow, or client, because doing so could hide genuine access-control or compatibility problems.
6. Do not treat a successful response obtained with an alternate User-Agent as evidence that the resource works normally for ordinary clients.
7. Do not use User-Agent substitution to bypass authentication, account permissions, or other explicit access controls.
8. **Document what works.** When plain requests fail but an alternate path succeeds, add your findings to `ai-crawler-site-access-table.md` (the agent's subsection under _User Agents_, the domain's subsection under _Sites_, or _General retrieval tips_) at any time, regardless of what the current session is about, and include the update in your next commit. Failures are worth recording too: e.g. "UA X has known failures on example.com, but UA Y worked."
9. **Preserve scarce sources.** If a URL was genuinely useful and hard to acquire — very few copies online, or hosted somewhere unlikely to persist — submit it to `https://web.archive.org/save/<url>` (works unauthenticated). This applies to the kind of thing that has no mirror: datasheets/whitepaper/manual PDFs, technical docs on fragile personal or CMS-hosted pages, demo/example projects that exist only to illustrate how some code works, hard-to-find header files or source snippets not in any repo or package manager, one-off benchmark posts. It does **not** apply to widely-mirrored content (Wikipedia, MDN, popular repos) or anything already covered elsewhere — you can't and shouldn't archive every page you visit. Anonymous saves are rate-limited to roughly a few per minute; don't hammer it.
   - **Rare case:** if you are confident the site is still up but you are blocked or rate-limited, and you already know from some other source that the URL is valuable (a citation, an API doc you need, source code relevant to the task), you may submit it unseen and record that it wasn't directly accessible but was submitted on `<date>` — e.g. in the relevant _Sites_ subsection of `ai-crawler-site-access-table.md` — so a future agent can check `web.archive.org` for the capture. Only do this when there's a concrete reason the page matters, not speculatively.

### GitHub: authenticate rather than rotate agents

`api.github.com` limits **per identity**, so no User-Agent helps. Use the token the user
already has — it takes the core limit from **60/hour to 5 000/hour**:

```bash
curl -fsSL -H "Authorization: Bearer $(gh auth token)" https://api.github.com/...
gh api repos/OWNER/REPO/git/trees/BRANCH?recursive=1   # handles auth + pagination itself
```

This matters here specifically: several vendor "wikis" are really GitHub repos — Seeed's is
`Seeed-Studio/wiki-documents` on branch `docusaurus-version` — and one recursive tree listing
can exhaust 60 requests in a single call. The resulting 403s carry
`X-RateLimit-Remaining: 0` and look exactly like bot-blocking; check that header before
rotating agents. Prefer `raw.githubusercontent.com` for file contents; it is not the API and is
far more permissive. Never print or commit the token.

## Size discipline

This repo is large by nature — see [`SIZE-AUDIT.md`](SIZE-AUDIT.md). Before adding
anything bulky:

- **Is it derived?** Gerbers, STEP exports and generated doc builds come from files already
  retained. Archive them.
- **Is it reproducible?** If it can be re-fetched from a pinned commit or a stable vendor
  URL, an archive placeholder with recovery URLs is usually enough.
- **Is it unique?** Firmware binaries are **not** byte-reproducible from source, and several
  datasheets here are not published by their manufacturer at all. Those stay.

Duplicate content is pooled into `shared-assets/` as relative symlinks by
[`tools/dedupe_shared_assets.py`](tools/dedupe_shared_assets.py). **Any size-accounting or
duplicate-detection script must skip symlinks** or it will double-count ~154 files and
report phantom waste.

## Pins, hashes and identifiers are append-only

**Never overwrite or delete a commit SHA, content hash, URL, version or artifact
identifier that is already recorded. Add the new one; mark the old deprecated.**

This applies to `examples/catalog.json`, `artifact-manifest.md`, every
`*.ARCHIVED.md` placeholder, `sources.md` tables, and any inline `@ <sha>`
citation in prose.

### Why

A recorded pin is evidence for a claim made _at that ref_. If you replace
`67ee512` with today's HEAD, every sentence in the tree that was written from
`67ee512` silently becomes unsourced — and nothing flags it. The old ref usually
still resolves on the host, and if the repo is later deleted, renamed or
force-pushed, the superseded SHA is the only thing that lets a future reader find
it in a fork or an archive.

This was learned the expensive way: a 2026-09-11 enrichment pass overwrote three
pins with current HEADs, breaking the link between three device-record findings
and the code they were actually read from.

### The rule, concretely

| Situation                        | Do                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------ |
| Upstream moved                   | Add the new SHA to `commit`; push the old into `prior_refs[]`                        |
| A claim was read at an older ref | Set `analysed_at_commit` and say so                                                  |
| A URL 404s                       | Keep it, add `status: dead` and the date; add the replacement alongside              |
| A project is renamed             | Keep the old `canonical_url` as a `prior_refs[]` entry                               |
| A hash changes                   | **Stop.** A changed hash for the same name+version is itself a finding — record both |
| An entry is incomplete           | Keep it. Mark the unknown fields `null` with a `_note_*` explaining why              |

**Incomplete entries are never deleted for being incomplete.** An entry with three
verified fields is strictly better than no entry, because it records that the
thing exists.

### Catalog schema for this

```jsonc
"commit":            "06e1e5ed…",   // current pin
"commit_date":       "2026-09-20",
"commit_subject":    "Merge pull request #1 …",
"analysed_at_commit":"67ee512024de", // what our prose was actually read from
"analysed_at_note":  "⚠ documentation claims were read at this earlier ref …",
"prior_refs": [
  { "commit": "67ee512024de", "date": "2026-09-06", "subject": "docs: audit …",
    "provenance": "handoff 03-new-projects.md, 2026-09-11",
    "resolves": true, "verified": "2026-09-11",
    "url": "https://github.com/…/tree/67ee512024de" }
]
```

Set `resolves` by actually checking (`GET /repos/{o}/{r}/commits/{sha}`), and
record the date you checked. `resolves: false` is valuable — it means the ref is
gone and only a fork or the Wayback Machine will have it.

### Check before you commit

```bash
./scripts/check-pins.py            # fails if a pin was dropped or rewritten
```

It compares the working tree against `HEAD` and reports any SHA, hash or URL that
was **removed or changed in place** rather than appended.

## Archived artifacts: three files, one artifact

When an artifact is moved into `archive/`, its original path does **not** go empty. Three
things sit together, and all three are committed:

| Path                     | What it is                                                                 |
| ------------------------ | -------------------------------------------------------------------------- |
| `foo.step`               | **symlink** into `archive/`, so the file still resolves in place           |
| `foo.step.ARCHIVED.md`   | **placeholder** — the required record: hash, size, sourcing, recovery URLs |
| `foo.step.ARCHIVED.link` | symlink to `foo.step`, for a predictable naming scheme                     |

The symlink target is always relative and always routes through this repo's **own**
`archive/` symlink — `../../../archive/devices/foo/bar.step`, never `../../repo-archive/…`
directly. That leaves a single indirection point: if the archive moves, the top-level
`archive` link is the only thing that changes and every artifact link follows it.

Run `./scripts/init.sh --link-archived` to create or refresh them. `archive_artifact.py`
creates them itself when it archives something, so this is only needed to repair a tree.

**Git's own control files are never linked** — `.gitignore`, `.gitattributes`, `.gitmodules`.
Git reads those as configuration rather than content, so a symlinked one makes it print
`Too many levels of symbolic links` on every command, and would in principle let a vendored
upstream's ignore rules take effect here. They stay covered by their directory's record.

### The placeholder is mandatory

**Every archived artifact must have a `*.ARCHIVED.md`.** No exceptions — it is what a reader
without the archive sees, and the only thing standing between a removed file and a lost one.
The symlinks are convenience; the placeholder is the contract.

Each placeholder must carry, or explicitly point at, the following:

- **Two or more independent re-acquisition URLs.** One host disappearing should not strand the
  artifact. If only one exists — or genuinely none — the placeholder says so in as many words
  rather than leaving a silent gap that reads like an oversight.
- **Sourcing detail**: version, tag, release, author, publication date, licence, how hard it was
  to obtain, and any access quirks. Whatever is known. Nothing is not an option; _unknown,
  recorded as unknown_ is.

### Detail may live elsewhere, but must be findable

Bulk archiving often cannot establish per-file provenance, and repeating the same twenty lines
across forty placeholders is worse than not repeating it. So the detail may live in:

- a **directory-level record** — `README.md` or an `ARCHIVED.md` in the containing or parent
  directory, prose or structured, describing the set as a whole;
- the **acquisition manifest** for that device, which is the machine-readable form.

When it does, the placeholder must **name where it lives** (`documented_in`). The rule is not
"every placeholder repeats everything" — it is _no fact is absent without a pointer to it_. A
placeholder that silently omits sourcing is a defect; one that says "see
`../ACQUISITION.md`" is correct.

The **acquisition manifest is a required part of research**, not an optional extra. It is the
backstop that keeps a bulk operation from quietly producing forty under-documented files.

### Write the prose, not just the fields

Hashes and URLs make an artifact _recoverable_; they do not make it _understandable_. A
directory-level `README.md` or `ARCHIVED-<TOPIC>.md` is the right place for the things that
have no field to live in, and it is actively encouraged to write it at length:

- **What** was archived, in plain terms — "the vendor demo bundle, all seventeen ESP-IDF
  example projects and their vendored components".
- **Why** it went out — size, redundancy, a vendored copy of an upstream library, a duplicate
  of something already held, or material that turned out to be the wrong part.
- **Why it is safe to have moved it** — reproducible from a named upstream at a named commit,
  regenerable by a documented command, or simply held elsewhere. If it is _not_ reproducible,
  say that too; that artifact is the one to guard.
- **What was learned from it** before it was moved, so the reasoning survives even if the file
  never comes back.
- **How hard it was to obtain** — dead vendor links, a login wall, a UA-blocked CDN, a forum
  attachment that exists in one place. This is often the most valuable line in the file.

A set record covering forty files well is worth more than forty thin placeholders. Prefer it
when the material moved as a set, and have the placeholders point at it.

### Check your work

Two tools, both safe to re-run:

```bash
python3 tools/audit_archive.py     # markers, and records short of two independent sources
python3 tools/link_archived.py     # dry run; --apply creates the symlinks
```

`audit_archive.py` reports two different failures. It exits non-zero when something in the
archive is mentioned **nowhere** in the repo, which is the one that actually loses things. It
also lists records carrying fewer than two URLs, and records whose URLs all point at a **single
host** — five links to one vendor CDN are one outage from useless, so that is tracked separately.
Neither is a hard gate: two sources is the rule _where it is possible_, and where it is not, the
record should say so plainly instead of leaving a silent gap.

Run it after any bulk archive operation. Nothing runs it automatically.

### Patched or derived artifacts

An artifact that is _upstream at some commit, plus changes_ is meaningless without its base.
Record a `base` block — repository, commit, tag, the patches applied in order, and the sibling
artifacts sharing that base — and it is rendered into **every** placeholder derived from it.

State it on each file rather than once in a README. Placeholders get read one at a time, by
someone who found only that file, and "this is a two-line patch over `abc123`" is exactly the
fact that makes the difference between recoverable and not.

## Git conventions

### Commit from inside the symlinks

`archive/` and `scratch/` are symlinks into a **different repository** (`../repo-archive`).
Git will not cross a symlink boundary, so from this repo:

```
$ git add archive/devices/foo/bar.step
fatal: pathspec 'archive/...' is beyond a symbolic link
```

Writing through the link works fine — it is only `git` that refuses. To commit archived or
scratch material, `cd` into the link (or use `git -C`) so you are inside the archive repo:

```bash
cd archive && git add -A && git commit -m "..."      # or: git -C archive add -A
```

**Both links land in the same repository**, so you do not need to do it twice:

| From `archive/` or `scratch/` | Stages                                                         |
| ----------------------------- | -------------------------------------------------------------- |
| `git add -A`                  | **the whole archive repo — both tiers.** This is what you want |
| `git add .`                   | only the directory you are standing in                         |
| `git add -A :/`               | explicit whole-repo, same as `-A`                              |

So one `cd archive && git add -A && git commit` covers scratch material too.

### Commit freely inside `archive/` and `scratch/`

These are working stores, not a curated tree. **Stage and commit everything you see there**,
including half-finished downloads, undecided material and obvious temporaries. An uncommitted
artifact is the one that gets lost; a scruffy commit is not a problem.

The same applies here in `hardware-doc`: staging and committing all files you can see is
fine and expected.

### Don't worry about other agents' files

These checkouts are shared, but this needs no ceremony: **`git add -A` and commit.** It
respects `.gitignore`, and sweeping up another session's in-progress files is harmless — a
scruffy commit is not a problem, and an uncommitted artifact is the one that gets lost.

What _is_ worth avoiding:

- **Don't `reset`, `stash`, `checkout --`, or `clean`** — those discard work irrecoverably.
  Committing someone else's file is fine; deleting it is not.
- **Don't stage deletions in `archive/`** unless they are renames. The archive is the last copy
  of things; a rename is fine, an outright removal usually isn't. In `scratch/`, don't care.

That's the whole rule. Add everything, commit, don't delete.

### Other conventions

- Do not amend or push **in this repository** unless asked.
- Never stage a deletion as part of an archive operation: stage the file's content, then
  move it. With the artifact symlinks in place the original path stays populated anyway, so
  an archive operation should show up as _added symlink + added placeholder_, not a delete.
- Filenames contain spaces (vendor EDA exports). Use `-z`/NUL-delimited git plumbing when
  scripting over `git status`.
