# Translation Workflow Standard

Refer to [the data contract](DATA_CONTRACT.md) for catalog fields and lifecycle states, and [acceptance](ACCEPTANCE.md) for completion criteria. Locale-specific conventions live under `locales/<locale>/`; the included [Chinese style guide](../locales/zh-CN/STYLE.md) is a locale policy rather than generic engine behavior.

Active catalogs, terminology tables, and project-specific rules remain documented in [TRANSLATING.md](../TRANSLATING.md).

## Translator Workflow

1. Confirm the source revision and resource ID, and inspect scene, speaker, and UI context where available.
2. Classify `text_role` by content (`story`, `dialogue`, or `other`); leave uncertain entries as `unknown` pending review.
3. Follow the locale glossary and style guide while preserving characterization, intent, nuance, and register.
4. Translate display text only; preserve protected commands, placeholders, identifiers, and meaningful whitespace.
5. Assign an explicit disposition with rationale for deliberately empty or unchanged strings.
6. Run contract and game-adapter validation, resolving all errors and reviewing warnings.
7. Review translations against the current source and context, and record the source fingerprint.
8. Verify in-game presentation separately and link runtime evidence.

Machine-translated or automated drafts remain in `draft` status until reviewed. Unresolved meaning should be noted explicitly rather than inventing a speaker or interpretation. All included strings must be reviewed before claiming full-scope completion. Technical constraints should be solved through approved wording, layout, or engine fixes—never by dropping meaning, hiding text, or excluding entries purely to pass validation.

## Locale Package Structure

Keep translations, glossary, style rules, and locale configuration together, defining:

- terminology, name transliteration, character voice, and handling of honorifics or profanity;
- punctuation, quotation marks, numerals, spacing, units, and line-breaking conventions;
- required fonts, styling, runtime encoding adapters, fallback rules, and subtitle limits;
- handling of proper names, player-entered text, and intentionally retained originals.

Glossary entries should specify concept/context, preferred translation, disallowed variants, and decision source. Identical source terms with distinct meanings must stay separate, while verified mirrored strings should remain synchronized from a single source. Adding a new locale should primarily add data and configuration rather than rewriting generic tooling.

## Technical Review Checklist

- Token count, type, syntax, and permitted reordering conform to engine grammar.
- Escapes, tags, line breaks, and null terminators remain valid.
- Encoded length accounts for terminators, headers, and padding rules.
- Rendered font metrics satisfy layout limits (byte fit alone is insufficient).
- Required static, fallback, and dynamic glyphs meet [asset localization rules](ASSET_LOCALIZATION.md).
- UI strings, save identifiers, voice events, script keys, and network strings remain properly separated.
- Any source or context change invalidates prior review and affected runtime checks.

Text normalization must be an explicit project decision with a documented form and rationale; never normalize machine syntax blindly. Prefer natural wrapping when supported, reserving manual breaks for verified layout or timing constraints. Keep subtitle text and timing independently editable, and retain editable source artwork and comparison captures for localized images.

## Review Output

Record string IDs, source revision, reviewer, terminology/context decisions, and open questions. Report translation, review, and runtime verification coverage independently—a passing catalog lint does not constitute linguistic or in-game display approval.
