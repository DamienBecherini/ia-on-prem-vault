# Vault Editorial Basics

- This repo is an Obsidian/Starlight content vault for IA on-premise documentation.
- **French-first generation:** new or substantially rewritten public notes are written in French at vault root paths; English under `en/` only on explicit translation tasks (see `language-policy.md`).
- Code and repo tooling stay in English.
- For generation or major rewrites, prefer the `vault-generate-content` skill.
- For targeted updates to stale or outdated content (specific claims, benchmarks, links), prefer the `vault-refresh-outdated-content` skill over a full rewrite.
- For EN translation of validated FR pages, prefer the `vault-translate-content` skill.
- For audits, source checks, or factual review, prefer the `vault-verify-content` skill.
- Lexicon structure is mandatory only for `00-lexique/` entries; chapter articles keep a flexible topic-driven structure.
- For chapter generation, track lexicon follow-up: existing terms to link, new entries to create, and linked entries to verify/update.
- On every substantive FR edit, set or update `last_modified: YYYY-MM-DD` in frontmatter (today's date). This feeds `npm run audit:i18n` for EN translation backlog.
- Never invent sources. Performance claims must be cited with relevant context or written as cautious order-of-magnitude statements.
- A table of measured speeds or prices gives the date its figures were read (« relevé le 2026-12-15 »), in the sentence that introduces it, in its header or in the row, and each figure has its source note. The « Vérifié » badge (`last_verified`) dates the page, not the table: an unsourced table stayed under it for two months. Change the date only when the figures were read again at the source. Fixed specifications (PCIe, NVLink, HBM generations) need a source, not a date.
- Use Obsidian wikilinks for internal references and footnotes for external sources. Inside a Markdown table, write the alias separator as `\|` (`[[path\|label]]`): a bare `|` ends the cell and breaks the link (`npm test` fails on it).
- Write the address of a source once, between angle brackets: `<https://example.org/page>`, never `[https://example.org/page](https://example.org/page)`. Obsidian and the site show the same link for both, and the short form halves the weight of the address (the notes are a fifth of the guide). Markdown pages only: in an `.mdx` file (`index.mdx`), `<…>` is read as a tag, so keep `[text](url)` there.
- A footnote carries the source of what its sentence says today. When a newer release or announcement replaces the fact, its source replaces the older one in the note: no list of successive versions (measured on 2026-12-11: 87 notes cite three sources or more and weigh 56 KB). Applies to notes written or touched from now on, not as a rewriting campaign.
- The parenthesis of a footnote is the proof, not a summary: the exact words of the source or the precise place (section, release, pull request, article of law), with its date. It does not say again what the sentence already says.
- If the user explicitly asks not to use project skills or workflows, respect that request while keeping factuality and source constraints.

## Tool sheets (`solutions/`): what the reader needs to judge the tool

A sheet gives the reader what they need to judge the tool, about 6 to 8 KB: strengths, limits and risks, sovereignty and privacy are kept; stars, current version, release pace, installation steps and configuration blocks stay in the tool's own documentation (template decided on 2026-12-13, after a shorter one dropped the strengths; the Goose sheet is the model). In this order:

1. `> [!tip] En bref` (three-storey rule below).
2. `> [!warning] Verdict : …`: when to choose the tool, and on what conditions (minimum version included), in two or three sentences.
3. `## ✅ Points forts`: what the tool does well for an on-premise reader, one bold lead per bullet.
4. `## ⚠️ Limites et risques`: one bullet per limit or trap, including what the tool does without asking, with the name of the setting that closes it (« À régler : … »). No configuration block: the reader's own AI writes it from the name of the setting, and the syntax ages. Last bullet: `**Avis de sécurité.**`, what is still open and the minimum version; the fixed ones in one sentence, their identifiers in the note.
5. `## 🔒 Souveraineté et confidentialité`: bullets **Données**, **Modèle** (which local servers), **Télémétrie** (or **Journaux**), then **Mises à jour**, **Recherche web**, **Mémoire** when they apply, and **Hors ligne**. Everything that leaves the machine by default goes here, with its setting.
6. `## 🔗 Voir aussi` on one line, without the pages already in `prerequisites`.

The `title` is the name of the tool followed by what it is, in the language of the page (« Goose : agent ouvert pour modèles locaux », « Goose: open agent for local models »), and `sidebar.label` keeps the name alone for the menu. Outside the lexicon, a French page and its English mirror never share the same title: a search engine shows both.

A rule that holds for every tool of a comparison is written once, in the comparison page.

## Lisibilité : lecture à trois étages

Every public page must work for two readers who land on it straight from a search engine: (A) a non-technical SME manager and (B) a developer new to local AI. Do not re-explain everything on every page; layer it instead.

1. **« En bref » for reader A.** Every chapter article opens with a `> [!tip] En bref` callout of 3–4 short sentences with no jargon at all: no acronyms, no product codes, no units the reader cannot picture. Say what the topic is, why it matters to the reader, and which decision it informs. Use a number only if it is already sourced on the page.
2. **`prerequisites` for reader B.** Add the optional frontmatter field `prerequisites` (2–3 vault paths, see `docs/frontmatter-schema.md`) listing what to read first. The engine renders it as a « 📚 Pour bien lire cette page » box.
3. **Expert body, explained at first use.** The body stays expert, but every technical term or acronym is linked to the lexicon at its **first** occurrence (`[[00-lexique/slug|label]]`, shown as a tooltip by the engine) or explained in a few plain words right there (a short parenthesis or « c'est-à-dire »). Create a lexicon entry for a recurring term that has none; explain one-off terms inline.

Measure with the readability audit (`scripts/audit-readability.mjs` and `.agents/vault-maintenance/readability/rubric.md`) when available.
