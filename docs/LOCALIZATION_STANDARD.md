# Localization Engineering Standard

Revision 2.1, adopted for this project on 2026-11-17. This document defines cross-project engineering principles; specialized documents own detailed rules. Read [MIGRATION.md](MIGRATION.md) before treating historical releases as conforming to these requirements.

## 1. Requirement Levels and Applicability

- **MUST**: mandatory for the stated operation or acceptance claim.
- **SHOULD**: default practice; deviations record reason, risk, reviewer, and evidence.
- **MAY**: optional technique, not a mandatory feature.

Apply only relevant modules. An unused runtime hook is `not_applicable`, whereas an untested hook is `not_run`. Project-specific constraints may be stricter; any deviation must be explicit and cannot retain a claim whose prerequisites were bypassed.

## 2. Rule Ownership

| Rule family | Single source of truth |
| --- | --- |
| Cross-project principles and input identity | This document |
| Completion, evidence, and release gates | [ACCEPTANCE.md](ACCEPTANCE.md) |
| Translation representation and merge semantics | [DATA_CONTRACT.md](DATA_CONTRACT.md) |
| Translator operations | [TRANSLATION_STANDARD.md](TRANSLATION_STANDARD.md); project facts in [TRANSLATING.md](../TRANSLATING.md) |
| Language style | `locales/<locale>/STYLE.md` |
| Build requirements and reproducibility | [BUILD_STANDARD.md](BUILD_STANDARD.md); actual commands in [BUILDING.md](../BUILDING.md) |
| Installation and recovery | [INSTALLATION_STANDARD.md](INSTALLATION_STANDARD.md) |
| Rendering, artwork, and media | [ASSET_LOCALIZATION.md](ASSET_LOCALIZATION.md) |
| Research and format documentation | [RESEARCH_STANDARD.md](RESEARCH_STANDARD.md); facts in [TECHNICAL.md](../TECHNICAL.md) and [FILE_FORMATS.md](FILE_FORMATS.md) |
| Issue lifecycle and diagnostics | [ISSUE_STANDARD.md](ISSUE_STANDARD.md); actual inventory in [KNOWN_ISSUES.md](KNOWN_ISSUES.md) |
| README structure and claims | [README_STANDARD.md](README_STANDARD.md) |
| Component inventory and attribution | [LICENSING_STANDARD.md](LICENSING_STANDARD.md); governing notices in [LICENSING.md](../LICENSING.md) |

## 3. Reusable Engineering Principles

1. Separate generic tools, engine adapters, and `locales/<locale>/` language data; avoid hard-coding language-specific constants in generic code unless the engine strictly requires it.
2. Adding a new locale should normally require adding data and configuration rather than rewriting core tools.
3. Preserve reusable extractors, builders, validators, font pipelines, and reverse-engineering records.
4. Rebuild from a clean checkout plus documented inputs and pinned dependencies; document unavoidable manual steps and verification.
5. Preserve stable source identifiers, context, and protected syntax; separate display text from script, save, audio, and resource IDs.
6. Keep original inputs immutable; modify working copies and validate outputs.
7. Separate build outputs from authored sources, and track synthetic fixtures publicly.
8. Preserve upstream attribution and meaningful failed research outside ephemeral chat logs.
9. Generalize pragmatically—avoid unused abstractions.

## 4. Supported Input Identity

- Every release MUST declare an input manifest listing relative path, byte size, SHA-256, game/platform/region/build, and role for every original file consumed (including discs, regional donor sets, and optional DLC).
- Clean source builds reject unknown/missing inputs, unlisted mixed-version sets, and already-modified originals before writing. Installation tracks recognized installed states separately under [INSTALLATION_STANDARD.md](INSTALLATION_STANDARD.md).
- Every executable patch verifies expected original bytes at each patch site before writing, records expected output ranges, and rejects overlapping or unexpected edits.
- When exact hashes legitimately vary, define a versioned adapter profile with documented rationale, bounded supported variants, multi-region structural/hash checks, per-site byte guards, positive/negative fixtures, and per-variant tests.

## 5. Lifecycle, Evidence, and Delivery Boundaries

| Stage | Required exit evidence |
| --- | --- |
| Reconnaissance | Supported-input record, resource inventory, and known unknowns |
| Minimal proof of concept | Small representative text set extracted, rebuilt, and observed in-game |
| Toolchain | Automated validation, no-edit round trip, negative fixtures, and reproducible commands |
| Translation | Source-bound data, terminology, protected tokens, and reviewed context |
| QA | Applicable acceptance gates and regression cases on the candidate build |
| Release | Independently tested, checksummed artifact with accurate limitations |

- Classify technical findings as `verified`, `high_confidence_deduction`, or `unverified_hypothesis`. Preserve unknown fields and failed approaches, and always state whether an address is a file offset, RVA, or runtime VA (plus target version).
- Never publish complete proprietary inputs without explicit permission; audit actual file lists before committing or packaging, and document licensing in [LICENSING.md](../LICENSING.md).
