How the Box3D physics module is put together, for contributors changing it.

The module lives in `modules/box3d_physics/` and the vendored engine in `thirdparty/box3d/`. The module follows the layout of `modules/jolt_physics/`, and the Jolt module is the first place to look when deciding how a Godot behaviour should be reproduced. Compare any behaviour change against Jolt and GodotPhysics3D with a scratch project rather than trusting one engine.

## Layout

| Path | Contents |
|---|---|
| `register_types.cpp` | Installs Godot's allocator, assert and log hooks into Box3D (`b3SetAllocator`, `b3SetAssertFcn`, `b3SetLogFcn`), registers the server as `Box3D Physics` with default priority 1, and registers the project settings. |
| `box3d_physics_server_3d.{h,cpp}` | `Box3DPhysicsServer3D`, the `PhysicsServer3D` implementation. Owns the RIDs and forwards each call to the objects below. |
| `box3d_project_settings.{h,cpp}` | The `physics/box3d_physics_3d/*` settings, cached in static members and re-read on `settings_changed`. |
| `objects/` | `Box3DObject3D` (common base: a Box3D body plus its shape instances), `Box3DBody3D`, `Box3DArea3D`, `Box3DSoftBody3D` (stores state, does not simulate), `Box3DPhysicsDirectBodyState3D`. |
| `shapes/` | `Box3DShape3D` and one subclass per Godot shape type, plus `Box3DShapeInstance`. |
| `spaces/` | `Box3DSpace3D` (one Box3D world), `Box3DPhysicsDirectSpaceState3D` (queries and `body_test_motion`), `box3d_query_shape.{h,cpp}` (the query narrow phase). |
| `joints/` | `Box3DJoint3D` and the pin, hinge, slider, cone twist and generic 6DOF subclasses. |
| `misc/` | `box3d_common.h` (type conversion, `Box3DFilter`), `box3d_diagnostics.{h,cpp}` (unsupported-feature reports). |
| `SCsub` | Builds the Box3D sources as C17 (`-std=gnu17 -ffp-contract=off`, or `/std:c17` on MSVC), defines `BOX3D_DOUBLE_PRECISION` for `precision=double`, and on the web adds `-msimd128 -msse2` or `BOX3D_DISABLE_SIMD`. |

The Box3D version and the files extracted from upstream are recorded in `thirdparty/README.md`. When updating Box3D, also update the explicit source list in `SCsub`.

## Spaces and stepping

Each `Box3DSpace3D` owns one `b3WorldId`. World gravity is zero at creation and is then set from the space's default area when that area uses directional gravity. Point gravity and area overrides that differ from the world gravity are applied to each body as an extra force before the step. Friction is combined as the minimum of the two values and bounce as the clamped sum, as in Godot.

`Box3DSpace3D::step()` does three things:

1. `_pre_step()`: `flush_pending_shapes()`, refresh of area-dependent gravity and damping if the default area changed, kinematic target moves (`b3Body_SetTargetTransform`), forces for bodies that need them, and clearing the contact lists of awake contact-reporting bodies.
2. `b3World_Step(world, step, sub_steps)`.
3. `_post_step()`: body move events update the cached transforms, sensor events drive area enter/exit, and awake contact-reporting bodies collect their contacts.

Joints with only one body attach the other end to a static anchor body created lazily per space. The default area of a space has no Box3D body; it only carries the space's environment parameters.

## Shape instances

A Box3D shape is created on one body, and the local transform of the shape (scale included) is baked into its geometry. A Godot shape resource, by contrast, can be shared by many bodies with a different transform on each. The module bridges this with `Box3DShapeInstance`: one per (object, Godot shape) pair, holding the Box3D shape ids built for that pair (`built_shapes`) and any data those shapes reference (`owned_data`, for example a triangle mesh built with a non-identity transform).

Building is mostly deferred. Adding, transforming, enabling or disabling a shape on an object, or changing a body's scale, only calls `Box3DObject3D::shapes_changed()`, which queues the object on its space. `Box3DSpace3D::flush_pending_shapes()` then calls `commit_shapes()` on every queued object, which destroys and rebuilds all of that object's Box3D shapes and recomputes its mass with `b3Body_ApplyMassFromShapes`. The flush runs at the start of every step and at the start of every space query and `body_test_motion`, so queries never see stale geometry. Joints use the same queue (`enqueue_joints_changed`) because Godot configures joints one parameter at a time, and building after each one would build, and report on, half-configured joints.

Changing the data of a shape resource (a sphere's radius, a mesh's faces) is the exception: `Box3DShape3D::destroy()` makes every owner rebuild immediately, because Box3D mesh and hull shapes reference data that is about to be freed. Removing a shape destroys its Box3D shapes immediately as well.

## Collision filtering

Box3D's built-in filter is symmetric: two shapes collide only if each one's mask accepts the other's category. Godot's rules are one-directional: two bodies collide if either one's mask accepts the other's layer, areas monitor according to their own mask and `monitorable`, and collision exceptions apply to pairs.

