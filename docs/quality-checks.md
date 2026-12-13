---
title: "Quality Checks"
description: "Automated vault quality checks — deterministic CI scripts, local usage, and what stays agent-driven."
last_modified: "2026-11-09"
---

# Quality Checks — IA On-Premise Vault

This document describes the **deterministic** quality checks that run on every PR. They validate structure, links, and build safety **without launching an LLM agent**.

For editorial verification (sources, factual accuracy, translation quality), use the agent skills documented under `.agents/skills/` — especially `vault-verify-content`.

---

## Architecture

```mermaid
flowchart LR
  PR[PR on ia-on-prem-vault] --> VA[vault-audits job]
  PR --> LA[link-audit job]
  VA --> T1[frontmatter]
  VA --> T2[mermaid]
  VA --> T3[agent-leaks]
  VA --> T5[table-wikilinks]
  VA --> T7[footnotes]
  VA --> T6[version-floors]
  VA --> T4[i18n strict]
  VA --> T8[watchlist quotes]
  LA --> ENG[starlight-obsidian-engine]
  ENG --> LINKS[audit:links]
  ENG --> RENDER[built pages: no raw wikilink]
```

| Layer | Runs where | Needs agent? |
| :-- | :-- | :-- |
| Vault audits | `ia-on-prem-vault` CI + `npm test` | No |
| Link audit | Engine checkout in CI + `npm run audit:links` | No |
| Build smoke (engine) | `starlight-obsidian-engine` CI | No |
| Factual verification | `vault-verify-content` skill (on demand) | Yes |

---

## Quick start (local)

From the vault root:

```bash
npm test                  # full vault audit suite (CI gate)
npm run audit:frontmatter # title, description, last_modified
npm run audit:mermaid     # lightweight Mermaid syntax checks
npm run audit:agent-leaks # agent-only headings in FR notes
npm run audit:table-wikilinks # wikilink aliases that would break a table
npm run audit:footnotes   # footnotes never called, called without a definition, defined twice
npm run audit:version-floors  # version-floors.json matches the minimums in the guide
npm run audit:i18n:strict # FR/EN parity via last_modified
npm run audit:watchlist-quotes # watchlist rows quote their pages as they read today (strict in npm test)
npm run audit:ascii       # ASCII diagram warnings (non-blocking)
npm run audit:ascii:strict
npm run audit:readability # readability, deterministic part /40 (warn-only)
npm run audit:links       # delegates to engine (requires ENGINE_PATH)
```

`npm run audit:links` reads `ENGINE_PATH` from `.env` (see `.env.example`) and runs the engine link audit against this vault.

---

## CI workflow

File: `.github/workflows/ci.yml`

### Job 1 — `vault-audits`

Runs `npm test` on every push/PR to `main`. No npm dependencies required in the vault repo (plain Node.js scripts).

### Job 2 — `link-audit`

Checks out `starlight-obsidian-engine` alongside the vault, installs engine dependencies, then runs:

```bash
VAULT_PATH=<vault-checkout> FORCE_VAULT_PATH=1 npm run audit:links
```

Unresolved wiki-links are suppressed when listed in `.agents/vault-maintenance/link-audit-allowlist.md`.

The job then builds the site without the search index and runs `audit-rendered-wikilinks.mjs` on the output. Last, it fails if the build changed `00-lexique/lexicon-index.md` or its EN mirror: both are generated from the lexicon frontmatter and must be committed up to date (`npm run lexicon:index` from the engine repo). A change to the engine's index format also trips this check, until the indexes are regenerated.

### Branch protection (`main`)

Since 2026-10-09 a GitHub ruleset named **Protection de main** enforces, with no bypass actor:

| Rule | Effect |
| :-- | :-- |
| deletion | `main` cannot be deleted |
| non_fast_forward | no force-push to `main` |
| pull_request | every change reaches `main` through a PR (0 approvals required, squash or merge) |
| required_status_checks | `Vault quality checks` and `Internal link audit (engine)` must pass on the PR head |

`audit:sources` is deliberately **not** a required check: it depends on third-party hosts and must stay warn-only.

---

## Audit reference

### `audit:frontmatter`

**Scope:** all published `.md` notes (FR + `en/`).

**Required fields:**

| Field | Rule |
| :-- | :-- |
| `title` | present, non-empty |
| `description` | present, non-empty |
| `last_modified` | `YYYY-MM-DD` |

See also [frontmatter-schema.md](./frontmatter-schema.md).

**Exit code:** `1` on any violation.

---

### `audit:mermaid`

