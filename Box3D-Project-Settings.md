The project settings that the Box3D physics module adds, under `physics/box3d_physics_3d/`.

These settings only take effect when `physics/3d/physics_engine` resolves to `Box3D Physics`. They are listed in **Project > Project Settings** under **Physics** once **Advanced Settings** is enabled. All paths below are relative to `physics/box3d_physics_3d/`.

## Simulation

| Setting | Type | Default | Description |
|---|---|---|---|
| `simulation/sub_steps` | int | `4` | Number of sub-steps each physics tick is divided into. More sub-steps give a more accurate and stable simulation at a higher CPU cost. Range 1-16, or greater. |
| `simulation/worker_threads` | int | `0` | Number of threads Box3D uses to step a space. `0` picks half the processor count, clamped to 1-8. Values above 0 are clamped to 1-32. Ignored in builds without thread support and in web exports, which always use one thread. Requires a restart. |
| `simulation/allow_sleep` | bool | `true` | Lets bodies that come to rest fall asleep. A single body can still be kept awake with `RigidBody3D.can_sleep`. |
| `simulation/continuous_collision` | bool | `true` | Enables continuous collision detection of moving bodies against static geometry. Continuous detection against other moving bodies is enabled per body with `RigidBody3D.continuous_cd`. |
| `simulation/contact_hertz` | float | `30.0` | Stiffness of contacts, in cycles per second. Higher values resolve overlap faster but can cause jitter. |
| `simulation/contact_damping_ratio` | float | `10.0` | Damping ratio of contacts. Lower values resolve overlap faster but more energetically. |
| `simulation/contact_speed` | float | `3.0` | Maximum speed, in m/s, at which overlapping bodies are pushed apart. |
| `simulation/bounce_velocity_threshold` | float | `1.0` | Minimum approach speed, in m/s, for a collision to bounce. Slower collisions do not bounce whatever the bounciness of the bodies. |

## Motion queries

These apply to `PhysicsBody3D.move_and_collide()`, `CharacterBody3D.move_and_slide()` and `PhysicsServer3D.body_test_motion()`.

| Setting | Type | Default | Description |
|---|---|---|---|
| `motion_queries/recovery_iterations` | int | `4` | Maximum number of iterations used to push the body out of whatever it overlaps at the start of the motion. |
| `motion_queries/recovery_amount` | float | `0.4` | Fraction of the penetration depth recovered in each iteration. Range 0-1. |

## Collisions

| Setting | Type | Default | Description |
|---|---|---|---|
| `collisions/cylinder_hull_sides` | int | `32` | Number of sides of the prism used in place of a `CylinderShape3D`. The prism lies inside the true cylinder. Range 8-32; Box3D hulls cannot have more than 32 sides here. Requires a restart. |

## Limits

| Setting | Type | Default | Description |
|---|---|---|---|
| `limits/world_boundary_shape_size` | float | `2000.0` | Size, in meters, of the box used in place of a `WorldBoundaryShape3D`. Very large values lose collision precision. Requires a restart. |
| `limits/max_linear_velocity` | float | `400.0` | Maximum linear speed of any body, in m/s. |

## Diagnostics

| Setting | Type | Default | Description |
|---|---|---|---|
| `diagnostics/report_unsupported_features` | bool | `true` | Prints a warning the first time something is requested that Box3D cannot do exactly, such as a soft body, a 6DOF joint configuration or a non-uniform scale on a sphere. See [Box3D Feature Support](Box3D-Feature-Support). |

## When changes take effect

The settings are read at startup and again whenever project settings change, but each value is used at a different moment:

| Settings | Used |
|---|---|
| `sub_steps`, `motion_queries/*`, `diagnostics/*` | On every step or query, so changes apply immediately. |
| `worker_threads`, `allow_sleep`, `continuous_collision`, `contact_*`, `bounce_velocity_threshold`, `max_linear_velocity` | When a physics space is created. The default space of a `World3D` is created at startup, so in practice these need a restart. |
| `cylinder_hull_sides`, `world_boundary_shape_size` | When the shape is built for a body. Restart so every shape uses the same value. |

## Settings from other engines

`physics/3d/run_on_separate_thread` is honoured by Box3D (the class reference for that setting says it only affects GodotPhysics3D, which is out of date). The Jolt settings under `physics/jolt_physics_3d/` have no effect on Box3D, even where a Box3D setting has the same name. The values are not copied when a project switches engine.

The space parameters that `PhysicsServer3D.space_set_param()` accepts (contact recycle radius, max separation, allowed penetration, default bias, sleep thresholds, sleep time, solver iterations) have no per-space equivalent in Box3D. Setting one to a non-default value prints an unsupported-feature warning; use the settings on this page instead.

## See also

- [Box3D Physics](Box3D-Physics)
- [Box3D Feature Support](Box3D-Feature-Support)
- [Box3D Web and Threading](Box3D-Web-and-Threading)
