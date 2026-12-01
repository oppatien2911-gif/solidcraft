# SolidCraft Improved 0.53.0 — migration status

Branch: `migration/improved-0.53.0`
Base: fork `main` (source layout and API reviewed against the 0.53.0 line)
Status: initial source port committed; compile and runtime tests still required.

## Ported in this branch

### Batch Ground / Unground selection
Adds the engine command `occurrence.ground_selected`.

- Accepts explicit occurrence IDs (the UI/selection layer can pass the selected placements).
- Validates the complete set before mutating any occurrence.
- Deduplicates and sorts IDs.
- Default behavior: if any selected occurrence is free, ground all; otherwise unground all.
- Supports explicit `grounded: true|false`.
- Runs the assembly joint refresh once after changing the set.
- Returns changed IDs, resulting grounded state, moved occurrence names, and the standard solve report.
- Rejects ID 0, missing/inactive occurrences, linked occurrences that cannot be grounded, and an empty set.

Files changed:
- `crates/engine/src/cmd/component.rs`
- `crates/engine/src/schema/component.rs`
- `crates/engine/src/cmd/component_drag_tests.rs`

Tests added:
- mixed selection default toggle and explicit state
- duplicate ID de-duplication
- invalid ID fails before partial mutation

## Important implementation note

The command accepts occurrence IDs; it does not yet bind itself to the GUI selection. The next UI step is to add a context-menu/toolbar action that collects the selected occurrence paths, resolves them to occurrence IDs, and calls this command. Existing single-occurrence `occurrence.ground` remains unchanged.

## Legacy improvements not blindly copied

The 0.49.1 patch changes about 60 files and includes UI/engine behavior that overlaps with the newer 0.53.0 architecture. In particular, 0.53.0 already has:
- multi-document tabs
- linked component Edit in Place
- asynchronous file-operation queue, progress, cancellation and scratch-session execution
- occurrence drag, quick menu and navigation subsystems
- single-occurrence Ground/Unground and current Assembly/Joint system

Those upstream modules should be extended surgically, not replaced by 0.49.1 files.

## Parasolid X_T / X_B status

Direct Parasolid import is not implemented by this initial port.

The old `parasolid_open.rs` helper launches a bundled Python converter and produces STEP. That is a STEP bridge, not native Parasolid-to-B-rep import, and the later XT checkpoint explicitly says native decoder/Rust integration was not compiled or validated end-to-end.

The 0.53.0 IO path currently recognizes STEP/IGES plus the open-format CADIR codecs described in `crates/io/src/native_cad.rs`. Do not add `.x_t` or `.x_b` to `is_step_path()` until a real decoder/records adapter exists; otherwise the file can be routed into the wrong parser.

Next engineering gate for X_T:
1. Confirm a redistributable/licensed native Parasolid decoder is available for Windows x64.
2. Decode a real X_T fixture into CADIR/RecordsRead with body topology, units, transforms and component instances preserved.
3. Admit records through the 0.53.0 Import feature path.
4. Add unit tests for cylinder diameter, volume, repeated instances, rotated placements and malformed/unsupported entities.
5. Build and test GUI open → Measure → Save .sc → close → reopen → Measure on clean Windows x64.
6. Only then enable the X_T/X_B file filters.

## Validation state

The edits were committed to the migration branch through GitHub. No Cargo/Rust build was run in this chat environment, so these changes must be treated as **uncompiled** until CI or a local Windows/Rust build passes. Do not distribute a release binary yet.