**Scope:** all published `.md` notes.

Extracts every ` ```mermaid ` block and validates:

- non-empty body
- recognized diagram type on the first non-comment line
- balanced `[]`, `()`, `{}`

This is a **syntax smoke check**, not a visual render test. Full Mermaid rendering is covered indirectly when the engine builds the site.

**Exit code:** `1` on any invalid block.

---

### `audit:rendered-wikilinks`

Fails when the visible text of a built page contains `[[`, outside code. It needs a build, so it runs in the CI
`link-audit` job and not in `npm test`. Locally: `npm run audit:rendered-wikilinks -- <built-site-directory>`.

### `audit:table-wikilinks`

Fails when a table row holds a wikilink written `[[path|label]]`: the pipe ends the cell and the link shows as raw
text. Inside a table, write `[[path\|label]]`, which Obsidian and the site both accept. Code blocks are ignored.

### `audit:footnotes`

Fails when a page (FR or EN) defines a footnote no sentence calls, calls a footnote it does not define, or defines
one twice. A call inside a code block or inline code does not count: Markdown shows it as text, so cite the source in
the sentence before or after the block. Added on 2026-11-25, after a compaction left two notes of the security page
with nothing calling them; `vault-watch-agent` removes a note with its last citation since then.

### `audit:version-floors`

Fails when `.agents/vault-maintenance/version-floors.json` disagrees with the minimum versions the guide states: the "Planchers de version" callout of `06-mise-en-oeuvre/local-inference-security.md`, and the tool's own page for Jan. A new floor needs a mapping in the script. `--write` aligns the file on the pages; `vault-watch-agent` runs it when it applies corrections.

### `audit:agent-leaks`

**Scope:** FR published notes only.

Fails if any of these headings appear in prose (outside fenced code):

- `Lexique - actions`
- `Nouvelles fiches à créer` / `Nouvelles fiches a creer`
- `Fiches à vérifier` / `Fiches a verifier`

**Exit code:** `1` on detection.

---

### `audit:i18n` / `audit:i18n:strict`

**Scope:** FR tree (excludes `en/` walk root).

| Mode | Threshold | Exit `1` when |
| :-- | :-- | :-- |
| `audit:i18n` | 7 days stale | missing EN mirror |
| `audit:i18n:strict` | 0 days | missing EN **or** FR `last_modified` > EN |

Included in `npm test` via strict mode.

---

### `audit:ascii` / `audit:ascii:strict`

**Scope:** all published `.md` notes.

Detects box-drawing characters (`┌`, `│`, `└`, etc.) outside fenced code blocks. Intentional ASCII (OTEL traces, Tailscale mini-diagram) is listed in `.agents/vault-maintenance/ascii-diagram-allowlist.md`.

| Mode | Behaviour |
| :-- | :-- |
| `audit:ascii` | warn-only, exit `0` |
| `audit:ascii:strict` | exit `1` on non-allowlisted findings |

Not part of `npm test` by default (legacy ASCII still present on a few pages).

---

### `audit:sources` / `audit:sources:offline` / `audit:sources:report`

**Scope:** FR published notes by default (`--locale=all` adds `en/`). Fenced and inline code are ignored, so `localhost` examples never count as sources.

Extracts every external URL, deduplicates it, records the citing pages, classifies the host by evidence tier from `.agents/vault-maintenance/source-tiers.md`, and (unless `--no-fetch`) probes it over HTTP (HEAD, then GET).

| Status | Meaning |
| :-- | :-- |
| `ok` | 2xx at the cited URL |
| `redirected` | 2xx after a redirect to a different URL (check the target still says the same thing) |
| `blocked` | 401 / 403 / 429 — bot protection, not proof of a dead link; verify manually |
| `dead` | other 4xx |
| `server-error`, `network-error`, `timeout` | unreachable during the run |

| Mode | Behaviour |
| :-- | :-- |
| `audit:sources` | probe, Markdown report on stdout, exit `0` |
| `audit:sources:offline` | inventory + tiers only, no network |
| `audit:sources:report` | probe, write `.agents/vault-maintenance/reports/sources-latest.md` + `.json` |
| `--strict` | exit `1` when any URL is dead / erroring |

Not part of `npm test` (network-dependent). Intended for the refresh workflow (`vault-refresh-outdated-content`, phase 0) and for a scheduled weekly CI job in warn-only mode.

---

### `audit:freshness` / `audit:freshness:due` / `audit:freshness:strict`

**Scope:** FR published notes (EN mirrors follow their FR page), excluding `00-index.md`, the glossary hub and the generated lexicon index.

Assigns each page a volatility class — from its `freshness:` frontmatter field when present (`volatile`, `evolving` or `stable`), otherwise from the folder rules in `.agents/vault-maintenance/freshness-watchlist.md` — and compares `last_verified` + cadence (90 / 180 / 365 days) with today (or `--as-of=YYYY-MM-DD`).

| Status | Meaning |
| :-- | :-- |
| `never-verified` | no valid `last_verified` |
| `overdue` | due date passed |
| `due-soon` | due within 30 days |
| `ok` | up to date |

Each row also shows the June 2026 baseline flag (bulk-stamped dates, see `frontmatter-schema.md`) and, from the watchlist, the number of open claims (not `current`) and of claims flagged "à revérifier". Two extra sections list the individual watchlist claims whose **Recheck by** date has passed or falls within 14 days.

| Mode | Behaviour |
| :-- | :-- |
| `audit:freshness` | full Markdown report, exit `0` |
| `audit:freshness:due` | only never-verified / overdue / due-soon pages |
| `audit:freshness:strict` | exit `1` when a page is overdue or never verified |
| `--json=path` | also write a JSON report |

Not part of `npm test`: the result depends on the calendar, not on the PR. It runs weekly in `.github/workflows/freshness.yml` (warn-only, with `audit:sources`) and is phase 0 of `vault-refresh-outdated-content`.

---

### `audit:watchlist-quotes`

**Scope:** the rows of `.agents/vault-maintenance/watchlist/*.md`.

Lists the rows whose quoted claim is no longer in their page: the page was corrected, trimmed or reworded and the row was not. Such a row sends the old wording to every re-check of the due claims (on 2026-11-26, four claims were reported as outdated when their pages were already current) and no longer lets `grep` find its sentence. The quote is each « … » passage of the Claim cell at the outer level (the page's own guillemets kept inside, the cell's words between two passages left out), cut at every « … »; each fragment of 12 characters or more must be in the page. Page and quote are compared as a reader reads them: without emphasis, code marks, link targets, footnote calls, blockquote marks or escaped pipes, inline math as text (`$\sim 273 \text{ Go/s}$` reads `~273 Go/s`), a command continued with `\` on one line, spaces folded.

| Mode | Behaviour |
| :-- | :-- |
| `audit:watchlist-quotes` | Markdown report, exit `0` |
| `npm test` | runs it with `--strict` |
| `--json=path` | also write a JSON report (row, page, claim, value, missing fragments, « Recheck by »), for vault-watch-agent |
| `--strict` | exit `1` when a row drifts |
| `--write=path` | rewrite the rows a JSON file names (`{"updates": [{file, line, claim, new_claim?, new_value?, note?, remove?}]}`): the new quote and value, a note appended, or the row removed when its sentence is gone. **Checked**, **Status** and **Recheck by** are left as they are. A row that no longer holds `claim` is refused (exit `1`). vault-watch-agent calls it after its edits, for the rows they made drift |

In `npm test` (strict) since 2026-11-27, once the 157 rows that drifted were requoted (145) or removed (12, their sentence gone from the page's text). A page edit that changes a quoted sentence fails the check until its row follows: quote the page as it reads today, or remove the row when its sentence is gone; **Checked** and **Status** move only after a web check (`freshness-watchlist.md`). vault-watch-agent (1.9.0 and later) does it for its own corrections.

---

### `audit:readability`

**Scope:** FR published notes (no `en/`, no README / CLAUDE, no generated lexicon index).

Deterministic part (**40 points**) of a readability score out of 100, computed for two reader profiles from the same measurements: **A** « dirigeant de PME non technique » and **B** « développeur qui découvre l'IA locale ». The other 60 points are judged by an agent with `.agents/vault-maintenance/readability/rubric.md`. Pages are judged for direct arrival (reader coming from a search engine): only the page's text and its own links count. Scores are agent-only data and never go into public pages; see `.agents/vault-maintenance/readability/README.md`.

Before measuring, the script strips frontmatter, fenced code (Mermaid included), `$$` math, footnote definitions and references, "Sources / Références" sections, HTML, images, emoji, inline code and inline math; links are replaced by their visible text, with their spans kept.

| Sub-score | Measure | Formula (0..1) | A | B |
| :-- | :-- | :-- | --: | --: |
| U | distinct technical terms whose first occurrence is not explained: lexicon titles and aliases of `00-lexique/` entries tagged `lexique`, and acronyms (`[A-Z][A-Z0-9]+[a-z]?`, minus an allowlist: IA, PME, UE, RGPD, brand names…) | `1 / (1 + u / 5)`; for B, common developer terms (API, GPU, JSON…) weigh 0 | 16 | 12 |
| S | sentence length (prose, lists, callouts; fragments under 3 words ignored) | `0.5 × lin(mean, 18 → 1, 30 → 0) + 0.5 × lin(share > 30 words, 5 % → 1, 30 % → 0)` | 8 | 6 |
| P | paragraphs or list items over 120 words | `1 − min(1, n / 4)` | 4 | 6 |
| I | introduction: words before the first H2 (lexicon entry: its short definition) | 0 under 15, linear to 1 at 40, 1 up to 250, 0.7 above (lexicon: `lin(words, 4 → 0, 10 → 1)`) | 6 | 6 |
| T | tables, `$$` formulas and Mermaid diagrams introduced by a sentence (previous non-blank line is prose of 3+ words) | `1 − not introduced / total` (1 if none) | 3 | 5 |
| L | distinct lexicon entries linked per 1 000 words | `min(1, links per 1 000 words / 3)` | 3 | 5 |

A term counts as **explained** when its first occurrence (headings count only if they explain it) is inside a wikilink or Markdown link; follows a link to the same lexicon entry (for an acronym: to an entry whose title or alias contains it); is followed right away by a parenthesis or by « est un / une / le / la / des », « est fait pour », « sert à »; is the whole content of a short parenthesis after a gloss, or follows « appelé / nommé / baptisé »; or is followed in the same sentence, within 12 words, by « : », « c'est », « soit », « c'est-à-dire », « désigne », « signifie » or « autrement dit ». On a lexicon entry, the entry's own term is never counted.

Output: `.agents/vault-maintenance/readability/deterministic.json` (per page: type, primary profile, metrics, unexplained terms with occurrences and context, long paragraphs, blocks not introduced, sub-scores, score /40 for A and B) and a Markdown summary on stdout (means, pages under 24/40, worst pages per profile).

| Flag | Effect |
| :-- | :-- |
| `--paths=a.md,b.md` | score only these pages (paths relative to the vault root) |
| `--json=<path>` | write the JSON elsewhere |
| `--top=N` | rows in the worst-pages tables (default 15) |

Final score = deterministic (/40) + judged (/60); alert below **60/100** on the page's primary profile (lexicon entries: 50 on both). With the script alone, under 24/40 is an early warning. Exit code is always `0`: warn-only, not part of `npm test`.

---

### The weekly watch (`vault-watch collect`)

**Scope:** the sources of `.agents/vault-maintenance/feeds.json` — GitHub releases, tags and security advisories of the tools the vault covers, Hugging Face model listings of the main open-weight publishers, vendor and regulator RSS feeds, watched pages (price lists), and the Vision IA YouTube channel as tier C signal.

The collector is [vault-watch-agent](https://github.com/DamienBecherini/vault-watch-agent)'s (`pipx install git+https://github.com/DamienBecherini/vault-watch-agent@v1.10.0`; until November 2026 the vault had its own, `scripts/watch-feeds.mjs`, which gave the same list). It lists every item published in the last N days (default 8, `--days`, `--since`, `--only <domains>`, `--json`). Deterministic: no LLM. `GITHUB_TOKEN` / `GH_TOKEN` is needed for advisories (the token of `gh` is used when it is signed in). The format of the sources and of the watch: `docs/collect.md` and `docs/watch-format.md` of the agent.

**Pre-triage** (rules only, `--no-triage` to disable) marks each item `keep` or `drop` with a reason, so the agent reads about 30 items instead of 140:

| Rule | Drops |
| :-- | :-- |
| Releases | pre-releases (rc, beta, dev, nightly, proto-…); releases below the feed's `minLevel` (default `minor`, so patch releases go; `major` for chatty projects); `collapse` feeds (build per commit). A release whose notes mention a security fix is kept anyway |
| Advisories | low severity; advisories whose vulnerable range excludes, or whose lowest patched version is at or below, the floor in `.agents/vault-maintenance/version-floors.json`; backported advisories (one entry per release line) already fixed at the floor on its own line |
| Hugging Face | quant-suffixed repos (GGUF, AWQ, FP8, MLX…), third-party quantizations, adapters; third-party fine-tunes and merges in discovery |
| Seen | any URL already listed in `watch-seen.md` |
| Watched pages | nothing: a page that no longer says what it said is always kept, with what is gone and what is new |
| Keywords | `keywords` match at the start of a word (`IA` no longer matches `Debian`); `exclude` is a regex on the title |

Kept items split into **core** (need a primary-source check) and **leads** (discovery and tier C signals, skimmed only). High / Critical advisories not covered by a floor are flagged `urgent`. The JSON caches release notes and advisory texts (`notes`, 4 000 characters max) for kept items, so the agent does not refetch them.

`.github/workflows/watch.yml` runs every Monday at 06:30 UTC (warn-only). On even ISO weeks it opens a GitHub issue labelled `veille` over a 15-day window; on odd weeks it opens one only when an advisory is `urgent` (labels `veille`, `urgent`). A manual run always opens an issue. The run artifact `weekly-watch` holds `watch.md` and `watch.json`. The `vault-watch` skill turns the issue into verified events, an impact map and a PR.

Keep `version-floors.json` in step with the "Planchers de version" callout of `06-mise-en-oeuvre/local-inference-security.md`, or the tool's own page when the callout does not list it: when a floor moves, update both in the same PR. Otherwise an advisory already handled comes back as `urgent` while the 15-day window still covers it (issue #69 repeated 8 advisories of #50). When the vault gives one minimum per release line, use the lowest.

---

### `audit:links` (engine)

Delegated to `starlight-obsidian-engine`. Validates Obsidian wiki-links and internal Markdown links resolve to published pages.

Allowlist: `.agents/vault-maintenance/link-audit-allowlist.md`.

---

## What stays agent-driven

These checks are **not** in CI because they require judgment, not binary rules:

| Task | Skill |
| :-- | :-- |
| Factual accuracy vs sources | `vault-verify-content` |
| Outdated hardware/benchmark refresh | `vault-refresh-outdated-content` |
| EN translation quality | `vault-translate-content` |
| Maintenance backlog report | `vault-maintenance-report` |

CI answers: *"Will this change break the site or editorial structure?"*  
Agents answer: *"Is this content still accurate and well written?"*

---

## Adding a new check

1. Create `scripts/audit-<name>.mjs` using helpers from `scripts/lib/vault-walk.mjs`.
2. Add an npm script in `package.json`.
3. If it should block PRs, append it to `scripts/run-audits.mjs`.
4. Document it in this file.
5. If the check needs suppressions, add an allowlist under `.agents/vault-maintenance/`.

---

## Implementation history

| Date | Change |
| :-- | :-- |
| 2026-06-10 | Initial vault CI: frontmatter, Mermaid, agent-leaks, i18n strict, link audit workflow |
| 2026-10-09 | `audit:sources` (URL inventory, HTTP probe, evidence tiers) for the refresh workflow; not in `npm test` |
| 2026-10-10 | `audit:freshness` (volatility classes, due pages, baseline flag, watchlist counters) and the weekly warn-only `freshness.yml` workflow |
| 2026-10-10 | Claim-level **Recheck by** column in the watchlist; `watch:feeds` and the weekly `watch.yml` workflow opening a `veille` issue; `vault-watch` skill |
| 2026-10-10 | Watch cost cut: deterministic pre-triage and `version-floors.json` in `watch:feeds`, cached release notes in the JSON, biweekly issue with an `urgent` label in between, one-page agent brief for `vault-watch` |
| 2026-10-11 | `audit:readability`: deterministic part (/40) of a two-profile readability score, with the judged rubric and a 6-page calibration under `.agents/vault-maintenance/readability/`; warn-only, not in `npm test` |
| 2026-11-09 | `watch:feeds` recognises backported fixes (one entry per release line) when checking a version floor; floors aligned with the vault for LiteLLM and Jan |
| 2026-11-09 | `audit:version-floors` in `npm test`: `version-floors.json` must match the minimums stated in the guide |
| 2026-11-10 | `link-audit` job fails when the committed lexicon indexes (FR, EN) are out of date |
| 2026-11-19 | The weekly watch is collected by vault-watch-agent (`vault-watch collect`, its reusable workflow): `scripts/watch-feeds.mjs` and `watch:feeds` retired after both gave the same watch on the 84 sources; first watched page (Lambda GPU prices) |
| 2026-11-27 | `audit:watchlist-quotes`: watchlist rows whose quote is no longer in their page, warn-only, with a JSON report for vault-watch-agent |
| 2026-11-27 | `audit:watchlist-quotes --write`: rewrites the rows vault-watch-agent names (quote, value, note, or the row removed) |
| 2026-11-27 | `audit:watchlist-quotes` in `npm test` (strict) after the 157 drifting rows were requoted or removed; quotes read passage by passage, inline math and continued commands read as text |
