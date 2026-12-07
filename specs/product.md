# blendX desktop mold design requirements · draft 0.1

A maker starts with a master mesh, defines how the part will fill and release, generates printable tooling, inspects the assembly and exports individual parts. The release target is functional coverage of the observed reference build. Each requirement remains proposed until a test records its result. Reconcile the inventory whenever further controls appear.

| ID | Workflow | User outcome to demonstrate |
|---|---|---|
| M01 | Adapted silicone box | Build an enclosure around the master. Vary clearance, wall, base and split configuration and check silicone space and assembly. |
| M02 | Slip casting | Prepare a vessel, resolve its draw directions, choose foot and funnel variants, generate the mold-making tooling and distinguish printed tooling, plaster and final cast. |
| M03 | Silicone tray | Arrange single and repeated shallow masters with adequate spacing and an open pour. |
| M04 | Classic two-part silicone | Make complementary halves around an enclosed master with matched registration, a defined parting line and an accessible pour path. |
| M05 | Inner core | Locate and constrain a core inside the outer form. Measure the cast wall and demonstrate a core-removal sequence. |
| M06 | Direct printed mold, open base | Generate a directly printable cavity with a base opening and removable segments. |
| M07 | Direct printed mold, top funnel | Provide top filling, an accessible flow path and aligned separable parts. |
| M08 | Direct printed skin | Produce the staged thin-shell tooling and inspect local thickness, seams and opening. Establish its exact stage transitions by observation. |
| M09 | Fixture | Generate a support matched to the master and measure clearance, contact and release. |
| M10 | Protective shell | Build split protective tooling with configurable fit, seam closure and clearance around the master. |
| M11 | Multipart silicone | Split a complex master across independently removable sections and assemble the bases and registration features. |

## Shared functional scope

| ID | Tasks to specify and test |
|---|---|
| S01 | New/open/save/reopen project, import supported formats, STL unit ambiguity, scaling, orientation, origin, multiple masters and persistence. Enumerate actual accepted formats and units in discovery. |
| S02 | Inspect mesh health, holes and topology. Compare healing, decimation, sealing, undercut preview/removal, filling, hollowing and planter conversion. Preserve the original master for recovery. |
| S03 | Place straight, rotated and organic parting surfaces. Move, edit and remove them. Measure corresponding features on opposing parts. |
| S04 | Place and edit channels, casting inputs, funnels, grips, locks, pins, vents and bases where exposed. Exercise manual and automatic workflows. |
| S05 | Build grids and layouts, handle bed fit and orientation, inspect volume/material estimates and the assumptions behind them. Distinguish master, expendable material and reusable tooling. |
| S06 | Inspect overlays and measurements, basic/advanced controls, defaults, quality modes and per-workflow settings. Test undo, cancellation, failed generation and retry. |
| S07 | Test text/image marks and positioning, part naming, export selection, separate and grouped outputs as available. Re-import files and slice them at the intended units. |
| S08 | Discover help, setup, updater, account, trial, tier limits, connectivity and update behavior as ordinary users see them. Define independent equivalents and owner-approved commercial rules. |
| S09 | Discover manual tools, batch operations, project lifecycle, contextual commands, shortcuts and implicit states across an installed session. Record visible/hidden or internal-only disposition for each candidate. |

## Proposed product architecture

Owner direction: one installable Windows x64 application with a configured Blender workspace, original UI and protected original Python. First customer: candle maker. First physical test: classic two-part candle mold. Users should launch the application from its own shortcut without setting up Blender or installing an extension.

Prototype a branded distribution based on stock Blender with a source-available GPL-compatible workspace adapter. Use Blender for camera, selection, inspection and interaction. Trial an independently useful geometry program that reads ordinary meshes and a documented job format, runs headlessly, and writes parts and measurements. Keep its implementation independent of bpy and Blender internals. Evaluate distribution rights for the actual integration. Protect eligible original Python in the release build with a licensed, version-pinned PyArmor toolchain. Keep readable source and build inputs under version control. Decide the exact component boundary and source delivery before a customer release. A stand-alone viewport/engine remains an alternative if full proprietary control of the whole application becomes essential.

Trial Manifold for solid Booleans and trimesh/NumPy for independent offline measurement and QA. Keep master, parameters, units and schema version in the project. Run expensive operations in a cancellable worker. Commit outputs only after all required parts validate. Prove that the worker can complete a mold job independently. Measure memory, repair-induced drift, thin walls and behavior when the worker exits early.

Extensions are subsequent releases. A new mold type should declare supported master geometry, settings with units, stages, resulting part roles, validation and export mapping. Demonstrate this contract on the second implemented workflow before generalizing it.
