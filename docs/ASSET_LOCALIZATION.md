# Fonts, Artwork, and Media Localization

These guidelines supplement the [data contract](DATA_CONTRACT.md) and [acceptance gates](ACCEPTANCE.md). Apply only the sections relevant to the target game.

## 1. Font and Dynamic-Character Coverage

Required glyph coverage is the union of:

- translated display text, verified control-code expansions, and formatted UI values;
- intentionally retained originals and all reachable fallback text;
- numerals, signs, units, runtime substitutions, and supported player-input characters;
- text loaded from compatible saves, optional resources, and supported locale switching.

Distinguish static and dynamic character sources. For open input spaces, document supported character ranges, fallback/rejection behavior, and tests instead of claiming exhaustive coverage from a static corpus. Collect glyph requirements from parsed display text rather than raw markup syntax alone, and verify decoding, character map, glyph generation, metrics, measurement, wrapping, and rendering end to end.

Record font file, hash, license, weight, size, rasterizer version/options, atlas layout, glyph-map order, baseline, line height, advance widths, side bearings, kerning, proportional/fixed-width behavior, and measurement/rendering scales. Preserve stable custom glyph IDs across updates whenever saves or resources depend on those IDs; otherwise document and test a migration path.

Test fallback selection, combining sequences, and missing-glyph behavior. Enable script-specific shaping, bidirectional layout, or grapheme-aware logic only where needed, backed by representative fixtures. Keep Chinese line breaking separate from the sentence-ending punctuation rule, and apply [the locale style](../locales/zh-CN/STYLE.md) to visible text.

### Font Acceptance

Verify required characters before packaging, then inspect actual runtime glyphs, spacing, clipping, and readability at supported scales (covering long strings, punctuation, fallback text, dynamic counters, and supported player/save names). Measure atlas, memory, and performance costs against project thresholds. Static coverage alone never proves correct runtime rendering.

## 2. Image Text and Texture Replacements

Inventory each image-text region by stable asset ID, source hash, text meaning/role, and target locale. Keep editable layers, vector/text sources, or a reproducible generation recipe along with fonts and dependencies. When original artwork is required, build outputs locally from documented inputs instead of relying on an undocumented edited bitmap.

- **Design brief**: lettering family/weight, outline, shadow, texture, decorative treatment; text position, alignment, scale, perspective, and relationship to surrounding art; background reconstruction and preservation of non-text regions; native vs. HD replacement relationships, naming/hash lookup, scaling strategy, and approved readability deviations.
- **Technical recipe**: dimensions, pixel/palette format, alpha, color space, mipmaps, compression, swizzle, and container metadata. Verify every modified mip level and alpha edge—a clean PNG preview does not prove valid game-texture output.
- **AI-assisted art**: treat AI-generated art strictly as an editable draft; explicitly review spelling, glyph shapes, and unintended edits to surrounding artwork.

### Image Acceptance

Retain side-by-side source/target comparisons at native scale plus final in-game screenshots. Check brief fidelity, spelling, legibility, placement, transparency, seams, and untouched surrounding art. Track asset/region coverage separately from string coverage; OCR aids discovery but never proves complete coverage.

## 3. Subtitles, Video, and Audio References

Keep editable subtitle text, timing, and styling separate from rendered video whenever feasible. Record cue IDs, frame/time base, frame rate, duration, speaker, text role, maximum lines, safe area, and reading-speed limits. Inspect actual playback for onset/offset, overlaps, clipping, and A/V sync (including after remuxing or re-encoding).

Record codec/container, encoder version/options, bitrate, dimensions, audio sample rate, channel layout, and platform constraints. Preserve audio and event IDs unless the mapping is fully verified—changing a display name must never break voice lookup. Narrative subtitles and dialogue follow normal language punctuation; system-message subtitles remain `other` text.

## 4. Evidence Record

For each localized asset module, record source hash, editable source/recipe, tool versions, output hash, affected IDs, comparison evidence, runtime configuration, reviewer, and gate result. Consult [LICENSING.md](../LICENSING.md) for redistribution rules and keep restricted comparison media out of public release packages.
