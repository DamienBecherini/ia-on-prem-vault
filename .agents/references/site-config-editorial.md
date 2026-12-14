# Editorial config — site.config.json

Vault skills and scripts read HITL and agent defaults from **`site.config.json`** at the vault root (not hardcoded in skill files).

## JSON path

```json
{
  "editorial": {
    "hitl": {
      "name": "Damien BECHERINI",
      "url": "https://damien.becherini.fr"
    },
    "defaultAgent": "Sonnet 4.6"
  }
}
```

## Frontmatter mapping

| site.config.json | Frontmatter field |
| :-- | :-- |
| `editorial.hitl.name`, `editorial.hitl.url` | `verified_hitl: true` (read by the engine at build time; not copied into the page) |
| `editorial.defaultAgent` | `verified_by` |

`last_verified` is always the date of the verification run (today), not stored in site.config.

## Skill workflow

1. Read `site.config.json` at the vault root before writing verification frontmatter.
2. Extract `editorial.hitl` and `editorial.defaultAgent`.
3. After explicit HITL approval, write `verified_hitl: true` (unquoted boolean, no `verified_hitl_url`) in the page frontmatter. The engine takes the reviewer name and link from `editorial.hitl`. Never write it without human sign-off. A quoted `"true"` breaks the build.
4. Write `verified_by` from `editorial.defaultAgent`.

The older form `verified_hitl: "Name"` (+ optional `verified_hitl_url`) is only for a reviewer other than `editorial.hitl`.

Do not hardcode reviewer name or URL in skill instructions — change `site.config.json` instead.

## Scripts

Node scripts import `loadEditorialConfig()` from `scripts/lib/site-config.mjs`:

```js
import { loadEditorialConfig } from './lib/site-config.mjs';

const { hitl, defaultAgent } = loadEditorialConfig();
// hitl.name, hitl.url, defaultAgent
```
