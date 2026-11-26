# Xbox Menu Confirmation: Disconnect Cancellation

## 1. Verified Source Contract

- Target `MCAlpha.dll` SHA-256: `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`.
- Title listener RVA `b7ceb` triggers on event `3c` (release), not event `3b` (press). If a controller disconnects while holding synthetic left mouse button (A), the native input counter converts the dropped press into a release and activates the highlighted title item unintentionally.
- REA evidence: `ev_d3284e2a96ca8bdfe5aac6e9f0760083789cd162d2ed7402c9b859cb50aac14c` (native visual clear helper `5718f`).

## 2. Fix

- Track `syntheticLeftOwned` and `syntheticLeftDevice` independently of physical mouse state.
- On disconnect or device replacement, zero only the owned left-button counter at `f1c9c + VK_LBUTTON * 4`, and set `cancelMenuPress` to clear pressed visuals during GUI dispatch.
- For verified native base buttons (`vtable bee80`, pressed flag `+0x19c`), invoke native helper `5718f` (verified 7-byte prologue `55 8b ec 51 89 4d fc`) to reset press visuals without firing the release listener. Bounded traversal rejects unreadable pointers, cycles, and unknown derived layouts.
- Physical mouse releases, neutral rearm, normal connected A confirmation, and focus-loss handling remain intact.

## 3. Verification and Manual Acceptance

- **Offline fixtures**: `world_gamepad_fixture --menu-dispatch-only` passes 71 checks (original rollback 59 checks), and the full Python suite passes 456 tests.
- **Manual test (`runtime/Play-gamepad.cmd`, then `runtime/Play-motion-gamepad.cmd`)**: only `runtime/modules/input-diagnostics.dll` changes. Verify opening A skip, title/in-game menu navigation (Start/D-pad/A/B), no pointer jump, and optional A-hold disconnect/reconnect without accidental activation.
