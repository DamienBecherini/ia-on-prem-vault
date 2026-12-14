---
title: "Frontmatter Schema"
description: "Standard frontmatter fields for all vault notes — editorial metadata, pricing validity, and verification chain."
last_modified: "2026-10-11"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: true
---

# Frontmatter Schema — IA On-Premise Vault

This document defines the standard frontmatter fields for all vault notes. Fields marked **required** must be present on all new pages. Fields marked **optional** should be added when the information is available, and are mandatory after a verification run.

---

## Standard Fields (Starlight / Obsidian)

These fields are managed by the publishing pipeline and must appear in every note:

```yaml
title: "Short descriptive title"
description: "One-sentence description for SEO and search previews."
sidebar:
  order: N   # integer; controls sidebar position within the section
```

---

## Editorial Metadata Fields

These fields track content freshness and the editorial verification chain.

```yaml
last_modified: YYYY-MM-DD      # optional — date of last substantive content change (git-tracked)
last_verified: YYYY-MM-DD      # optional — date of last human-approved verification run
verified_by: Fable 5.1        # optional — from site.config.json → editorial.defaultAgent
verified_hitl: true            # optional — only after explicit human sign-off; name and link come from site.config.json → editorial.hitl
```

### Single source of truth

HITL name, HITL URL, and default agent slug are defined in **`site.config.json`** under `editorial`, not hardcoded in skills or scripts. See `.agents/references/site-config-editorial.md`.

### Field rules

| Field | Who sets it | When |
| :-- | :-- | :-- |
| `last_modified` | Agent or author | On every substantive content edit |
| `last_verified` | `vault-verify-content` skill | After a verification run completes |
| `verified_by` | `vault-verify-content` skill | Same run — value read from `site.config.json → editorial.defaultAgent` (e.g. `Fable 5.1`) |
| `verified_hitl` | Agent (`vault-log-run`) or PR/plan approval | After explicit human sign-off on the verification result. Write `verified_hitl: true` (unquoted boolean, no `verified_hitl_url`) |

### Behaviour

- Fields are **optional on legacy pages**; they are added progressively as pages go through a verification cycle.
- Fields are **required on all new pages** created after 2026-06-05.
- `last_modified` should match the date of the last git commit that changed the file's content meaningfully (not just frontmatter updates).
- `last_verified` is independent from `last_modified`. A page can be verified without being modified (no content changes needed = content is still accurate).
- `verified_hitl` is set only after a human has reviewed and approved the verification findings. It must not be set by an agent autonomously.
- Write it as the unquoted boolean `verified_hitl: true`. The reviewer's name and link are taken from `site.config.json` → `editorial.hitl` (`name`, `url`) at build time, so they are not repeated in each page; a `verified_hitl_url` left next to `true` is ignored. The build stops on `true` when `editorial.hitl.name` is missing, and on `"true"` / `"false"` written in quotes.
- To name a reviewer **other than** `editorial.hitl`, use the older form: `verified_hitl: "Name"` plus an optional `verified_hitl_url: "https://…"`.
- No `verified_hitl`, `false` or a blank value means no human reviewer is shown, even when the page has `last_verified` (an agent check is not a human sign-off).

### Baseline dates (read this before trusting `last_verified`)

- Pages whose `last_verified` is **2026-06-05** (and a few at 2026-06-09 / 2026-06-10) received that value from a **bulk stamp** (`scripts/backfill-verified.mjs --write`, commit 9049818), not from a per-page verification. The human review behind it was a batch review of the June 2026 audit corrections. Treat these as a *baseline*, not as proof that every claim on the page was checked.
- Pages whose `last_verified` is **2026-10-09 or later** were audited claim by claim during the 2026-10 refresh run (`.agents/vault-maintenance/reports/refresh-2026-10-09.md`) and corrected in PRs #17, #20, #21 and the Minor PR that followed. Their claims are tracked in `.agents/vault-maintenance/watchlist/`.
- The baseline is overwritten progressively: each page gets its real date when a refresh run audits it. Since 2026-10-10 the backfill script refuses whole-vault writes unless `--all --baseline` is passed explicitly, and never writes `verified_hitl` without `--hitl-approved` (it then writes `verified_hitl: true` and removes any `verified_hitl_url`).

---

## Reading Prerequisites Field (optional)

Part of the « lecture à trois étages » readability rule (`.agents/rules/editorial-basics.md`). Lists what a reader should read first to understand the page.

```yaml
prerequisites:
  - "00-lexique/vram"
  - "01-fondations/memory-bandwidth"
  - "01-fondations/quantization-4bit-8bit"
```

| Rule | Detail |
| :-- | :-- |
| Optional | Add it to chapter articles whose body assumes prior notions. Lexicon entries and hubs usually do not need it. |
| Count | 2–3 entries. Pick pages that genuinely help, not every related page. |
| Format | Vault paths **without** the `.md` extension, quoted, in **FR form** (vault root path, never `en/...`). Every path must exist. |
| EN mirror | Lists **the same FR-form paths**. The engine resolves the English titles for the `en/` page. |
| Rendering | `starlight-obsidian-engine` renders it as a « 📚 Pour bien lire cette page » box. Engines that do not know the key ignore it. |

---

## Pricing Validity Field (TCO pages only)

Pages containing pricing tables carry an additional field:

```yaml
prices_valid_as_of: "YYYY-MM"  # month when prices were last cross-checked
```

A visible callout must accompany every pricing table in the article body:

```markdown
> [!warning] Prix et tarifs — validité
> Tarifs capturés en **YYYY-MM**. Les prix des API cloud varient fréquemment.
> Vérifiez les pages tarifaires officielles avant de construire un business case.
```

---

## Full Example (new page)

```yaml
---
title: "🧩 Mon Titre de Page"
description: "Courte description de la page pour les previews et le SEO."
sidebar:
  order: 3
last_modified: 2026-06-05
last_verified: 2026-06-05
verified_by: Fable 5.1
verified_hitl: true
---
```

---

## Starlight Engine Integration

The `starlight-obsidian-engine` repository reads these fields to render a **Verified Badge** component at the bottom of each page. Implementation tracked separately in that repository.

Fields consumed by the engine:

- `last_verified` → displayed as "Last verified: YYYY-MM-DD"
- `verified_hitl` → displayed as "Reviewed by: Name" (`true` → name and link from `site.config.json` → `editorial.hitl`)
- `verified_by` → displayed in the tooltip / expanded view
- `last_modified` → used to detect stale content (> 90 days without verification)
