# Installation, Upgrade, and Recovery Standard

This specification applies to installers, patch scripts, and documented manual installation procedures. Acceptance is governed by Gate [G4](ACCEPTANCE.md).

## 1. Installation Manifest

Record package version, locale, supported-input manifest, payload digests, and every relative target path. For each path, track the operation (`add`, `replace`, `remove`), expected before/after SHA-256, ownership, backup locator, and restore action, along with settings changes, generated runtime files, and save-format compatibility where applicable. Keep backups per installation/version so the only clean original is never overwritten by a patched file, and never modify player saves by default without dedicated backup and compatibility tests.

## 2. Transaction Sequence

1. **Preflight**: resolve the installation root, validate all paths and supported input identities, check disk space and permissions, and ensure the game is closed when required.
2. **Plan**: surface intended changes and detect other mods, unknown versions, or partial installations before writing.
3. **Stage**: prepare payloads in an isolated location, verify every output, and create verified backups.
4. **Commit**: apply the verified plan with a durable operation journal (a single-file atomic rename does not make a multi-file install atomic).
5. **Verify**: hash and read back installed files, then run launch/resource checks.
6. **Recover**: on failure, resume or reverse only journaled operations, verify the restored state, and retain diagnostics.

Reject path traversal, absolute/drive-qualified target paths, symlink/reparse escapes, and case-colliding manifest entries. Confine all filesystem operations to the validated root or explicitly chosen backup location. Make repeat installation a verified no-op or explicit repair, and halt with a report on unknown conflicts rather than silently overwriting.

## 3. Upgrade and Uninstall

- Upgrades validate against an installed-version manifest and support documented source versions only; recognized patched hashes belong to the installed-state manifest rather than the clean-original manifest.
- Verify save, custom glyph mapping, and resource ID compatibility across versions and locales.
- Uninstall removes only owned added files and restores only owned replacements from verified backups; if a file was modified externally after installation, report the conflict and preserve that file.
- Preserve unrelated files, saves, and settings; restore settings individually rather than blindly overwriting user config. Record before/after/restored hashes and smoke-test restored behavior.

## 4. Required Test Matrix

| Case | Expected result |
| --- | --- |
| Clean supported input | Intended payload installed and verified |
| Wrong input, unlisted mixed set, or unrecognized modification | Rejected before any writes |
| Repeated installation | Verified no-op or documented repair |
| Supported upgrade | New payload verified; backups remain valid |
| Unsupported upgrade or mod conflict | Explicit failure; existing state preserved |
| Missing/corrupt payload or backup | Preflight failure with no partial writes |
| Disk-full or permission failure | Failure reported; journal enables recovery |
| Interrupt after each commit step | Recovery restores a consistent old or new state |
| Uninstall | Owned changes reversed; unrelated and user files preserved |
| File modified before uninstall | Conflict reported without destructive overwrite |

Inject failures at each multi-file write boundary in a disposable copy, document manual recovery when the installer itself is interrupted, and provide equivalent backup/restore steps for manual installs.
