# Translation Data Contract

Version 1 defines a lightweight reference contract rather than forcing replacement of working PO, TSV, or game-specific formats. Any project adapter may use an alternative representation as long as these semantics and validation invariants are preserved.

## 1. Reference JSON Schema

The fields below describe the baseline reference schema. Actual catalogs and validators for this project remain defined in [TRANSLATING.md](../TRANSLATING.md); map equivalent fields rather than renaming existing IDs or converting catalogs solely to match this table. Encoding is UTF-8 JSON with duplicate object keys rejected as errors. IDs are opaque strings (including leading zeros).

### Root Fields

| Root field | Meaning |
| --- | --- |
| `schema_version` | Integer `1`; incremented on incompatible changes |
| `locale` | Explicit hyphenated target locale (2–8 ASCII letters plus optional 1–8 alphanumeric subtags; no underscores or whitespace) |
| `source_revision` | Non-empty source extraction or build reference |
| `strings` | Array of entries with unique IDs within the catalog |

### Entry Fields

| Entry field | Meaning |
| --- | --- |
| `id` | Stable opaque string (resource-qualified if needed) |
| `resource` | Source resource/locator, never an unstable row number alone |
| `context` | Screen, speaker/scene, and usage notes (may start empty, completed before approving ambiguous entries) |
| `text_role` | `story`, `dialogue`, `other`, or `unknown` |
| `source` | Exact decoded source text |
| `source_sha256` | SHA-256 of exact UTF-8 source bytes without trimming or normalization |
| `target` | Translated string, or JSON `null` only for untranslated entries |
| `disposition` | `translated`, `intentional_empty`, `keep_source`, or `untranslated` |
| `review` | `draft`, `needs_review`, `reviewed`, or `in_game_verified` |
| `review_source_sha256` | Reviewed source fingerprint (`null` before review) |
| `reason` | Explanation for empty, keep-source, or uncertain decisions |

Project extensions must be versioned and documented in the adapter rather than silently dropping unknown fields.

## 2. Disposition and Review Invariants

- `untranslated`: `target` is `null`; `review` is `draft` or `needs_review`.
- `translated`: `target` is non-empty and not whitespace-only (an unchanged target normally uses `keep_source`).
- `intentional_empty`: `target` is `""` and `reason` is non-empty, with confirmed runtime behavior.
- `keep_source`: `target` equals `source` exactly and `reason` is non-empty.
- `reviewed` / `in_game_verified`: `review_source_sha256` matches the current `source_sha256`; `in_game_verified` additionally requires an external G3 evidence record.
- **Release readiness**: every included entry in a non-empty release catalog must have a reviewed disposition and a known `text_role` (report unused modules as `not_applicable`). Never equate a copied source string, missing record, `null`, and an intentionally empty string.

## 3. Stable IDs and Re-extraction

- Prefer namespaced engine resource IDs; when a game lacks native IDs, maintain an explicit stable mapping documenting how moves and duplicates are handled. Never derive identity solely from translation text, source text, or row index.
- Merge on stable ID, then compare `source_sha256`, context, speaker, token grammar, and layout constraints. On changes, keep existing translations as drafts, set `needs_review`, and retain the prior review fingerprint for history.
- Editing a target or changing the applicable language policy resets affected review and runtime evidence.
- New IDs start `untranslated`; removed IDs move to retired history rather than being silently reassigned. Preserve duplicates with distinct meanings and document intentional linked groups. Extraction timestamps serve as provenance, never as a substitute for content hashes.

## 4. Serialization and Game Adapters

- Document quoting, embedded tabs/newlines, BOM, line endings, and spreadsheet round-tripping if CSV/TSV is used.
- Keep source catalog encoding separate from runtime game encoding; conversion must be strict and never silently substitute `?` or drop characters.
- Adapters define byte/code-unit/glyph/pixel limits, terminator inclusion, markup grammar, escapes, and placeholder order, validating syntax against the actual grammar while preserving literal whitespace unless proven non-semantic.
- Represent plural/gender/select forms and linked resources as explicit extensions rather than flattening into one ambiguous string. Track cross-catalog namespaces in the project validator.

## 5. Language Policies

Generic tooling dispatches language policies outside engine logic. The reference policy applies [locales/zh-CN/STYLE.md](../locales/zh-CN/STYLE.md) to `zh` and hyphenated `zh-*` locales (case-insensitive, e.g., `zh-CN`, `zh-TW`, `zh-HK`, `zh-Hans-CN`).

- `text_role` follows semantic content rather than filename (e.g., subtitles can be dialogue, narration, or system messages).
- For markup/control-code strings, adapters must extract verified visible-text spans before punctuation checks; detected markup, ambiguous ASCII trailing dots, or unbalanced quotes produce `zh_style_review` findings for human/adapter resolution.
- Split mixed narrative/UI strings into role-specific spans rather than marking an entire mixed resource as `story`. Separate independent newline-delimited messages into distinct spans while keeping visual line wraps within the same sentence.
