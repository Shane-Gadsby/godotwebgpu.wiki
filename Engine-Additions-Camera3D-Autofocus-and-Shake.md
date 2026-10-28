`Camera3D` can focus by itself, like a real camera's autofocus, and move as if held by hand, with optional image stabilization. Both only change the camera, not how anything is rendered, so they work identically in Forward+, Mobile, Compatibility and on the web.

Part of [Camera](Engine-Additions-Camera).

## Autofocus

Autofocus changes the focus of the camera's **Attributes**: the `frustum_focus_distance` of a `CameraAttributesPhysical`, or, for `CameraAttributesPractical`, the near and far blur distances and their transitions, which move together around the focus point so the sharp zone keeps its depth, as a real lens's depth of field does.

In the inspector, under **Autofocus**:

| Property | Default | Effect |
|---|---|---|
| `autofocus_mode` | Manual | `AUTOFOCUS_MODE_MANUAL` (off), `AUTOFOCUS_MODE_SINGLE` (AF-S: focuses each time you call `autofocus_trigger()`, then holds) or `AUTOFOCUS_MODE_CONTINUOUS` (AF-C: keeps the subject in focus every frame). |
| `autofocus_target` | empty | A `Node3D` to track. Its distance along the camera's view axis is the focus distance. Takes priority over the points. |
| `autofocus_points` | `(0.5, 0.5)` | When there is no target: screen points (0 to 1, Y down, `(0.5, 0.5)` is the center) where the camera measures distance with a physics ray. With several points, the nearest hit wins, like zone autofocus. |
| `autofocus_collision_mask` | `1` | The physics layers the rays see. Use it to keep glass, triggers or the player's own body from taking focus. |
| `autofocus_time_constant` | `0.1` | How fast focus moves, in seconds: the remaining error drops to 37% each time constant, 95% after three, at any frame rate. Focus moves evenly in diopters (1 / distance), so 1 m to 2 m takes as long as 2 m to infinity. |
| `autofocus_hunting` | `0.0` | `0.0` approaches smoothly (phase-detect style). Above 0, the lens overshoots by that fraction and settles back, the "hunting" of contrast-detect autofocus. |

Signals: `focus_acquired(distance)` when the subject is sharp (within a quarter of the depth of field), and `focus_failed` when there is nothing to focus on. `get_autofocus_distance()` and `is_autofocus_acquired()` give the current state.

Autofocus also runs in the editor, so the camera preview shows it. Saving the scene saves the values you typed, not where autofocus happened to be. Switching back to Manual leaves the focus where autofocus put it.

```gdscript
@onready var cam: Camera3D = $Camera3D

func _ready() -> void:
	cam.attributes = CameraAttributesPhysical.new()	# Its own resource per camera.
	cam.autofocus_mode = Camera3D.AUTOFOCUS_MODE_SINGLE
	cam.autofocus_points = PackedVector2Array([Vector2(0.5, 0.5), Vector2(0.35, 0.5), Vector2(0.65, 0.5)])
	cam.autofocus_time_constant = 0.15
	cam.focus_acquired.connect(func(d: float) -> void: print("Sharp at %.2f m" % d))

func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("half_press"):
		cam.autofocus_trigger()
```

**Limits:**

- Autofocus writes into the attributes resource, so cameras sharing one resource share its focus. Give each autofocusing camera its own (or enable **Local to Scene** on the resource).
- Ray points need physics on the main thread, so they do not work with **Physics > 3D > Run on Separate Thread**; a target node always works.
- With `CameraAttributesPractical` and only far blur enabled, the focus is taken at half the far distance; with only near blur, the far limit is at infinity.
- You only see the result with depth of field, which each renderer supports as before (not in Compatibility).

**Cost:** one physics ray per point per frame while measuring; a target node costs nothing.

## Handheld shake and stabilization

Under **Handheld Shake**, `shake_enabled` makes the camera move as if held by hand: small rotations and position wobble plus a slow breathing sway.

The node's own transform does not change, so gameplay code, parenting and physics keep working. Only the rendered view, `get_camera_transform()` and picking (`project_ray_normal()` and the other projection methods) include the shake, so picking matches what is rendered. `get_shake_offset()` returns the offset applied this frame.

| Property | Default | Effect |
|---|---|---|
| `shake_enabled` | `false` | Turns it on. |
| `shake_preset` | Custom | Fills in every setting below for a typical way of holding or mounting a camera (see Presets). |
| `shake_rotation_amplitude` | `Vector3(0.3, 0.3, 0.15)` | Pitch, yaw and roll, in degrees RMS. |
| `shake_rotation_frequency` | `Vector3(2, 2, 1.5)` | Center frequency per axis, in Hz. Each axis is noise spread from half to twice its frequency. |
| `shake_position_amplitude` | `Vector3(0.002, 0.002, 0.001)` | Along the camera's local X, Y and Z, in meters RMS. |
| `shake_position_frequency` | `Vector3(1.5, 1.5, 1.5)` | Center frequency per local axis, in Hz. |
| `shake_breathing_amplitude` | `0.15` | Slow pitch sway from breathing, in degrees RMS. |
| `shake_breathing_frequency` | `0.25` | Breathing rate in Hz (0.25 Hz = 15 breaths a minute). |
| `shake_stabilization` | `0.0` | Image stabilization, `0.0` to `1.0`: removes that fraction of the shake above about 0.5 Hz, and less of the slower sway, like optical or in-body stabilization. |
| `shake_scale_with_focal_length` | `true` | On (physical): amplitudes are angles, so a telephoto (small field of view) shows more shake, as on a real camera. Off: the shake keeps its on-screen size when zooming (amplitudes as seen through a 50 mm full-frame lens). Position shake is not affected. |
| `shake_seed` | `0` | The shake is deterministic: cameras with the same seed and settings shake the same way. |
| `shake_visible_in_editor` | `false` | Shows the shake in the editor's camera preview (see below). |

