# Experiment 0.1: high-speed vegetation streaming

Date: 2026-12-17  
Branch: `experiment/0.1`

## Source-level bottlenecks

The high-speed path had several independent restrictions:

- `native.lua` stopped building late near scenes at `PATH.sceneOff = 55 m/s` (198 km/h). At 200+ km/h, a near tile could remain represented only by its lower-detail far ground/card representation.
- Far-tree cards were gated at `PATH.treesFast = 45 m/s` (162 km/h) when the remote worker-backed skin path was unavailable.
- The additional forest-fill queue deliberately stopped draining above `LIMIT.fillSlow = 13.9 m/s` (50 km/h), so its supplemental trees could only appear after slowing down.
- When the ordinary scene queue was deep, `LIMIT.shareForest()` allowed a Forest commit only once per second. A commit is bounded by 2,500 crown operations and individual kinds were throttled for 1.5 seconds. This made queued trees wait behind road/building work even after their tile had been generated.

The first two restrictions explain missing near detail at the target speed; the latter two explain why queued vegetation visibly catches up after braking.

## Changes applied

- Raised the near-scene cutoff to 80 m/s (288 km/h), so the requested 250 km/h remains inside the near-scene path.
- Raised the far-tree-card speed threshold to 75 m/s (270 km/h).
- Raised the fill speed ceiling to 75 m/s, preserving the existing predictive fill radius, lead, and per-pass cap.
- Reduced the per-kind cooldown from 1.5 s to 0.45 s.
- Changed the deep-queue Forest service interval from 1.0 s to 0.25 s. Existing per-commit crown limits and engine-time guards remain in place to avoid turning the fix into a frame-time spike.

## Validation status

This is a source-level optimization, not a claim of verified 250 km/h in-game performance. No BeamNG runtime, GPU/CPU profile, drive replay, or benchmark was available in this remote session.

### Required in-game A/B checks

1. Install this branch build and drive the same dense forest route at 40, 100, 200 and 250 km/h.
2. At each speed, record `forestPendingAdds`, `forestItems`, `forestCommitMs`, `forestCommitMaxMs`, near-scene ready/lost counts, and frame-time p50/p95/p99.
3. Hold 250 km/h for at least 60 seconds, then brake to zero. A large drop in `forestPendingAdds` only after braking indicates a remaining queue-service bottleneck.
4. Verify the far-tree cards and near-scene canopy overlap cleanly during tile transitions; watch for duplicate crowns, pop-in, and memory growth.
5. If p95/p99 frame time regresses, tune the commit interval and existing `forestMax` budget using the measured queue drain rate rather than increasing all budgets blindly.

Do not promote these thresholds to `stable/0.1` until the in-game checks pass.
