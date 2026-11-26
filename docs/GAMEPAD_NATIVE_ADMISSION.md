# Native Mouse Admission and Offline Title Replay (2026-10-15)

## 1. Verified Admission Contract

- Target `MCAlpha.dll` SHA-256: `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`.
- RVA `5663f` admits visible (`+0xe8`), enabled (`+0x160`) widgets: without an exclusive window, `+0x164` must be `0` or `1`; with an exclusive window, `08f6a` admits only the exact object returned by `021db` from `manager+0x3c`, not ordinary descendants. All 21 supported GUI `vtable + 0x1dc` slots point to `5663f` and are guarded before installation writes.
- REA evidence: admission `ev_00d6e1e610ec63db3abe410b217d22e72a78967cdce04f4c5724b13fc9cbdeb4`, exclusive `ev_24aa43181d3677e5252a317abcaeb58fdd5cda7af407b0d5237aa1bd203151ae`, list head `ev_c667bb4c1cfcb3a6b3f1043b6f3e2b4d459b8535abf3c1e132230e0a5ef67520`, title listener `ev_6afc626504fcaaf42f1d6e232f3a9d73a9ac08e2feb1b5d0818b8f35acea4a20`.
- The previous focus collector omitted mode and exclusive-owner checks; the new regression fails against the old source and passes after aligning with native admission.

## 2. Offline Original Instruction Replay

`tools/replay_native_title.py` verifies the image hash, maps PE32 sections into Unicorn simulated RAM (never loading a game DLL), and runs original `557ee` mouse dispatch, hit testing, forwarding, and `b7ceb` title listener (with an `_ftol` ABI shim in simulated RAM):

- 33 cases cover press/hold/release/idle, four title IDs, phase gating, visible/enabled/mode rejection, exclusive ownership, inclusive edges, fractional offsets, and disabled-child traversal.
- Load/Continue/Exit release requests (`7`/`9`/`11`) are recorded at `b874a` without executing transitions; Start stops at allocation `b8b5a` (`size 0x13c`) before request `6`. Execution is bounded by instruction, time, address, stack, and SEH guards, remaining active under `python -O`.

## 3. Manual Acceptance

Menu pointer visibility from [GAMEPAD_MENU_LOCATOR.md](GAMEPAD_MENU_LOCATOR.md) and other accepted modules remain intact. Manually test `runtime/Play-gamepad.cmd` across the main menu and status sidebar to verify pointer visibility, A confirmation matching the pointer, independent sidebar/green-arrow navigation, B return, exploration X interaction, and mouse takeover.
