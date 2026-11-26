# Research, Format, and Diagnostic Record Standard

This document defines shared templates and recording rules. Actual game findings live in [TECHNICAL.md](../TECHNICAL.md), format definitions in [FILE_FORMATS.md](FILE_FORMATS.md), and lessons learned in [PITFALLS.md](PITFALLS.md).

## 1. Resource Inventory and Finding Records

Maintain an inventory across menus, dialogue, subtitles, HUD, items, tutorials, system messages, credits, image text, executable constants, and dynamic/fallback text (linking coverage totals to [ACCEPTANCE.md](ACCEPTANCE.md)):

```text
Finding ID and claim:
Confidence: verified / high_confidence_deduction / unverified_hypothesis
Tested input/build:
Method and exact reproduction:
Observed evidence and locator:
Alternative explanations / unknowns:
Implementation and regression-test references:
Affected versions and revalidation trigger:
```

### Engine Investigation Checklist

| Area | Key behaviors to record |
| --- | --- |
| Encoding | Lead/trail bytes, terminators, invalid sequences, decoder and conversion |
| Extraction | Source map, parser/heuristics, stable IDs, ordering, missed resources |
| Reinsertion | Strategy, pointer/length updates, overflow, unrelated-byte preservation |
| Tokens | Grammar, semantics, width/timing/portrait/variable effects |
| Rendering | Decoder → token parser → glyph mapping/metrics → layout → draw |
| Font/layout | Maps, metrics, fallback, logical vs. physical coordinates, wrapping/clipping |
| Runtime hook | Module/function, ABI, lifecycle, initialization, recursion, threading |
| Archives | TOC, compression, alignment, checksums, secondary manifests |
| Linked data | Mirrored text, filenames, item/script/save/audio identifiers |
| Compatibility | Endianness/paths, emulator/backend, mod/loader conflicts |

Always separate visible text from internal lookup keys, and rebuild secondary manifests alongside modified resources. For executable patches, record target manifest entry, address kind (file offset / RVA / runtime VA), expected bytes, replacement bytes/algorithm, ABI assumptions, verification, failure behavior, and rollback reference. For third-party tools, record purpose, URL, pinned version/commit, license, and verification.

## 2. Binary Format Record Template

```text
Format ID, purpose and known files:
Platform/region/version and input hashes:
Confidence and supporting evidence:
Parser / builder / validator / tests:
Magic, version and endianness:
Header, entry count, record sizes:
Sections, offsets and exact bases:
Integer signedness/width, fixed-point representation:
Lengths: bytes/code units/glyphs; terminator/padding inclusion:
String encoding, null/empty/duplicate representation:
String-table indexing/sorting and archive entry ordering:
Variable-record boundaries, final-record exceptions and bit-level flag meanings:
Compression algorithm/header/flags and recompression constraints:
Alignment and padding-byte preservation:
Checksums: range, stored location, byte order, initialization, final XOR:
Filename hashes: normalization, encoding, slash/case behavior, collisions:
External manifests and linked resources:
Unknown fields and preservation method:
Rebuild strategy and allowed differences:
Round-trip comparison and evidence:
Malformed-input behavior and negative fixtures:
Variant differences and unresolved questions:
```

- Document headers/entries with offset, size, explicit endianness, type (`u8/s8/u16/s16/u32/s32/u64/s64/f32/f64/bytes[n]`), meaning, and confidence; specify exact offset bases (absolute, entry-, table-, archive-, or block-relative).
- Validate bounds, entry counts, truncation, integer overflow, path traversal, and output sizes in every parser/builder; preserve unknown fields; test zero-edit round-trip before applying translations.

## 3. Pitfall and Lesson Template

```text
Lesson ID / affected version and component:
Initial assumption:
Method and exact input:
Observed result and evidence:
Cause and confidence:
Failed approaches and root causes of failure:
Working solution and side effects:
Detection / regression test:
Related implementation, format and issue records:
```

### Common Localization Traps to Check

| Area | Typical failure mode |
| --- | --- |
| Binary patches | Wrong address kind/version, instruction boundary, branch displacement, or ABI |
| Encoding | Byte length confused with character/glyph count; normalization breaks syntax |
| Font | Atlas updated without map/metrics; glyph order drift; missed fallback glyphs |
| UI | Measurement vs. rendering scale mismatch; replacement after wrapping |
| Archive | TOC updated while secondary size/index/checksum metadata stays stale |
| Linked data | Display name double-acts as save/script/audio/resource key |
| Spreadsheet | Leading zeros stripped, formulas auto-converted, tabs/newlines corrupted |
| Build | Stale build output masks failure; undeclared PATH/font/tool dependency |
| Runtime hook | Init ordering, recursion, threading, or proxy-loader conflict |
| Media | Re-encoding shifts timing or breaks container muxing |
| Filesystem | Unicode/spaces/long paths, case-only collisions, symlink escapes |
| Release | Package diverges from tested build; private inputs/logs accidentally bundled |
