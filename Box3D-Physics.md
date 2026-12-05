Box3D is the default 3D physics engine in Godot WebGPU. This page explains what it is, how it is selected and how to switch away from it.

## What Box3D is

[Box3D](https://github.com/erincatto/box3d) is Erin Catto's 3D rigid-body physics engine, the 3D successor to Box2D. It is written in C17 and released under the MIT licence.

Godot WebGPU vendors Box3D in `thirdparty/box3d` and implements Godot's `PhysicsServer3D` on top of it in `modules/box3d_physics/`. It is a physics server, not a GDExtension with its own node types: the standard nodes (`RigidBody3D`, `StaticBody3D`, `AnimatableBody3D`, `CharacterBody3D`, `Area3D`, the joint nodes, `RayCast3D`, `ShapeCast3D`) and the `PhysicsDirectSpaceState3D` queries work with it as they do with any other backend.

| | |
|---|---|
| Engine name in project settings | `Box3D Physics` |
| Vendored version | Box3D 0.2.0, upstream commit `9e5a4cde862fba95ff19f096b79567f3ea6c01fd` |
| Module | `modules/box3d_physics/` |
| Project settings | `physics/box3d_physics_3d/*`, see [Box3D Project Settings](Box3D-Project-Settings) |

## How the engine is selected

The 3D engine is chosen by the project setting `physics/3d/physics_engine`. The available values in this fork are:

| Value | Engine |
|---|---|
| `DEFAULT` | Box3D Physics when the module is in the build, GodotPhysics3D otherwise |
| `Box3D Physics` | Box3D |
| `Jolt Physics` | Jolt, as in upstream Godot |
| `GodotPhysics3D` | Godot's built-in 3D engine |
| `Dummy` | No 3D physics |

Box3D registers itself as the default server with priority 1, higher than GodotPhysics3D, so `DEFAULT` resolves to Box3D.

**New projects.** A project created by the project manager, or an empty `project.godot` opened by the editor, is written with `physics/3d/physics_engine="Box3D Physics"`. A project whose `project.godot` already names an engine (recent upstream versions write `Jolt Physics` into new projects) keeps that engine. Only projects that leave the setting at `DEFAULT` switch to Box3D when opened in this fork.

## Switching engines

Jolt and GodotPhysics3D remain in the build. To use one of them, open **Project > Project Settings > Physics > 3D** and set **Physics Engine** to `Jolt Physics` or `GodotPhysics3D`, then restart the editor. The equivalent `project.godot` entry is:

```ini
[physics]
3d/physics_engine="Jolt Physics"
```

Nothing in a scene depends on which engine is selected, so switching back and forth is safe. The engine-specific settings (`physics/box3d_physics_3d/*`, `physics/jolt_physics_3d/*`) are separate and are not converted from one engine to the other.

To check which engine a running project uses, start it with `--verbose`. Box3D prints a line such as:

```text
Box3D Physics 0.2.0 initialized (single precision, 4 simulation sub-steps).
```

## Unsupported features

Box3D has no soft bodies, no cylinder or infinite plane primitive and no generic 6DOF joint. Where a scene asks for something Box3D cannot provide exactly, the module approximates it or ignores it and prints a warning once that names the feature, the values that were requested, the reason and the workaround (switching engines). See [Box3D Feature Support](Box3D-Feature-Support) for the full list and [Box3D Differences from Jolt](Box3D-Differences-from-Jolt) for the behaviour differences that are easy to notice.

If a project needs soft bodies or full 6DOF joints, select Jolt Physics.

## Status

- Validated natively by headless GDScript scenes run under Box3D, Jolt and GodotPhysics3D with matching results: rigid, kinematic and static bodies, every shape type, areas, contact reporting, `CharacterBody3D`, the space queries, the pin, hinge, slider and cone twist joints, continuous collision, custom integrators, axis locks, the separate physics thread and a randomised create/destroy stress test.
- `precision=double` builds compile and run (`BOX3D_DOUBLE_PRECISION`).
- The module compiles for the web and is linked into the web export templates. No automated test exercises 3D physics in a browser yet. See [Box3D Web and Threading](Box3D-Web-and-Threading).

## See also

- [Box3D Project Settings](Box3D-Project-Settings)
- [Box3D Feature Support](Box3D-Feature-Support)
- [Box3D Differences from Jolt](Box3D-Differences-from-Jolt)
- [Box3D Web and Threading](Box3D-Web-and-Threading)
- [Box3D Internals](Box3D-Internals)
- [Box3D upstream repository](https://github.com/erincatto/box3d)
