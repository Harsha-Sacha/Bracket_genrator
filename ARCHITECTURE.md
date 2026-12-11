# ARCHITECTURE

## Layout
```
NX_BracketGenerator.slnx
src/BracketGenerator/
  BracketGenerator.csproj        net48 x64 class library, WinForms, NXOpen refs
  Program.cs                     NX entry (Main/GetUnloadOption), RunWithUndo (beforeCreateMark rollback), ShowError
  UI/MainForm.cs                 NX-style dialog: header strip; collapsible Mounting References (Main: Select Edge... | D_pin | Flip;
                                 Supports: Pick Point... | Hole Ø | status, cue glyphs); inline banner; bottom bar Generate | Undo arrow | Close;
                                 footer status + progress bar + input count. Logs to NX syslog only (no Information window, no log box)
  Core/Models.cs                 HoleData (Axis = auto +Z / pin side, SeatType Planar|Cylindrical|Edge, Flip → LugDir, DiameterOverride),
                                 LocalFrame, V3, BracketValidationException
  Core/SelectionService.cs       SelectCircularEdge (UFEval arc → P_M, aM, R_pin; pin side by on-axis containment);
                                 UFUi.PointConstruct point → HoleData; FaceAtEx (planar on-face / plane-only, or
                                 cylindrical seat with radial normal) → ProbeOutward sign; CoaxialCylinders (spigot/bore Ø)
  Core/PlaneAndSpaceValidator.cs ResolveNormal (S1 auto +Z / 3-point plane / WCS +Z), BuildFrame on Support 1
                                 (S2 offset abort), ProbeOutward (+0.2 mm containment ring from hole R + 0.25, seat face only)
  Core/BracketEngine.cs          from-scratch engine (t 8): Plan = M detection (pin-edge lug Ri = R_pin exact, Ro = R_pin + 8, depth t along LugDir /
                                 cylinder collar / planar pad, Ri, Ro = Ri + wall),
                                 support checks (nS1·nS2 > 0.99, offset < 0.5), Branch A (|aM·nS| > 0.95: flat h < 0.2 or
                                 2-bend Z = hull prism ∩ mitred ribbon) / Branch B (collar+web slab in collar plane ∪ support
                                 flange, mitre cut below support plane); R_in = clamp(floor½(min(t, ρmax − t/2)), t/2, t),
                                 R_out = R_in + t. Plain pads (bend zone ± R·tan(δ/2) + 1 mm off M pad and support pads SRo):
                                 Z = K bend after Ro, run shortened ([Z-EXIT] max pad clearance); single full-width sheet only (no tabs);
                                 Angled = lug slid along
                                 pin/cylinder (+ collar lift); no solution → original v22–v24 placement + warning (never blocks). Shared NX helpers: Boolean, EdgesOnLine, Blend
  Core/BracketPartBuilder.cs     NEW PART (own window) → ProfileSketch per profile (UF_SKET CSYS, fixed origin point,
                                 coincident/tangent, centre/vertex ΔH/ΔV, R/Ø dims → DOF 0, RunAutoDimension fallback)
                                 → extrude / intersect / unite / mitre cut → blends → bore extrude-cut → save →
                                 ref set MODEL (reused if the template has it; body only) → assembly shown again → AddComponent(MODEL, origin, identity);
                                 Remove (Reset: delete component, close part, delete .prt)
  Core/AcsAlign.cs               ACS alignment: Report (nS / aM kept true, deviation logged), SnapInPlane (leg u / exit u /
                                 sketch X → nearest ACS axis ⟂ / projected into the true plane), Frame (sketch CSYS)
  Core/ConvexHullMath.cs         2D convex hull of circles / points → line/arc loop
  Core/ClashChecker.cs           ContactZone (Main / S1 / S2 pad cylinders, from EnginePlan.Zones); Check: broad phase → UF interference →
                                 OccupiedSamples (hits + centroid, cap ≥ 25 mm³) → micro-contact ≤ 25 mm³ in a zone / shallow ≤ 120 mm³ within 2 mm of a Support face = contact, else block; [OCCUPANCY-HIT];
                                 VisibleSolids(region): component cull (cached prototype boxes × AskTransformOfOcc, layout self-calibrated
                                 on top-level; nested absolute vs parent-composed; unknown → cull only if all hypotheses miss) + body AABB;
                                 also used by FaceAtEx (region = picked point ± 50 mm, once per pick → LocalBodies, [PROBE] log)
src/BracketCoreLib/              standalone UI-agnostic library (own csproj, net48 x64, NX refs only; NOT referenced by BracketGenerator)
  BracketCoreLib.csproj          compile check only
  Engine/                        BracketGenerator Core at v54 (namespace BracketCoreLib.Engine; identical except the namespace)
  Engine/BracketGeneration.cs    UI-free Generate pipeline (= MainForm.OnGenerate): validate -> plane -> Plan -> Build part + component ->
                                 occupancy -> v50 stand-off re-plan -> relief loop -> remove if occupied; Reset, Cleanup, RunWithUndo
  BracketModels.cs               BracketException, ValidationResult (Passed/Code/Reason/Details), BracketParams, MountInput,
                                 SeatInfo, CylInfo, BendTangentEdge, ClashResult, LocalFrame, V3, Circle2/Seg2, BlendLine, Bore, BracketPlan
  SelectionHelper.cs             SelectCircularEdge/MainPinEdge, PickPoint, SupportSeat, SeatFaceAt, CoaxialCylinders, OnFace,
                                 FaceNormalAt, EdgeFaces (AskEdgeFaces), FaceEdges (AskFaceEdges), Neighbour, SampleEdge, Containment
  SpaceValidator.cs              ProbeOutward, ResolveNormal (ACS +Z), CheckCoplanar, BendTangentEdges, CheckBoltClearance,
                                 CheckBendTangentClearance, CheckFlatSpan, FootprintPoints, CheckInterference/OccupiedSamples/VisibleSolids
  AcsSketchBuilder.cs            AcsAlign (snap, PlaneFrame XY/YZ/ZX), ConvexHull, AcsSketchBuilder (UF_SKET on ACS frame, datum
                                 plane/axis, Hull/Polygon/Circle profiles fully constrained → DOF)
  SketchConstraintHelper.cs      Coincident/Horizontal/Vertical/Parallel/Perpendicular/Tangent/Collinear/EqualLength/EqualRadius/
                                 Concentric/Fixed/PointOnCurve; Linear (H/V/aligned/perp), Angular, Radial, Diameter, OffsetFromAnchor,
                                 Bind (expression RHS), CreateParameter, Finish (DOF + auto-dimension)
  BracketBuilder.cs              BracketPlanner.Plan (flat / Z / angled, ACS snap, bolt zone) + BracketBuilder (new part, extrude,
                                 boolean, blends, bores, MODEL ref set, AddComponentAtAcs, Remove)
```

## Data flow
1. NX runs `Program.Main` → `MainForm` (Application.Run).
2. Main → `SelectCircularEdge` (+ Flip); Support 1 / Support 2 → `SelectPointViaConstructor` → `FaceAtEx` → `ProbeOutward` → `HoleData` (+Z outward).
3. Generate → `ValidateDistinct` → `ResolveNormal` → `BuildFrame` → `BracketEngine.Plan` (report → Listing Window)
   → `BracketPartBuilder.Build` (new part + component) → `ClashChecker.Check(proto, occurrence)` = space occupancy gate
   (UF interference 1 confirmed by shared-volume grid sampling; contact only allowed; occupied ⇒ Remove + highlight) → Notify.
