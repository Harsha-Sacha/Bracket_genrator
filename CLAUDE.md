# CLAUDE.md — NX Bracket Generator

## Minimal-token rules
- Never read/scan `bin/`, `obj/`, `.vs/` or folders outside this project.
- Concise, code-focused replies; no long summaries.
- No delivery folders, zips, licensing wrappers or installer scripts.
- After each code change/build: append 1–3 lines to `session.log`.
- Backups ONLY in `Backups/` inside this project folder (timestamped, no bin/obj/.vs/Backups) — never on the Desktop.
- Update `ARCHITECTURE.md` only when file paths or module roles change.

## v9 scope — Main / Support 1 / Support 2 via circular hole OR NX Point Constructor; ported plate method (no U-bend)
- Each input: `Pick Point...` only (`UFUi.PointConstruct`, temp point deleted; Ø from the row's box, default 10 mm).
  v17: Main = Select Edge (circular pin edge) + Flip Direction toggle (lug along ±aM); supports keep Pick Point.
- Auto +Z per input: face under the point (planar normal / cylinder axis) → `ProbeOutward`: AskPointContainment at
  ±0.2 mm along it (ring from hole R + 0.25) on the owning body; +Z = outside side (planar normDir if ambiguous).
- Master plane normal: Support 1 auto +Z → 3-point plane (oriented to S2/Main +Z, else ACS +Z) → ACS +Z (never WCS).
- v24 ACS: nS / aM are NEVER snapped (pads, collar, bores flush with the true face / pin; deviation only reported);
  leg / exit / sketch X axes = nearest ACS axis ⟂ (or projected into) the true plane (Core/AcsAlign). Component placed at
  ACS origin, identity. `src/BracketCoreLib` = standalone copy (own csproj) — do not edit it unless asked; keep
  BracketGenerator independent of it. Its `Engine/` folder (namespace BracketCoreLib.Engine) = the Core at v54 (synced on request) + `BracketGeneration` (UI-free MainForm Generate/Reset pipeline).
- v24 occupancy: micro-contact ≤ 25 mm³ with centroid inside a Main / Support pad zone (R + 2, ±(t + 2)) = contact;
  v39: ≤ 120 mm³ fully counted, all samples ≤ 2 mm above a Support face inside its zone = shallow seat contact;
  [OCCUPANCY-HIT] logs where every shared volume lies; v40: if all of it is outside every zone → through-plate relief notch
  (v44: buffered strip = raster union of disks step/2 + 1.25 mm around the hits, traced outline per loop, ≤ 200 mm; Support pads may be trimmed to r_hole + max(3.5, 0.7 r_hole), Main collar never),
  rebuild + re-check ≤ 2×; else blocks. v42: footprint by seeded flood fill (AskMinimumDist seed, ≤ 2000 calls); grid scan only
  confirms tolerable results.
- v43 Z fallback: when no Z keeps the support pads flat, a straight slanted web (sharp joints, no blends, EnginePlan.Slant) leans
  back from the collar rim until it clears the washer seats; foot ≥ Ri + 1. Otherwise the v31 placement as before.
- v50 stand-off: clashing plain Z → MainForm re-plans once with the clashing bodies (Plan(..., avoid)): 2-bend re-slope inside the
  plain zones, else (belly top + 3.0 > h) a 3-bend peaked web (StandGap 3.0, R_in 8/4, all bend zones in [Ro+1, sSup−1]); nothing
  fits → plain Z + v47 pocket as before. [STAND-OFF] log.
- v51: wrap web clash → rounded open edge notch through the web along aM (3 mm buffer, ≥ Ro+3, ≥ 3 mm before the bend zone, leg ≥ 2t,
  stiffness warning, [WEB-NOTCH]); relief retries stop when overlap drops < 5 %. Broad phase (component boxes via AskTransformOfOcc, self-calibrated; body AABB) before any kernel call.
- Main normal = its auto +Z (else support normal). ≤ 2° → Coplanar (|ΔZ| ≤ 0.5) or ParallelOffset;
  opposite → error; else Angled.
- Auto +Z probe samples only the annulus [innerR+0.3, padR−0.2]; planar normal from AskFaceProps.
- Hole Ø auto-detected at pick: spigot rising above the seat → hole = spigot Ø (passes through); else bore Ø; else box.
- Point on a cylinder OD (journal / spigot / boss) → cylindrical seat: pad tangent, +Z = radial outward; the cylinder
  is support, seat-body contact below z 0.1 or outside pad material is never a collision.
- UI never opens modal dialogs (Notify = status + banner; details to NX syslog only — never the Information/Listing window, no log box; footer progress bar; Undo = arrow icon); Generate/close always deactivate any active sketch.
- Creation = `Core/BracketEngine` (rebuild; `Plate/` + PlateBracketPipeline removed, reference folder never edited):
  M cylinder → collar (Ri = D_cyl/2) in the open axial span; planar → pad (Ri = hole R); Ro = Ri + 8 (0.5×Ø if Ø edited).
  Branch A |aM·nS| > 0.95: flat (h < 0.2) or Z (prism ∩ ribbon); Branch B: collar-plane web + flange, mitre cut.
  v30: bends never on M / support pads (Z run solve / angled lug slide + collar lift). NO U / C brackets, NO web tabs: single full-width bent sheet only.
  Blends R_in / R_in + t (best effort, warn), then bores Ri + 0.05. T = 8.0, built in the WORK part, names `_HHmmssfff`.
  Probe ±0.2 mm (ProbeOffset), ring from hole R + 0.25.
- v18: bracket = own NEW part (BracketPartBuilder: fully constrained dimensioned sketches → extrude/cut) added to the
  displayed assembly as a component at origin/identity. Interference = report only (never blocks / rolls back).
- Checks: S2 coplanarity (abort), auto +Z probe per input (skipped for points in air), empty-space only: clash vs workPart.Bodies + displayed part + loaded component occurrences inside
  beforeCreateMark → rollback + mark deleted; unloaded leaf components reported (not checked).

## Engineering rules
- In-process NXOpen DLL (net48, x64, C# 7.3); entry `Main` + `GetUnloadOption` → Immediately.
- NX refs from `%UGII_BASE_DIR%\NXBIN\managed` (Private=false). Current: NX2412.
- Use `NXOpen.UI` fully qualified (clashes with `BracketGenerator.UI` namespace).
- Form runs via `Application.Run` (modeless loop); `Hide()` before `SelectTaggedObject`, `Show()` in `finally`.
- Arc data via `UFEval.Initialize2/AskArc` only — never `NXOpen.Arc` on solid edges.
- Master plane = Support 1 center + resolved normal (see v8 scope). Local X → projected Support 2, Y = Z × X.
- Plates extrude along their own normal (support plate = free-space normal); stage reports → NX Listing Window.
- Occurrence bodies: probe points mapped occurrence→prototype via arc frames (edge vs edge.Prototype)
  before `AskPointContainment` on the prototype body.
- Generation inside one visible undo mark; roll back on exception; errors via `NXMessageBox`.
- Clash: `UF_MODL_check_interference` result 1 only (3 = touching, ignored), run inside the undo mark:
  any interference throws → bracket rolled back (empty-space only), clashing bodies highlighted.
- Assumes work part = displayed part and mm units (checked).
