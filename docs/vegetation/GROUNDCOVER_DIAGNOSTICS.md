# GroundCover: stability investigation and diagnostics

**Scope:** short grass and other engine GroundCover objects managed by `mod/lua/ge/extensions/e2r/turf.lua`. This is separate from tree placement and the optional FoliMesh flora pack.

**Current investigation branch:** `diagnostics/groundcover-telemetry`, based on `stable/0.2`.

**Purpose:** find why GroundCover cells sometimes disappear around the player and take time to return. This document is the hand-off for future work: read it before changing `turf.lua`, terrain patching, or GroundCover lifecycle code.

## 1. User-visible symptom

The reported failure is a temporary, sometimes nearly complete disappearance of short grass around the vehicle. It has been observed while moving and, in earlier tests, even at low speed or while stopped. A previous report described recurring gaps after roughly a kilometre and recovery after a few seconds.

Do not treat this as a simple draw-distance issue. The symptom is close to the camera and can affect the whole nearby cover.

## 2. Relevant code

| File / function | Responsibility |
| --- | --- |
| `mod/lua/ge/extensions/e2r/turf.lua` | GroundCover definitions, climate sets, object lifecycle, terrain movement, patch queues and grid refresh |
| `turf.lua:ensureCovers()` | Creates missing GroundCover objects; failures must remain isolated per definition |
| `turf.lua:removeCovers()` | Removes registered GroundCover objects; any new call site must be justified |
| `turf.lua:commit()` | Applies a terrain update or movement and finalizes TerrainBlock state |
| `turf.lua:patchStep()` | Applies queued terrain chunks and requests GroundCover grid updates |
| `turf.lua:M.step()` | Runtime movement, still/moving state, cover maintenance and patch scheduling |
| `turf.lua:M.setPlace()` | Selects the climate/region GroundCover set |
| `mod/lua/ge/extensions/e2r/world.lua` | Owns world-level orchestration and writes the JSONL diagnostics record |

Related overview: [Turf stability and biome plan](TURF_STABILITY_AND_BIOME_PLAN.md). General vegetation rules and tree/understory generation: [Flora](../FLORA.md).

## 3. What is known, and what is not

### Confirmed from the earlier code/log audit

- A previous `ensureCovers()` implementation wrapped the entire creation loop in one `pcall`; one bad definition could then cause all successfully created GroundCover objects to be removed. The current design isolates failures per definition. Do not reintroduce a global failure path.
- Terrain patch chunks use `PATCH_CHUNK = 16` with `M.SQUARE = 2`, so a chunk covers about 32 × 32 m.
- GroundCover cell sizes in the definitions are commonly around 24–36 m. The patch grid and cover-cell grid therefore do not necessarily align. Repeated dirty updates can invalidate overlapping cells.
- In the earlier diagnostic log, all 9,257 `updateGrid` calls were associated with in-place patching, not the move-refresh path. Some patch queues appeared while the vehicle was nearly stationary.
- The previous log did not serialize the useful `nearLog` and `groundLog` buffers, so it could not show exactly which runtime events surrounded a visible disappearance.
- GroundCover render counters sampled in `prepRenderImage()` are reset per GroundCover object. A zero in one record is not proof that all GroundCover objects have no rendered cells.

### Engine-level hypothesis, not yet proven for BeamNG's fork

Torque3D upstream invalidates GroundCover cells intersecting a terrain-dirty box. Its ordinary grid update path rebuilds at most one cell per diffuse update for each GroundCover object. If terrain updates keep invalidating cells faster than they can be rebuilt, the player may temporarily outrun recovery.

This is a plausible mechanism, not a confirmed explanation for the BeamNG build. Do not present it as the root cause until the new runtime telemetry supports it.

### Separate optimization candidate

`patchStep()` can call `updateGrid()` even when a chunk changed only material layers. A layer-only change may not need the same height/physics update path. Measure this first; it is not currently established as the cause of disappearing grass.

## 4. Diagnostic branch and installation

The telemetry work is isolated on:

`diagnostics/groundcover-telemetry`

It is based on `stable/0.2`. Do not merge it into `stable/0.2` or change the stable branch as part of diagnosis without an explicit decision.

From the existing Windows checkout, in PowerShell:

```powershell
cd "$env:USERPROFILE\Documents\GitHub\earthng-plus"
git fetch origin
git switch diagnostics/groundcover-telemetry
git pull --ff-only origin diagnostics/groundcover-telemetry
python install.py
```

To return to the stable version instead:

```powershell
git fetch origin
git switch stable/0.2
git pull --ff-only origin stable/0.2
python install.py
```

Close BeamNG before installing and restart it after replacing the mod. Keep the diagnostic branch separate: it adds telemetry and is not a confirmed fix.

## 5. What the diagnostic build records

