`LightingEnvironment2D` holds the 2D lighting settings that belong to the whole picture, the way `WorldEnvironment` does for 3D, and two effects that need it: ambient occlusion of the ambient light, and volumetric light beams from `PointLight2D`. Both are off by default and cost nothing while they are off. A scene made before the node existed draws pixel for pixel as it did (checked against a build of the tree before the change, on Vulkan Forward+, Mobile and OpenGL).

## The node

Add a `LightingEnvironment2D` to a scene. Every `CanvasItem` in the same viewport follows it. Only one is active in a viewport: the first in the scene tree, as with `WorldEnvironment`. A second one does nothing, and its configuration warning says so (it warns too when neither effect is switched on). A `SubViewport` has its own environment, or none, and does not inherit the one of the viewport around it.

`CanvasModulate` stays the plain ambient colour. The node takes the settings that need more than a colour, and later phases of the 2D lighting plan (global illumination, tiled lights) add their settings to it, so nothing you set now moves.

## Ambient occlusion

`ambient_occlusion_enabled`, with `ambient_occlusion_radius` (48 px), `ambient_occlusion_intensity` (0.6) and `ambient_occlusion_power` (1).

The ambient term (the `CanvasModulate` colour) is multiplied by a factor that is 1 inside an occluder and, at a distance `d` outside one, `mix(1, pow(smoothstep(0, radius, d), power), intensity)`. A crate on a floor gets a soft contact shadow where no light reaches. It reads the viewport's signed distance field, so it needs `LightOccluder2D` nodes with `sdf_collision` on (the default), and the field is kept rendered while AO is on. Lights are added on top of the darkened ambient term, so a light still lights a surface fully: the AO does not fight the light.

Ambient occlusion applies only to a canvas that holds an enabled `LightOccluder2D` with `sdf_collision` and a polygon of its own. The world's canvas does. A HUD on its own `CanvasLayer`, with no occluders on it, is left alone, so a mana bar is not darkened where a wall of the world lies behind it on the screen. A layer with its own `CanvasModulate` and no occluders gets no occlusion either. If a game keeps the world's occluders on one layer and its sprites on another, it moves the occluders to the sprites' layer. There is no property for this: the rule is the canvas the occluders are on.

Items with the unshaded light mode, and a shader's `LIGHT_ONLY` items, are not darkened. The distance field is stored at `rendering/2d/sdf/scale` of the screen size (the default quarter), so a radius under a couple of its texels is blurred.

## Volumetric light beams

`volumetric_enabled` on the environment, and `PointLight2D.volumetric_intensity` (0 by default, which is no beam) on each light that should have one.

The beam fills the light's own texture area, is brightest at the light and falls off with the light's own curve, and ends at the shadows of occluders: a light behind a fence streams through the gaps. Give the light `shadow_enabled` for that. The beam is drawn at the light's `z_index` and tree position, so a node under or over the light orders it. It is lit by its own light only, never by another light or a `DirectionalLight2D`.

A beam's brightness is `volumetric_intensity` and nothing else: the light's `energy` does not change it. Set `PointLight2D.volumetric_use_energy` (off by default, so an old scene looks as it did) and the beam is also multiplied by the light's `energy`. It follows the energy live, so a flickering or fading light flickers and fades its beam with it, and a light at energy 2 draws a beam twice as bright as one at energy 1 with the same intensity.

For haze, set `volumetric_dust_texture` (a seamless `NoiseTexture2D` is the usual) with `volumetric_dust_strength` (0.5), `volumetric_dust_scale` (256 px per repeat) and `volumetric_dust_speed` (12, 4 px per second): the texture drifts through every beam and dims it where it is dark.

```gdscript
var env := LightingEnvironment2D.new()
env.ambient_occlusion_enabled = true
env.volumetric_enabled = true
add_child(env)

var lamp: PointLight2D = $Lamp
lamp.shadow_enabled = true
lamp.volumetric_intensity = 1.0
lamp.volumetric_use_energy = true  # the beam follows lamp.energy too
```

## Where it works

Forward+, Mobile, Compatibility and the web, with the same pictures (the checks compare every run on each). Nothing falls back or warns.

## What it costs

Measured at 1920x1080 on a GTX 1080 (15 shadow-casting lights, 60 occluders, 510 sprites), GPU time of the viewport:

| | Forward+ | Compatibility |
|---|---|---|
| without a `LightingEnvironment2D`, or with both effects off | 0.5 to 0.8 ms | 41 ms |
| ambient occlusion | +1.0 ms | +74 ms (mostly CPU time, probably the SDF pass) |
| volumetric beams from all 15 lights | +0.2 to 0.3 ms | +29 ms |

Off really is free: the engine without the node and with the node switched off give the same time. On Compatibility the signed distance field pass is probably expensive, so lower `rendering/2d/sdf/scale` if you use AO there. The web has not been measured yet.

## Where it lives

`scene/2d/lighting_environment_2d.*` (the node), `scene/2d/light_beam_2d.*` (the beam a light owns), `servers/rendering/canvas_lighting_environment_2d.*` (the settings the renderer reads, through `RenderingServer.viewport_set_canvas_lighting()`), the AO in both `canvas.glsl` and the beams through `RenderingServer.canvas_item_set_light_beam()`.

Class reference: `LightingEnvironment2D`, `PointLight2D`. Tests: `webgpu_tests/lighting_2d/run_native.sh` and `run_web.sh` (the AO profile against its formula, the contact areas, no AO with it off, one environment per viewport and the nearest one wins, beams against the light's falloff, beams stopped by an occluder, beams absent without the setting, the dust), `tests/scene/test_lighting_environment_2d.cpp`, and the cost bench `webgpu_tests/lighting_2d/bench/run_media_env.sh`.
