# Acceptance and Completion Claims

This document is the authority for new test results and completion statements. Existing dated results retain original scope under [migration rules](MIGRATION.md); adopting this document alone neither reruns nor upgrades historical evidence.

## 1. Test States and Evidence

Each test case has one state: `pass`, `fail`, `not_run`, `blocked`, or `not_applicable`.

- `blocked` names the missing input or environment.
- `not_applicable` explains why the feature is absent and identifies the reviewer.
- Neither `blocked` nor `not_applicable` counts as a pass. A test that ran unsuccessfully is `fail`, not `blocked`.
- Any approved exception records owner, reason, affected scope, expiry/retest condition, and release impact.
- Unknown input identity, data corruption, progression blockers, and failed required checks block a supported release.

### Minimum Evidence Record

| Field | Required content |
| --- | --- |
| Identity | Case ID, gate, locale, content/resource IDs |
| Inputs | Original-input manifest hash; source revision |
| Candidate | Commit or source-tree digest; payload/package SHA-256 |
| Environment | OS, tool versions; emulator/hardware, renderer, and settings when relevant |
| Procedure | Exact command and input, or reproducible scene/save/navigation steps |
| Expected | Observable expected result with thresholds set before the run |
| Actual | Literal output/exit status or observed runtime result |
| Evidence | Log, report, screenshot/video with scene/timestamp; evidence hash where practical |
| Decision | State, tester/reviewer, date, issue/deviation reference |

Use `not_applicable` for command exit status in manual tests rather than fabricating zero. Evidence MUST bind to the exact tested candidate, not merely to a similarly named build. Preserve shareable reports, and store restricted screenshots/saves locally with a reproducible locator and access notes. Rerun affected cases after changes; unchanged evidence can be carried forward only with documented dependency analysis.

## 2. Verification Gates

| Gate | Minimum pass conditions | Permitted claim |
| --- | --- | --- |
| G0 Input | Supported clean-input manifest matches; unsupported or unrecognized inputs are rejected without writes | Inputs verified |
| G1 Data | Contract, source freshness, required entries, encoding, tokens, lengths, and terminology checks pass | Data validation passed |
| G2 Resource | No-edit round trip meets declared equivalence; changed data reads back correctly; unrelated data is preserved | Resources validated offline |
| G3 Runtime | Candidate boots; relevant text/layout/scenes, saves, and transitions pass on named environments | Listed scenarios verified in-game |
| G4 Distribution | Final downloaded/extracted package installs, upgrades, recovers, and uninstalls; manifest matches tested payload | Listed release package verified |

Gates are cumulative for a supported release, while records stay separate. Passing thousands of unit assertions is not runtime coverage. If byte-for-byte identity is not achievable, define a canonical structural comparison, enumerate allowed differences, and verify runtime behavior—"functionally equivalent" requires a reproducible test rather than visual inspection alone.

G1 must include game-specific token/encoding checks beyond any generic validator. Compare expected IDs against the source inventory to catch missing entries and unknown target-only IDs; a self-consistent partial catalog is not full coverage.

## 3. Minimum Test Matrix

- **G0 (clean build)**: supported manifest (including listed donor sets), wrong region/version, single-byte modification, missing file, unlisted mixed discs, already-patched input. G4 separately tests recognized installed states for repeat/repair/upgrade.
- **G1**: missing/duplicate IDs, stale source review, null vs. intentional empty, token count/type/order, encoding failures, byte-length boundaries (including terminators).
- **G2**: zero edits, one edit, multiple edits, shared strings, unknown bytes, offset/alignment/checksum consistency, truncated/malformed input.
- **G3**: cold boot, menus, dialogue and branching, long/multiline text, combat/HUD, loading and scene transitions, subtitles, old/new save reload, long-session and memory behavior.
- **G4**: clean install, repeated install, supported upgrade, conflict handling, interrupted installation, insufficient disk space, uninstall, and restore verification.

Select representative contexts and critical paths from the resource inventory rather than convenience alone. Record each advertised game build, locale, and runtime configuration, keeping hardware evidence and emulator evidence distinct. Derive numeric memory/performance/duration limits from project measurements instead of inventing universal thresholds. Classify a defect as original-game or emulator behavior only after a baseline comparison, or mark the attribution uncertain.

## 4. Coverage Accounting

Maintain a versioned inventory covering text tables, executable constants, scripts, image text, video subtitles, dynamic/fallback text, and remaining unknown sources. Each unit records a stable ID, type, location, scope (`included`, `excluded`, `undetermined`), exclusion reason, review state, and runtime evidence reference. Choose units per content type (strings for catalogs, assets/regions for images, cues or scenes for video) and report different units separately.

For a frozen included inventory of $N$ units:

- **Translation coverage** = units with an intentional translated/empty/keep-source disposition / $N$.
- **Review coverage** = units reviewed against the current source / $N$.
- **Runtime coverage** = units observed on the candidate (including verified generated variants) / $N$.

Report counts alongside percentages (`N = 0` is `not_applicable`, not 100%), and list excluded and undetermined counts next to the denominator. A runtime sample covers only the sampled units. Keep-source and intentionally empty decisions require reasons and review, and do not count as missing translations. Residual-source-language searches are heuristics prone to false positives and missed image/dynamic text; such searches never establish whole-game coverage.

## 5. Release Readiness Labels

| Label | Required evidence |
| --- | --- |
| Research / prototype | Actual gate states and limitations; no claim of general playability |
| Test release | G0–G2 for changed resources, named G3 smoke cases, applicable installer checks; remaining gaps disclosed |
| Supported release | All required G0–G4 cases pass; critical/high-impact defects resolved; accepted lower-impact issues listed |
| Complete for declared scope | Supported release plus 100% translation and review coverage of included units; full declared runtime plan completed with observed-unit coverage stated separately; exclusions and discovery limits documented |

The test-release label never permits describing known corruption or progression blockers as usable. Completing a sampled runtime plan is not 100% observed-unit coverage; claiming every included unit was verified in-game requires 100% runtime coverage. For a standalone tool or baseline without game inputs/runtime, report document/tool checks separately—G0–G4 game results remain `not_applicable` until game integration exists. "Complete for declared scope" does not prove no undiscovered resources exist. Closing a known issue requires a regression result on a tested candidate, not merely a code edit.

## 6. Completion Report Template

```text
Candidate/source revision:
Package/payload SHA-256:
Supported inputs and runtime environments:
Changed resources and locales:
G0 / G1 / G2 / G3 / G4: state + evidence reference
Translation / review / runtime: numerator / denominator by content type
Excluded and undetermined inventory:
Open issues and accepted deviations:
Install/upgrade/recovery/uninstall result:
Exact completion claim justified by this evidence:
```
