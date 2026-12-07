# Release acceptance · draft 0.1

For each requirement record reference build, input hash, units, preconditions, exact actions, effective settings, part roles, output hashes, measurements, failure behavior, implementation build, tester and verdict. Preserve statuses for candidate, observed, specified, implemented, independently verified and owner accepted. Record unavailable tiers or unavailable evidence explicitly. A repeated label in a picker may be a compatibility alias.

## Example acceptance run

1. Use an original 20 × 30 × 40 mm block in a clean session. Measure its imported bounds. Apply known scale, then undo and re-import.
2. For an adapted box, change only the clearance setting. Compare two builds by sectioning through the same world coordinates. Measure the actual cavity offset on a flat face. Count components and identify the base and box independently of object names.
3. Export the intended parts. Decode STL dimensions as mm by explicit convention, re-import in the independent reader and slice. Check manifold edges, flipped normals, self-intersections, minimum wall, registration gaps, separate bodies and interference within the assembled mold.
4. Cancel once mid-generation and repeat after a failed input. Confirm the original master and prior successful result are recoverable. Repeat the accepted configuration after reopening the project.
5. Print representative tooling; measure the fit and seam and perform the intended casting or fixture test. Record stock, material, printer settings, photos, failure and corrective iteration.

For the first owner visual review, use one detailed sculpted candle master on both builds. Match scale, camera and input settings. Present the assembled mold, exploded halves, a section through the cavity and a close-up of the hardest release feature alongside the exported parts. Record the owner's verdict separately from slicer and physical results.

## Gate criteria

- **Discovery** — Every observed workflow, user control, default, input, output, manual stage and error has a row or an explicit unresolved disposition. Internal helpers can share a documented user-facing test. Every unreachable feature records version/tier and the verification boundary.
- **Software** — At least ten distinct masters per workflow. Include valid and deliberately difficult cases, with expected acceptance or actionable rejection established per case. A rejected valid case is a failure. Cover small/large scale, narrow neck, deep undercut, thin relief, coarse/dense triangulation and malformed inputs across the corpus.
- **Geometry** — Compare volume, bounding box, sections, minimum thickness, sampled bidirectional surface distance, cavity communication, clearances and part-removal path. Compare the same functional surfaces in the same coordinate system. Record sampling density and error bounds. Different tessellation can represent the same surface.
- **Calibration** — Calibrate tolerances with a known-distance coupon and the owner's printer/material. Proposed engineering starting values for simple digital primitives are 0.05 mm bounds error and 1% relative volume error. The owner and engineering lead set per-feature thresholds and a physical fit budget before declaring equivalence. Log timing and peak memory on identified hardware.
- **Physical validation** — For each family, document its physical use, including pour/demold where applicable, plaster absorption for slip casting, support/release for a fixture and fit for a shell. Record at least one representative physical run per family or explicitly disclose the validation gap to the owner.
- **Release** — Independently install, launch, load, generate, export, reopen, uninstall and update on a clean supported Windows machine. Verify signed artifacts, versioned migrations, recovery after a failed update, support intake, notices, privacy choices and a checkout-through-download test. Keep separate owner sign-offs for product function and original visual design.