So the built-in filter is made to always pass. `Box3DFilter::make()` sets the category bits to the Godot layer plus a high bit (`ALWAYS_BIT`, so the category is never zero) and the mask bits to all ones. Every shape enables custom filtering, and `Box3DSpace3D::_custom_filter()` makes the real decision by calling `Box3DObject3D::can_interact_with()` on the two owners (bodies: either mask matches and no exception; areas: `can_monitor()` in either direction).

Space queries use Box3D's query filter directly (`Box3DFilter::make_query()`, query mask against layer), and then apply exclusions, `collide_with_bodies`/`collide_with_areas` and pickability in the query callbacks.

## Areas

Areas are bodies whose shapes are Box3D sensors (`isSensor = true`, zero density, `updateBodyMass = false`), with sensor events enabled only while the area is monitoring or monitorable. Overlaps arrive as Box3D sensor begin and end events after each step and are queued for the area's monitor callbacks.

## Queries and the motion narrow phase

`Box3DPhysicsDirectSpaceState3D` uses Box3D's world queries (`b3World_CastRay`, `b3World_OverlapShape`, shape casts) for broad questions. Query shapes are built as `Box3DQueryShape`, a convex point cloud plus radius placed relative to a chosen origin; only convex Godot shapes can become query shapes.

Contact-producing queries (`collide_shape`, `get_rest_info`) and `body_test_motion` need contact points and depths, which Box3D's world queries do not return. `Box3DNarrowPhase::collide()` in `spaces/box3d_query_shape.cpp` computes them by calling Box3D's public `b3Collide*` manifold functions directly for each candidate shape: sphere, capsule and hull targets by shape-pair function, and mesh targets triangle by triangle.

`body_test_motion` runs in three stages, mirroring the Jolt module:

1. **Recover** (`_body_motion_recover`): up to `motion_queries/recovery_iterations` passes, each moving the body out of overlaps by `recovery_amount` of the penetration depth.
2. **Cast** (`_body_motion_cast`): sweeps each of the body's shapes along the motion to find the safe and unsafe fractions. Separation rays are handled here when `collide_separation_ray` is set.
3. **Collide** (`_body_motion_collide`): collects contacts at the unsafe position with the narrow phase above, deepest first.

## Unsupported-feature reports

Anything Box3D cannot do exactly must be reported with `Box3DDiagnostics::report_unsupported()` (or the `BOX3D_UNSUPPORTED` and `BOX3D_UNSUPPORTED_KEYED` macros in `misc/box3d_diagnostics.h`) instead of failing silently. The arguments are:

| Argument | Contents |
|---|---|
| `p_feature` | Short name, shown in quotes in the first line. |
| `p_attempted` | What the script or scene asked for. |
| `p_reason` | Why Box3D cannot do it, and what is done instead. |
| `p_details` | The requested values and the RIDs involved, enough to diagnose from a log. |
| `p_dedupe_key` | Key for printing once. Defaults to `p_feature`; include a RID in it to report once per object. |

The report adds the Godot and Box3D versions, the precision and the workaround line, and respects `diagnostics/report_unsupported_features`. Joints use `_report_dropped()` and `_report_default_only()`, which report only when a value differs from Godot's default, because the joint nodes set every parameter on creation.

## Validating changes

There is no automated test tier for the module. Changes are validated with headless GDScript scenes run under each engine and compared:

1. Make a scratch project with a `project.godot` that sets the engine:

   ```ini
   config_version=5

   [physics]
   3d/physics_engine="Box3D Physics"
   ```

2. Write a script extending `SceneTree` that builds the scene in `_initialize()`, steps for a fixed number of physics frames in `_physics_process()`, prints the values under test and calls `quit()`.
3. Run it with a native editor build, then change `3d/physics_engine` to `Jolt Physics` and `GodotPhysics3D` and run it again:

   ```bash
   bin/godot.linuxbsd.editor.x86_64 --headless --path <project> -s test.gd
   ```

Results should match within the differences described in [Box3D Differences from Jolt](Box3D-Differences-from-Jolt). Areas worth covering for any non-trivial change: rigid, kinematic and static bodies, every shape type, area monitoring and overrides, contact reporting, `CharacterBody3D` on floors, slopes and moving platforms, the space queries, joints with limits and motors, CCD, custom integrators, axis locks, `run_on_separate_thread`, and a randomised create/destroy/modify stress test. Build `precision=double` as well when touching type conversions in `misc/box3d_common.h`.

## See also

- [Box3D Physics](Box3D-Physics)
- [Box3D Feature Support](Box3D-Feature-Support)
- [Box3D Differences from Jolt](Box3D-Differences-from-Jolt)
- [Box3D Web and Threading](Box3D-Web-and-Threading)
- [Box3D upstream repository](https://github.com/erincatto/box3d)
