# Issue Lifecycle and Evidence Standard

Active and historical issues for this project live in [KNOWN_ISSUES.md](KNOWN_ISSUES.md). This document defines tracking fields and evidence rules.

## 1. Tracking Fields

- **Status**: `open`, `investigating`, `partially_fixed`, `fix_pending_verification`, `fixed_in_development`, `fixed_in_release`, `deferred`, `wont_fix`.
- **Severity**: `critical`, `high`, `medium`, `low`, `cosmetic` (reflects player impact, not fix effort; corruption and progression blockers block release under [ACCEPTANCE.md](ACCEPTANCE.md)).
- **Attribution**: `localization`, `original_game`, `emulator`, `other_mod`, `unknown`.
- **Attribution confidence**: `verified`, `high_confidence_deduction`, `unverified_hypothesis`.
- **Workaround** & **Affected versions/platforms/locales/scenes**: tracked separately from lifecycle status.

## 2. Issue Template

```text
Issue ID and title:
Status / severity:
Attribution / confidence / evidence:
Affected game builds, patch versions, locales and environments:
Content/resource IDs and scene:
Reproduction steps and baseline comparison:
Expected / actual result:
Logs/screenshots and tested candidate hash:
Workaround and side effects:
Owner / next action / deferral rationale:
Fix revision / regression case / verification result:
First release containing the verified fix:
```

- Use `fix_pending_verification` for an unverified fix, `fixed_in_development` only after candidate-bound regression verification, and `fixed_in_release` only once shipped in an identified release.
- Mark untested versions as untested rather than supported, and retain brief resolution history.

## 3. Diagnostic Coverage

Check for untranslated/wrong-context text, missing glyphs, clipping, wrapping, subtitles, audio references, script progression, saves, regional variants, loader/mod conflicts, installation, packaging-only defects, performance, and memory. Always record actual resolution, UI scale, renderer/emulator backend, and OS/driver context. For crashes, retain trigger, reproducibility, stack/address, and unpatched comparison; for antivirus detections, record exact file hash, build provenance, and investigation evidence; for proxy-loader conflicts, identify the colliding module and chaining status.
