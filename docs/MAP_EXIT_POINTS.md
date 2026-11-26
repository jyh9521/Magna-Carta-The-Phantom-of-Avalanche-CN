# Per-Field Candidate Exit Markers

## 1. Verified Native Data Contract

Candidate exit markers are derived strictly from Field regions and event scripts rather than heuristics on black textures, WRD triangles, or global height cuts. Supported engine digests match `resource_field.ENGINE_SHA256S` (current analyzed `MCAlpha.dll`: `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`).

| Native RVA | Verified behavior |
| --- | --- |
| `65f90` (called by `68996`) | Writes numeric Field ID at start of embedded `FieldInfo` at `scene+0x10cc`; next DWORD (`scene+0x10d0`) is the WRD map ID |
| `6e5c7` | Looks up region ID in `scene+0x1528`, count `+0x1524`, stride `0xe8` |
| `65f90` region reader | Serialized 112-byte region: center XYZ `+0`, signed ID `+12`, 8 XYZ corners `+16`; runtime region has ID `+0`, center `+4`, 6 planes at `+70` (stride `0x14`) |
| `71af6 → 727e6` | Condition `304` reads actor selector (`10000+n` → actor ID `n`) and region ID; tests actor position plus body-height vector against all 6 planes |
| `6f14c` | Scans `scene+0x155c` (count `+0x1560`) matching `actor+0x328` (`10000` is not a wildcard for the controlled actor) |
| `71b9b → 729b9` | Action `4` uses parameter 0 as destination Field and requests kind `31` via `c9fd` |
| `71b9b → 72a76` | Action `5` uses parameter 0 as destination Field; parameters 1–2 set destination entry-marker state |

REA evidence IDs: dispatcher `ev_e28726bb56ca4eb1043f1f8804dd480bc2d7361c32533d362e0e9ce379769abf`, action 5 `ev_5595066558c848ce3ebb8b7a82d4c8d427965c65bbe09bfc827187c03797dbfb`, condition 304 / action 4 `ev_76bcb27bd12881807b3ad7a96eddd5e2edad9639fc1fd9a3d039b161cdf9eca9`, actor lookup / Field loader `ev_bed27cea2f49d244df6485fe3c4c2d3af5b2a987df9ebfa908c40f11c598ed08`.

## 2. Extraction Policy and Boundaries

- `tools/build_map_points.py` requires a verified engine, full static prefix, and exact-EOF event tail; accepts events with exactly one condition `304` (`selector 10000..19999`, valid nonnegative region ID) and action `4` or `5` (`destination 0..9999`).
- Runtime rendering requires both Field ID and WRD map ID to match, and matches `trigger_actor` to the current player's `actor+0x328` so NPC triggers or other Fields sharing a WRD never leak.
- Markers project the serialized region center onto atlas XY axes (nonzero `flags` draws a hollow marker); unevaluated conditions and finite repeat limits mean markers do not certify live passability or story state.
- Examples: Field `0751` / WRD `13` yields actor-1 exits in regions `0, 1, 3` to Fields `0750, 0754, 0757`; Field `0757` / WRD `17` yields an actor-0 exit in region `0` to `0751` (its region-1 stairwell dialogue event is excluded).

## 3. Rebuild and Validation

```powershell
python tools/build_map_points.py --source runtime/data/Field --engine runtime/data/MCAlpha.dll --output runtime/maintenance/NEW-atlas/points
python -m unittest discover -s tests -p 'test_map_points*.py'
$env:PYTHONPATH='runtime/dependencies'
python tools/replay_native_map_points.py --engine runtime/data/MCAlpha.dll --report build/NEW-map-points-native.json
```

Across 597 Fields (2026-10-25 set), 565 parse cleanly (32 rejected by structural bounds) and produce **379 candidate markers** (25 accepted Fields have `map_id == -1`). Native Unicorn replay passes 6 actor/region cases and 2 transition cases, stopping before the transition executor.

## 4. `MCP1` Binary Format

Little-endian 16-byte header `<4sIII>`: `MCP1`, `field_id`, `map_id` (`0xffffffff` = `-1`), `count` (`<= 64`, exact file size `16 + count * 36`).

Each 36-byte row `<iiiiiIfff>`: `event_index`, `region_id`, `target_field`, `target_map` (`-1` if unknown/absent), `trigger_actor` (`0..9999`), `flags` (bit 0: extra unevaluated conditions or multiple transition actions; bit 1: finite execution limit; other bits rejected), and finite `x, y, z`. `points/manifest.json` (schema 1) records binary format metadata, engine/source/POI SHA-256 digests, region bounds, and accepted/rejected lists.
