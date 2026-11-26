# B / Start Release Cancellation on Controller Loss (2026-10-14)

## 1. Verified Native Event Chain

- Target `MCAlpha.dll` SHA-256: `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`.
- RVA `557ee` dispatches right-button counter `2 == -1` to `vtable + 0x1a4`: base implementation `564cd` forwards event `40` (release), while initial press `56482` forwards event `3f`.
- World GUI `80932` forwards event `40` to the world listener `6e6d8`, which accepts sender ID `42` only when `worldGUI + 0x190 == 1`, stops mouse movement, and requests field mode `5` via `6e246` (`6e499` writes `+0x156c = 5`).
- REA evidence: `ev_494e0e8369a4ac0fc21e56f21356a7e72a4d0eddc52080907381007e6d0b7799` (mouse dispatch), `ev_e7b65852af0c29739c9d3ce092f89044676bb4fd190787e5ad9fbf79813afe37` (right release), `ev_d8c5b0c9a27d62d8dd74c96c5e6d28fbcedb5d4914fd439e129375a37cc208f5` (right press), `ev_43ecbfa9fda80877c6a4ee9419e8a9b2f839736e30fdafc3d84d3735dee55183` (world GUI), `ev_078c19477170d8be1e072f40c4ad26c458307637d2fc1dacf81e0e414a0cfacf` (world listener), `ev_30e573bbd8b409e40b9b36a394d135e3cbf1e68a1ad26426358cdec42661a6cd` (mode request), `ev_a3633b884e931fa56ed113fc138dc3612f33065dd9c340904161fa5923fb0ad1` (mode 5 write).

## 2. Controlled Failure and Fix

Previous cancellation handled only synthetic left-button presses (A/X), so disconnecting a controller while holding B or Start caused the native right-button counter to fire a spurious release (`FAIL disconnect while B held must cancel right release instead of returning menu`, exit `1`).

- Track `syntheticRightOwned` using raw `physicalRight` prior to key merging, sharing sampled controller identity across both owned mouse buttons.
- On controller disconnect or slot replacement, zero only the owned right-button counter at `f1c9c + VK_RBUTTON * 4`; uninstalling resets both ownership flags.
- Normal connected B/Start releases, physical mouse priority, neutral rearm, and focus-loss handling remain unchanged.

## 3. Verification and Manual Acceptance

- **Offline fixtures**: menu replay 82 checks (baseline 71), full world 92 (baseline 81), IAT passthrough/rollback passing, Python suite 456 tests passing; isolated two-file source rollback restores 71 baseline checks.
- **Manual test (`runtime/Play-gamepad.cmd`, then `runtime/Play-motion-gamepad.cmd`)**: only `input-diagnostics.dll` updated. Verify opening A skip, D-pad/left-stick navigation, A confirm, B return, Start menu open, physical mouse/keyboard takeover, and optional B/Start disconnect-reconnect without unintended transitions.
