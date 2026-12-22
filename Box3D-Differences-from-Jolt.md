Behaviour differences you may notice when moving a project from Jolt Physics or GodotPhysics3D to Box3D, and why they exist.

Box3D implements the same `PhysicsServer3D` interface, so scenes and scripts run unchanged. The differences below come from what Box3D itself provides. For the complete per-feature list, see [Box3D Feature Support](Box3D-Feature-Support).

## Features Box3D does not have

| Feature | Jolt | GodotPhysics3D | Box3D |
|---|---|---|---|
| `SoftBody3D` | Simulated | Simulated | Inert, with a warning |
| `Generic6DOFJoint3D` limits | Any combination | Any combination | Mapped to a weld, ball or prismatic joint when the locked axes allow; otherwise not created |
| 6DOF motors | Linear and angular | Angular only | Ignored, with a warning |
| 6DOF springs | Supported | Not implemented | Ignored, with a warning |
| Debug contact points | Drawn | Drawn | Not drawn |
| `CylinderShape3D` | True cylinder | True cylinder | 32-sided prism |
| `WorldBoundaryShape3D` | Infinite plane | Infinite plane | 2000 m box |

If a project depends on one of these, select Jolt Physics; see [Box3D Physics](Box3D-Physics#switching-engines).

## Concave shapes on moving bodies

Box3D only generates contacts for triangle meshes (`ConcavePolygonShape3D`) and height maps (`HeightMapShape3D`) on static bodies. On a `RigidBody3D`, `CharacterBody3D` or `AnimatableBody3D` a warning is printed and collisions with such a shape are unreliable: some contacts happen (a ball can rest on an `AnimatableBody3D` triangle mesh) and others are missed (a triangle-mesh rigid body can fall through a floor), so don't depend on them. Use convex shapes, or several of them, for anything that moves.

A concave, height map or world boundary shape also cannot be used as the query shape of `intersect_shape`, `cast_motion`, `collide_shape`, `get_rest_info` or a `ShapeCast3D`.

## Contact depth and resting position

Box3D resolves contacts with a soft-step solver tuned by `simulation/contact_hertz`, `contact_damping_ratio` and `contact_speed`, and lets bodies rest almost exactly in contact. Jolt keeps a small penetration and a collision margin. A sphere of radius 0.5 dropped onto a `WorldBoundaryShape3D` at y = 0 rests at:

| Engine | Resting height of the sphere centre |
|---|---|
| Box3D | 0.4999 |
| GodotPhysics3D | 0.4900 |
| Jolt | 0.4839 |

Measured with the editor of this fork, headless, after 2 s at 60 ticks per second with default settings. Visual offsets tuned for Jolt (for example a character mesh lowered to touch the floor) may need adjusting.

## Damping

Box3D applies damping per sub-step as `v *= 1 / (1 + h * damp)`, where `h` is the sub-step length. Godot's formula, used by GodotPhysics3D, is `v *= 1 - damp * delta` per tick. Values are combined from bodies, areas and the default area exactly as Godot does; only the final formula differs. Bodies with low damping behave the same. Heavily damped bodies slow down somewhat differently.

## Scale on spheres and capsules

Box3D spheres and capsules can only be scaled uniformly. A non-uniform scale (for example `(1, 2, 1)` on a sphere) is replaced by the average of the three axes, with a warning. A sphere of radius 0.5 scaled `(1, 2, 1)` therefore behaves as a sphere of radius 0.667. Use a `ConvexPolygonShape3D` or a `BoxShape3D` if you need a stretched shape.

## Joint parameters

Box3D joints have no bias, softness, relaxation, restitution or damping parameters. Jolt ignores most of these as well, so a joint set up for Jolt usually behaves the same. Differences remain where Jolt does more:

- `SliderJoint3D` keeps only its linear limits.
- `Generic6DOFJoint3D` keeps only what fits a weld, ball or prismatic joint, as described in [Box3D Feature Support](Box3D-Feature-Support#generic6dofjoint3d).
- A hinge or slider limit with `lower == upper` becomes a weld joint.
- Hinge limits are clamped to ±0.99π.

## Constant angular velocity

A `StaticBody3D.constant_angular_velocity` (a turntable surface) is not supported. `constant_linear_velocity` (a conveyor belt) is.

## Project settings

Box3D has its own settings under `physics/box3d_physics_3d/`. Jolt's settings under `physics/jolt_physics_3d/` are not read, even those with the same name, and their values are not carried over. Differences in defaults that matter when migrating:

| Setting | Jolt default | Box3D default |
|---|---|---|
| `limits/max_linear_velocity` | 500 m/s | 400 m/s |
| Max angular velocity | `limits/max_angular_velocity` | No setting |
| Solver quality | `simulation/velocity_steps`, `simulation/position_steps` | `simulation/sub_steps` (4) |

`motion_queries/recovery_iterations`, `motion_queries/recovery_amount`, `simulation/allow_sleep`, `simulation/bounce_velocity_threshold` and `limits/world_boundary_shape_size` exist in both with the same defaults.

## Structural reasons

These are internal, but explain some of the behaviour above:

- **Shapes belong to one body.** A Box3D shape is created on a single body with its local transform baked into its geometry. The module therefore builds a separate Box3D shape for every (body, Godot shape) pair. Changing a shape's transform or a body's scale rebuilds all of that body's Box3D shapes, deferred until the next physics step or space query. Changing a shape resource's data rebuilds every body using it right away.
- **Layer and mask filtering is done in a callback.** Box3D's own filter is symmetric (both sides must accept each other), while Godot's is one-directional (either side may accept). Every shape passes Box3D's filter and a custom filter callback applies Godot's rules, including area monitoring and collision exceptions. The result is the same as in Jolt and GodotPhysics3D.
- **Areas are sensors on a static body.** Area overlap comes from Box3D sensor events.

See [Box3D Internals](Box3D-Internals) for details.

## See also

- [Box3D Physics](Box3D-Physics)
- [Box3D Feature Support](Box3D-Feature-Support)
- [Box3D Project Settings](Box3D-Project-Settings)
- [Box3D Internals](Box3D-Internals)