The defaults are a camera held in two hands while standing.

### Presets

**Preset** (`shake_preset`) fills in every shake setting (amplitudes and frequencies of all axes, breathing, stabilization and Scale With Focal Length; not the seed or Enabled) for a typical way of holding or mounting a camera. Change any of them afterwards and the preset switches to **Custom**, keeping the values, so a preset is a starting point. A new camera starts on Custom with the default values above.

Rotation is pitch / yaw / roll in degrees RMS, position right / up / back in meters RMS. Every preset has Scale With Focal Length on.

| Preset | Rotation (deg RMS) @ Hz | Position (m RMS) @ Hz | Breathing | Stabilization | Based on |
|---|---|---|---|---|---|
| Custom | your values | | | | |
| Handheld | 0.12, 0.12, 0.06 @ 3, 3, 2.5 | 0.001, 0.001, 0.0005 @ 0.5 | 0.1° @ 0.25 Hz | 0 | A camera held still, as for a photograph: the hand-shake band of the CIPA image stabilization standard, slow standing sway, resting breath |
| Handheld Stabilized | as Handheld | as Handheld | as Handheld | 0.8 | Handheld with a lens or in-body stabilizer: the hand-shake band drops to about a fifth |
| Handheld Walking | 0.8, 0.6, 0.5 @ 2, 1, 1 | 0.008, 0.012, 0.005 @ 1, 2, 2 | 0.15° @ 0.4 Hz | 0 | Pitch and vertical bob at the step frequency (about 2 Hz); yaw, roll and sideways sway at the stride frequency, half of it |
| Running | 2, 1.5, 1.5 @ 2.8, 1.4, 1.4 | 0.015, 0.03, 0.01 @ 1.4, 2.8, 2.8 | 0.3° @ 0.7 Hz | 0 | The walking pattern at a running step frequency, larger, with fast breathing |
| Shoulder Rig | 0.15, 0.2, 0.2 @ 1.2, 1, 0.8 | 0.003, 0.003, 0.002 @ 0.8 | 0.12° @ 0.25 Hz | 0 | Braced on the shoulder: slow body sway instead of hand shake |
| Gimbal | 0.03, 0.03, 0.02 @ 0.5 | 0.004, 0.006, 0.003 @ 1, 2, 2 | none | 0 | A gimbal removes rotation (a slow drift remains) but not the walking bob, which passes through damped |
| Tripod in Wind | 0.03, 0.03, 0.01 @ 10 | 0.0002, 0.0002, 0.0001 @ 10 | none | 0 | No operator; a tripod vibrating at its resonance in a light breeze. Shows mostly on long lenses |
| Vehicle Mount | 0.3, 0.1, 0.3 @ 1.2, 8, 1 | 0.003, 0.01, 0.003 @ 1, 1.2, 1.2 | none | 0 | A camera hard-mounted on a car: body bounce, pitch and roll at the suspension's ride frequency, a yaw buzz from the wheels |

Each preset's recorded shake over two minutes matches its table values: RMS within 5% (breathing within 12%) and band centers within 10% on every axis.

```gdscript
$Camera3D.shake_enabled = true
$Camera3D.shake_preset = Camera3D.SHAKE_PRESET_HANDHELD_WALKING
$Camera3D.shake_breathing_amplitude = 0.3	# Out of breath: the preset becomes Custom, the rest stays.
```

Or by hand:

```gdscript
$Camera3D.shake_enabled = true
$Camera3D.shake_rotation_amplitude = Vector3(0.5, 0.5, 0.2)	# A nervous operator.
$Camera3D.shake_stabilization = 0.8	# ...with a stabilized lens.
```

### In the editor

The shake moves the camera preview (the 3D viewport's **Preview** and the Camera3D inspector preview) only with **Visible in Editor** (`shake_visible_in_editor`) ticked. By default the camera holds still in the editor so you can frame the shot, and does no shake work there. The running project always shakes while **Enabled** is on. Autofocus is not affected by this setting: it always runs in the editor.

### Cost and limits

A few sums of sine waves per frame on the CPU; nothing on the GPU.

- Works identically in every renderer and on the web.
- Not meant for XR cameras.
- Not yet tested together with physics interpolation.
- The shake moves the camera, so with [motion blur](Engine-Additions-Camera-Motion) on it blurs too, as a real handheld shot does.

## See also

- [Camera](Engine-Additions-Camera)
- [Motion Blur and Rolling Shutter](Engine-Additions-Camera-Motion)
