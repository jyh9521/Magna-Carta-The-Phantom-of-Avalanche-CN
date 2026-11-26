# Build and Reproducibility Standard

This document defines shared build and reproducibility requirements. Project-specific inputs, commands, and current release status live in [BUILDING.md](../BUILDING.md); core identity rules live in [LOCALIZATION_STANDARD.md](LOCALIZATION_STANDARD.md), and verification gates live in [ACCEPTANCE.md](ACCEPTANCE.md).

## 1. Project Build Specification

[BUILDING.md](../BUILDING.md) owns the concrete game/platform/region/disc/build identities, supported input manifests, locales/adapters, pinned dependencies, working directory, font hashes/licenses, entry points, output filenames, and reproducibility comparator. Keep all entries verified and clearly separate historical commands from active ones.

- List external tools by exact version, source, digest, and configuration (including font rasterizer or encoder versions and options whenever output depends on those tools).
- Keep machine-local paths in an ignored config file accompanied by a checked-in example, and handle quoted Unicode paths and paths containing spaces.
- Document OS/architecture requirements and any unavoidable manual steps with exact inputs and outputs.

## 2. Standard Build Sequence

1. Validate dependencies and the supported input manifest, then create an isolated working copy.
2. Extract resources deterministically, recording extraction source and stable identifiers.
3. Merge and validate translations against [DATA_CONTRACT.md](DATA_CONTRACT.md).
4. Generate fonts and localized media per [ASSET_LOCALIZATION.md](ASSET_LOCALIZATION.md).
5. Rebuild resources, apply version-locked executable patches, and update dependent metadata.
6. Read rebuilt outputs back and compare intended versus unintended changes.
7. Assemble only allowlisted release files, notices, and installation instructions.
8. Generate content hashes and a build manifest, then validate the final package through Gate G4.

Validate translations before writing runtime resources and abort on fatal errors so stale outputs never pass as fresh builds. Prefer a single obvious documented entry point; never document unimplemented CLI flags in player guides.

## 3. Reproducibility

- Keep ordering, locale, normalization, timestamps, random seeds, compression, and font parameters deterministic wherever practical.
- Pin dependencies and declare every external or manual input.
- Before a supported release, build from a fresh directory using only documented inputs; build twice when claiming deterministic output.
- Explicitly state whether equivalence is byte-identical, normalized-structural, or scenario-tested functional, and provide the comparator. If timestamps vary, isolate and explain those exact bytes instead of ignoring binary diffs wholesale.

## 4. Build and Release Records

Record source revision/tree hash, input manifest, locale/config digest, dependency versions, exact command, exit code, validation report, and output hashes.

- Keep fixture-based tool tests separate from private-input integration tests.
- Public CI may run synthetic tests, but must never upload commercial game inputs or restricted artifacts. Never report private-input or runtime verification as passed when CI ran only fixtures.
- Test the final extracted release package rather than only the developer build directory. Installation and recovery rules are defined in [INSTALLATION_STANDARD.md](INSTALLATION_STANDARD.md).

## 5. Troubleshooting Records

Link recurring build failures to [PITFALLS.md](PITFALLS.md) with the failing command, actionable diagnostics (expected vs. actual identity, missing dependency, encoding error, failing resource/ID, or output mismatch), and verified resolution.
