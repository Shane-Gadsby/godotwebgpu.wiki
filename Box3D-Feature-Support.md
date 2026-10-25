Which Godot 3D physics features Box3D supports, and how each one is mapped onto Box3D.

**Status legend:** *Supported* works as in GodotPhysics3D and Jolt. *Approximated* works, but Box3D builds something close rather than identical. *Partial* works with some options ignored. *Not supported* does nothing beyond the warning.

## Bodies

| Feature | Status | Notes |
|---|---|---|
| `RigidBody3D` | Supported | Mass, inertia, center of mass, gravity scale, friction, bounce, sleeping, axis locks, `lock_rotation`, freeze modes. |
| `StaticBody3D` | Supported | Constant linear velocity works (conveyor belts). Constant angular velocity is not supported, see below. |
| `AnimatableBody3D` and kinematic bodies | Supported | Moved to the target transform with Box3D's kinematic target, so they push rigid bodies with the right velocity. |
| `CharacterBody3D` | Supported | Uses `body_test_motion`, which the module implements itself. Floor detection, slopes and moving platforms are covered by the validation scenes. |
| Custom integrators (`custom_integrator`, `_integrate_forces`) | Supported | Gravity and damping are not applied to the body while the custom integrator is on. |
| Constant forces and torques | Supported | |
| Linear and angular damping, damp modes | Approximated | Box3D's damping formula, `v *= 1 / (1 + h * damp)` per sub-step, is used instead of Godot's `v *= 1 - damp * delta` per tick. Results match for small values and drift apart for heavily damped bodies. |
| Contact monitoring (`contact_monitor`, `max_contacts_reported`, `body_entered`) | Supported | |
| Continuous collision (`continuous_cd`) | Supported | Box3D's bullet mode: the body is swept against other moving bodies. Sweeps against static geometry are controlled by `simulation/continuous_collision`, on by default. |
| Sleeping | Supported | Controlled by `simulation/allow_sleep` and `can_sleep`. The space's sleep thresholds and sleep time are fixed by Box3D. |
| Collision layers and masks | Supported | Same one-directional rules as Godot: two bodies collide when either one's mask contains the other's layer. Implemented in a custom filter, see [Box3D Internals](Box3D-Internals). |
| Collision exceptions (`add_collision_exception_with`) | Supported | |
| Constant angular velocity on static or kinematic bodies | Not supported | Box3D surfaces can only move linearly along the contact (conveyor), not turn (turntable). Warning: *Constant angular velocity on static and kinematic bodies*. |
| Body user flags, per-body contact depth threshold | Not supported | Ignored with a plain `WARN_PRINT`, as in the Jolt module. |
| `SoftBody3D` | Not supported | The node stays inert: it neither simulates nor collides. Warning: *Soft body simulation*. |

## Shapes

| Shape | Status | Mapping |
|---|---|---|
| `SphereShape3D` | Supported | Box3D sphere. A non-uniform scale is replaced by the average scale, with the warning *Non-uniform scale on round shape*. |
| `CapsuleShape3D` | Supported | Box3D capsule. Same non-uniform scale rule as spheres. |
| `BoxShape3D` | Supported | Box3D hull. |
| `CylinderShape3D` | Approximated | Prism with `collisions/cylinder_hull_sides` sides (32 by default) inscribed in the cylinder, so the curved surface is very slightly smaller. |
| `ConvexPolygonShape3D` | Supported | Box3D hull, at most 128 vertices, 128 faces and 128 edges. Flat or collinear point sets get a thickness of 0.01 m on each side (warning *Flat convex polygon shape*). Point sets that still fail print *Convex polygon shape hull*. |
| `ConcavePolygonShape3D` | Partial | Box3D triangle mesh. Only collides on static bodies (see below). One-sided: `backface_collision` is not supported (warning *Back-face collision on concave polygon shapes*). |
| `HeightMapShape3D` | Approximated | Triangulated into a Box3D triangle mesh. Holes (NaN heights) are supported. Only collides on static bodies. |
| `WorldBoundaryShape3D` | Approximated | A box `limits/world_boundary_shape_size` wide (2000 m by default) and up to 200 m thick, lying under the plane. Objects outside that box fall off. |
| `SeparationRayShape3D` | Supported | Used only by motion queries (`CharacterBody3D`), as in Godot. No Box3D shape is built for it. |
| Concave or height map shape on a rigid, kinematic or character body | Not supported | The shape is built but Box3D generates no contacts for triangle meshes on moving bodies. Warning: *Triangle mesh collision on a moving body*. Use convex shapes on moving bodies. |
| Custom shape solver bias (`custom_solver_bias`) | Not supported | Ignored. Warning: *Custom shape solver bias*. |
| `PhysicsServer3D.custom_shape_create()` | Not supported | Returns an invalid RID with an error, as in the Jolt module. |

Shape scale comes from the node's transform. Boxes, hulls and meshes support any scale, including non-uniform; transforms with shear are baked into the hull points.

## Areas

| Feature | Status | Notes |
|---|---|---|
| Body and area monitoring (`body_entered`, `area_entered`, shape-index signals) | Supported | Areas are Box3D sensor shapes. |
| `monitoring`, `monitorable`, layers and masks | Supported | Same directional rules as Godot. |
| Gravity overrides, point gravity, gravity space override modes | Supported | |
| Linear and angular damping overrides | Supported | Combined with the body's damping before Box3D's damping formula is applied. |
| Priority | Supported | |
| Ray picking (`input_ray_pickable`) | Supported | |
| Wind parameters | Stored only | Godot only applies wind to soft bodies, which Box3D does not simulate. |