The diagnostic schema is marked with `diagnosticsVersion = 3` in the JSONL record. The intent is to capture a bounded tail of recent events rather than grow the log without limit. The near-patch trace is capped at 120 events in memory and exports its latest 12 entries per JSONL sample.

Expected telemetry groups:

- `nearGrid` and the most recent `nearLog` entries: completed near-cover grid updates.
- `nearPatchLog`: bounded chunk lifecycle trace with `start`, `enter`, periodic `progress`, and `done` events. Unlike `nearLog`, it can capture a chunk while its samples are still being processed, including cases where no `updateGrid` completion has happened yet.
- `groundEvents` and the most recent `groundLog` entries: GroundCover lifecycle/event activity.
- `patchSamples`, `gridMs`, `gridSum`, `gridN`: patch/grid timing and sample counts.
- `gatherLog` and `gatherS`: recent gather activity and summary.
- Patch chunk classifications: height-only, layer-only and mixed chunks, plus the most recent per-chunk height/layer change counts.

The recent-event buffers are intentionally bounded. A short tail is not a complete event history; correlate timestamps and aggregate counters over the same driving interval.

**Implementation caveat:** the serializer must read the exact exported stats table used by `turf.lua`. If a counter is absent or remains zero, first verify that the field is actually exposed through the public stats object. Do not interpret an unexported/local counter as a measured zero.

## 6. Runtime capture procedure

1. Install the diagnostic branch using the commands above.
2. Start BeamNG and load the same world/area where the grass disappearance is reproducible.
3. Begin with a short stationary baseline, then drive at a steady low speed. Repeat at a higher speed only after the first run.
4. Note the approximate location and moment when grass disappears or returns. If possible, capture a short video; do not change grass density, draw distance, collision, or other tuning between runs.
5. Exit the game cleanly so the JSONL file is flushed.
6. Send the complete `earthng_groundcover_diagnostics.jsonl` file, plus the approximate test conditions and whether the visual failure occurred.

Keep each run separate. Do not combine logs from different code revisions into one file.

## 7. How to read the next log

Look for temporal correlation, not a single counter in isolation:

- **Disappearance near a terrain move/commit:** inspect move type, commit duration, post-apply events and the following grid recovery.
- **Disappearance without a move:** inspect in-place patch activity and the near/ground event tails.
- **Many updates with little recovery:** compare the rate of dirty grid updates with the observed recovery interval. This would support, but not alone prove, an invalidation/rebuild backlog.
- **Layer-only chunks causing grid updates:** quantify their share before considering a narrowly scoped optimization.
- **No event around the visible failure:** telemetry coverage is incomplete; add the missing event at the relevant lifecycle boundary before changing behavior.

The render counters are per-object samples, not global totals. Use lifecycle events and timestamps to establish whether a cover object was removed, recreated, invalidated, or simply had no cells ready at that sample.

## 8. Guard rails

- Do not disable GroundCover collision or physics to hide the symptom.
- Do not change `PATCH_RESORT` or remove near-player priority without evidence; the player must not outrun the patch queue.
- Do not increase draw distance, density, or update budgets as a blind workaround.
- Do not change cell size, patch size, movement strategy and climate selection in one edit.
- Do not replace the established TerrainBlock write/commit path with an unverified in-place transform or manual heightfield rewrite. A previous experimental movement path caused a full-grass absence regression and was reverted.
- Preserve the existing per-definition error isolation in `ensureCovers()`.
- Keep the old GroundCover visible until replacement coverage is genuinely ready; do not assume that an existing GroundCover object means its cells are populated.
- Separate measured facts, engine-source analogies, hypotheses and in-game confirmation in every hand-off.
- No fix is complete until the user confirms it in BeamNG under the same reproducible scenario.

## 9. Current status

The branch now includes a first evidence-based throughput change in addition to telemetry:

- Normal patch budget: up to 4 chunks, 6,000 sample engine calls and about 3 ms per frame.
- Backlog above 128 chunks: at least 6 chunks, 7,500 calls and about 5 ms per frame.
- Backlog above 512 chunks: at least 8 chunks, 9,000 calls and about 6 ms per frame.
- The adaptive ceiling is applied only to in-place patch work. The separate landing budget remains unchanged.

The last captured run processed 10,541 chunks in about 370 seconds, averaged about 0.42 ms per updateGrid, and peaked at 2,208 queued chunks. The previous fixed limit was 2 chunks / 2 ms per frame. The new limits are intended to increase drain capacity substantially while retaining a bounded frame-time ceiling; they are not a guarantee of 90% completion until measured in-game.

This is a behavior change, not a confirmed fix. Verify both queue depth and frame-time impact in BeamNG. If the queue still grows, use the next log to compare incoming chunk rate with completed chunk rate rather than increasing budgets blindly.
