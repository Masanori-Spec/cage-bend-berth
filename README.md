# CageBendBerth

[配布ZIPをダウンロード](./CageBendBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Repair a small Blender deformation cage without disturbing protected sample points.**

For mock-up props and display shells, changing a lattice corner raises neighboring regions too. This offline planner answers a bounded design question: among explicitly allowed Z displacements for eight control points, which repair satisfies target height bands and preserves the current height of protected probes, at the lowest edit cost?

The six bundled scenarios contain only synthetic geometry. The main display-shell case repairs four of eight failed probe checks using two corner edits, preserving all four protected samples and all four locked base controls. Four ready examples include editable before/after Blender scenes. Two impossible examples remain HOLD.

## Run (Python 3.10+; standard library)
    python3 cage_bend_berth.py examples/display-shell.json my-plan.json

The output is a new JSON report; an existing file is never overwritten. READY means the exact finite model has a solution, not that an arbitrary real prop is safe. HOLD means no assignment within the stated domains and edit cap. Inspect before/after values and the effective bands. All supplied cases can be run individually.

## Input contract
- Schema: cage-bend-berth-v1. Name, exactly eight handles, 1–125 uniquely identified probes, max_edits (0–8). Use the example as a template.
- The cage is a unit cube centered at the origin, 2×2×2 lattice, LINEAR interpolation along all axes; both cage and mesh transforms are identity, strength 1, no vertex groups, shape keys or other modifiers, no outside probes.
- Handle order is lexicographic XYZ, 000,001,010,011,100,101,110,111. This is not Blender's point array order. Each handle has old (integer ticks, 1/64 Blender unit, range −24..24), choices (1–5 distinct integer ticks including old), positive integer weight 1–20, and locked boolean. Only listed candidates are allowed; locked retains old.
- A probe q is three integers 0..4, i.e. a rest-coordinate position (q/4 − 0.5). Each target band is an inclusive pair of integer Z-displacement numerators, in units of 1/4096 Blender unit, relative to the undeformed mesh (not incremental change from old).
- A protect probe uses band [0,0] as a sentinel; the program derives a single-point interval from its **baseline deformed** Z. It does not mean zero displacement. X and Y remain unchanged by this specific model.
- Objective, lexicographic: minimize the sum of weights for changed controls; then sum of absolute movement in ticks; then number of edited controls; then the ordered eight control values. A cap on changed controls is enforced. The search is exhaustive over the finite region, using safe nonnegative suffix bounds. Reported feasible leaves visited are not the total number of feasible solutions.

## Inspect in Blender 4.3.2
Open examples/native/display-shell.blend. Use the scene selector to switch Before and After; the base mesh and modifier remain editable, and each has its own cage. All 125 quarter-grid points are present; the boundary forms a mesh of 96 quads. The Probes object contains sample vertices with IDs in a custom property. Selected Shell object and cage wire display are visible in the viewport. The PDF overview uses measured evaluated lattice coordinates, not a captured viewport.

Generate a fresh proof from your spec and plan:
    blender -b --disable-autoexec --threads 2 --python-exit-code 8 --python blender_export.py -- examples/display-shell.json my-plan.json my-proof

The exporter checks that the report is identical to a freshly computed plan and refuses HOLD or a stale/altered report. Use a non-existent output directory. It produces cage-proof.blend and native-proof.json. It creates a complete **new demonstration** rather than automatically altering an existing scene. All simulated probe outputs and actual modifier-evaluated mesh positions are checked before saving. The separate replay script reopens the proof and rechecks metadata, original mesh, topology and measured values.

    bash tests/verify_release.sh /tmp/cage-bend-proof-new

Needs Blender 4.3.2 and Python with ReportLab for the full reproducibility replay. See VERIFICATION.md.

## Boundaries
Changing the selected sample's height is not a proof of shape quality, load-bearing, clearance, self-contact, normals, render appearance, animation, or tolerance of arbitrary geometry. More control points, B-spline/cardinal interpolation, rotated/scaled cages, influence groups, outside points and arbitrary non-quarter-grid positions are outside the model. User-entered constraints and choices need review. No real-world manufacturing or ergonomics claim, and no patent or absolute novelty claim. The workflow is distinct from TwistBerth (Simple Deform angular stations), ShellDatum (Solidify thickness/weights) and FollowerDatum (Copy Location recipes); this tool jointly repairs eight trilinearly coupled control displacements. No network or paid service required.

References: Blender [LatticePoint API 4.3](https://docs.blender.org/api/4.3/bpy.types.LatticePoint.html) and [Lattice modifier manual](https://docs.blender.org/manual/en/4.1/modeling/modifiers/deform/lattice.html). The documented modifier concept is established; this bounded workflow and synthetic fixtures are the deliverable. MIT.