## Joints

Box3D has spherical, revolute, prismatic, weld and wheel joints. Godot's joints are mapped onto them as follows.

| Joint | Status | Mapping |
|---|---|---|
| `PinJoint3D` | Supported | Spherical joint. `bias`, `damping` and `impulse_clamp` are ignored at non-default values (warnings *Pin joint bias*, *Pin joint damping*, *Pin joint impulse clamp*). |
| `HingeJoint3D` | Supported | Revolute joint with limits and motor. Limits are clamped to ±0.99π. A limit with `lower == upper` becomes a weld joint. The motor's max impulse is converted to a max torque using the physics step. `bias`, limit `bias`, `softness` and `relaxation` are ignored at non-default values. |
| `SliderJoint3D` | Partial | Prismatic joint with linear limits; `lower == upper` becomes a weld. Every other slider parameter (softness, restitution, damping, angular limits) is ignored at non-default values (warning *Slider joint parameter*). |
| `ConeTwistJoint3D` | Supported | Spherical joint with cone and twist limits. A span of π or more leaves that limit off. `bias`, `softness` and `relaxation` are ignored at non-default values. |
| `Generic6DOFJoint3D` | Approximated | See below. |
| Joint `exclude_nodes_from_collision` | Supported | Implemented with collision exceptions. |
| Solver priority, velocity and position iteration overrides | Not supported | Warnings *Joint solver priority*, *Joint velocity iterations*, *Joint position iterations*. |

### Generic6DOFJoint3D

Box3D has no generic 6DOF joint, so the module picks the closest Box3D joint from the locked axes. An axis is locked when its limit is enabled with `lower == upper`, and free when its limit is disabled or `lower > upper`.

| Configuration | Box3D joint | Lost |
|---|---|---|
| All six axes locked | Weld | Motors and springs |
| All linear axes locked, at least one angular axis not locked | Spherical (ball) | Angular limits, motors and springs |
| Exactly one linear axis not locked | Prismatic along that axis, with its limits | Rotation is locked whatever the angular settings, motors and springs |
| Two or three linear axes not locked | None | The joint is not created at all |

Each loss prints a warning (*6DOF motors and springs*, *6DOF angular limits*, *6DOF rotation with a sliding axis* or *6DOF joint configuration*) that includes the approximation chosen, the dropped settings and all six axis limits. Per-axis softness, restitution, damping, force limit and ERP are ignored at non-default values. `angular_target_rotation` is stored so it reads back, but has no effect.

## Space queries

| Query | Status | Notes |
|---|---|---|
| `intersect_ray` (`RayCast3D`) | Supported | `hit_from_inside` is supported and returns a zero normal. `face_index` is returned for concave shapes. The `hit_back_faces` parameter is not read. |
| `intersect_point` | Supported | |
| `intersect_shape` | Supported | Convex query shapes only. |
| `cast_motion` (`ShapeCast3D`) | Supported | Convex query shapes only. Asking for rest info in the same call is not supported (warning *Rest info as part of cast_motion*), as in the Jolt module. |
| `collide_shape`, `get_rest_info` | Supported | Convex query shapes only. |
| `get_closest_point_to_object_volume` | Supported | |
| Querying with a concave, height map or world boundary shape | Not supported | The query returns no result. Warning: *Querying with a non-convex shape*. |
| `body_test_motion` (`move_and_collide`, `move_and_slide`) | Supported | Recovery, cast and contact collection are done by the module's own narrow phase. Tuned with `motion_queries/*`. |

## Other

| Feature | Status | Notes |
|---|---|---|
| `physics/3d/run_on_separate_thread` | Supported | |
| Multiple spaces (`World3D`, `SubViewport` with `own_world_3d`) | Supported | Box3D allows at most 128 worlds at a time, so at most 128 spaces. |
| `space_set_param()` | Not supported | No per-space equivalent; values other than the defaults print a warning. Use [Box3D Project Settings](Box3D-Project-Settings). |
| Debug contacts (**Debug > Visible Collision Shapes** contact points) | Not supported | Collision shapes are still drawn; contact points are not. Warning: *Debug contact visualization*. |
| `precision=double` builds | Supported | |

## Unsupported-feature warnings

Every *Not supported* or lossy *Approximated* case above goes through `Box3DDiagnostics::report_unsupported()`. It prints one `WARNING` per feature (for some shapes, one per shape) for the whole run, never once per frame. The message has this form:

```text
WARNING: Box3D Physics: 'Non-uniform scale on round shape' is not fully supported.
  Attempted: A sphere or capsule shape was built with a scale that differs between axes.
  Reason: Box3D spheres and capsules can only be scaled uniformly, so the average scale is used instead.
  Details: shape={radius=0.500000} combined_scale=(1.000000, 2.000000, 1.000000)
  Environment: Godot 4.8-dev (custom_build), Box3D 0.2.0, single precision.
  Workaround: change 'physics/3d/physics_engine' in the project settings to 'Jolt Physics' or 'GodotPhysics3D' to use this feature. This message is shown once.
```

The *Details* line contains the values that were requested (body, shape or joint RIDs and parameters), so a log is enough to find what caused it. To silence these warnings, set `physics/box3d_physics_3d/diagnostics/report_unsupported_features` to `false`.

## See also

- [Box3D Physics](Box3D-Physics)
- [Box3D Differences from Jolt](Box3D-Differences-from-Jolt)
- [Box3D Project Settings](Box3D-Project-Settings)
- [Box3D Internals](Box3D-Internals)
