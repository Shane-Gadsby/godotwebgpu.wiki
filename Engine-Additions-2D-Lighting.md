Fixes and additions to Godot's 2D lights (`PointLight2D`, `DirectionalLight2D`): a count and a warning when lights are dropped, a choice of lights that does not depend on the order of the list, a `Lighten` blend mode, and two settings that repair behaviour of stock Godot. Every one of them leaves an existing scene as it was unless you switch it on, apart from the choice of lights past the per item limit. The plan for the rest of 2D lighting (light shapes, soft shadows, emission, global illumination) is `webgpu_site/LIGHTING_2D_DESIGN.md` in the source tree.

## How 2D lights are drawn

Each canvas item (a `Sprite2D`, a `TileMapLayer` quadrant, a `Control`) works out its own lighting in its own fragment shader. It uses at most **15** point lights. A canvas holds at most 256 lights in one render, 8 of them directional. Lights past a limit are not drawn, and stock Godot gives no sign of it.

## Seeing dropped lights

- `RenderingServer.get_rendering_info(RenderingServer.RENDERING_INFO_CANVAS_LIGHTS_DROPPED_IN_FRAME)`: how many lights were dropped in the last frame, summed over viewports. A light that reaches an item and is left out counts once for that item, and a light over the render's 256 counts once.
- The same number is the debugger monitor **Raster > Canvas Lights Dropped** (`Performance.RENDER_CANVAS_LIGHTS_DROPPED_IN_FRAME`), and `RenderingServer.viewport_get_render_info()` has it per viewport as `VIEWPORT_RENDER_INFO_LIGHTS_DROPPED_IN_FRAME` for the canvas type.
- The first time it happens, a warning names the position and size of the item, and how many lights reached it. It is printed once per run, on the web to the browser console as a warning.

Zero means the scene is within the limits.

## Which 15 lights

`rendering/2d/lighting/light_selection`:

| Value | Meaning |
|---|---|
| `Importance` (default) | An item that more than 15 lights reach keeps the 15 that matter most to it: brighter (`energy` times the largest channel of `color`), closer, and covering more of the item. The choice is stable from frame to frame, and the kept lights stay in list order. |
| `List Order` | The first 15 in the canvas's light list, as in stock Godot. |

An item with 15 lights or fewer is lit the same either way. Only a scene that was already dropping lights looks different, and it now drops the weakest. For the strongest lights to win on a very large item, split it: a light that reaches only a quarter of a sprite is judged against that quarter.

## Tiled lights: more than 15 lights on a pixel

`rendering/2d/lighting/tiled_lights` (off by default).

A canvas item draws at most 15 lights. With the setting on, the lights are found per screen tile instead of per item, so a big background under forty lights gets all forty.

- Each frame the engine cuts the screen into 16 by 16 pixel tiles (larger ones past 65 536 tiles, so a 4K or 8K target stays under 4.5 MiB) and lists, per tile, the lights that touch it, in light list order. A tile holds up to 64 lights. When more reach one tile, the least important are left out of that tile (importance is `energy` times the largest channel of `color`, times the light's area).
- The item no longer carries a list. The shader reads its pixel's tile and checks, for each light, the item's `light_mask` against the light's `range_item_cull_mask`, the item's z against `range_z_min` and `range_z_max`, and the item's `light_mask` against `shadow_item_cull_mask` (whether the light's shadow falls on it). So the lights that reach an item are the ones that reached it before, without the limit of 15.
- Volumetric beams keep their own path (a beam is lit by its light alone).
- `RENDERING_INFO_CANVAS_LIGHTS_DROPPED_IN_FRAME` counts, with the setting on, the (light, tile) pairs a tile could not hold. The warning reads "a screen tile is reached by more than 64 lights" and is printed once.
- Forward+, Mobile and the web (WebGPU) have it. Compatibility warns once ("tiled_lights is on, but the Compatibility renderer does not support tiled lights") and keeps drawing 15 lights per item.
- Off, every scene renders as before, bit for bit. On, a scene that never had more than 15 lights on an item renders the same pixels (the test fixture checks this on every scene of the tier), and one that did shows the lights it used to drop.

It costs one buffer read per light per pixel and the list build on the CPU every frame (it grows with the screen area the lights cover; about half a mebibyte of buffer at 1080p), so use it for scenes that need the lights. The shader code is a specialisation: a canvas with the setting off compiles none of it.

## Lighten

`Light2D.blend_mode` has a fourth value, `BLEND_MODE_LIGHTEN` (`RenderingServer.CANVAS_LIGHT_BLEND_MODE_LIGHTEN`). It takes, per colour channel, the larger of the light's contribution and what is under it. A torch can never make a surface brighter than the torch's own light, and three torches on the same spot still give no more than the brightest of them, where `Add` would add all three. It works in Forward+, Mobile, Compatibility and on the web.

## Order independent blend

`rendering/2d/lighting/order_independent_blend` (off by default).

Stock Godot blends each light into the item in turn, in list order, and the list follows the order the lights were created in. `Add` and `Subtract` commute, but `Mix` does not, so the picture changes with node order (godot#77889). With the setting on:

1. `Add` and `Subtract` lights apply first, in any order.
2. `Lighten` lights apply next, as the largest of them.
3. `Mix` lights apply last, as the average of their colours weighted by alpha.

A scene with only `Add` lights is the same with or without it. A single `Mix` light gives what it gave before when it came after the other lights in the old order.

## Directional lights and the item cull mask

`rendering/2d/lighting/directional_lights_use_item_mask` (off by default).

`DirectionalLight2D` lights every item whatever its `light_mask` and the light's `range_item_cull_mask` (godot#48757). With the setting on it follows the mask like every other light, so a character on its own light layer can be left out of the sun. Up to 8 directional lights are checked per item.

## Soft shadows that harden at the occluder

`Light2D.shadow_filter` has a fourth value, `SHADOW_FILTER_CONTACT` ("Contact Hardening (Soft)"), with two properties that only matter for it:

| Property | Default | Meaning |
|---|---|---|
| `shadow_source_size` | `0.0` | The light's radius in pixels (in the light's own units). `0` casts hard shadows. |
| `shadow_softness_max` | `64.0` | The widest the penumbra gets on each side of a shadow's edge, in pixels. It is also limited to 4 times `shadow_source_size`. |

The penumbra on each side of a shadow's edge is `source_size * (d_receiver - d_occluder) / d_occluder` wide, with both distances taken from the light along the axis of the shadow-map sector (the shadow map is one row of distances along the angle, four 90 degree sectors). So a floor next to a wall gets a sharp shadow and the shadow of a post fades out behind it. The PCF filters blur by one width everywhere.

How it reads the map: 7 reads (the middle one at the receiver itself) find the occluder nearest in depth to the receiver, with weights that fade in and out so the estimate has no steps, then the shadow test is integrated across the penumbra (8 intervals, each a ramp where it holds an edge, placed by a few bisection reads), which is exact for a window with one edge in it. A pixel with nothing in front of it, or whose whole search window is shadow, stops after the 7. There is no per-pixel noise: the penumbra is smooth. The nearest-in-depth occluder rather than the mean is deliberate: an occluder seen at an angle is nearer to the light on one side, and the mean over a wide window takes it for an occluder far in front of the receiver and softens a shadow that should be sharp (light leaking at contact). The filter crosses from one quarter of the shadow map to the next as a real penumbra does, so there is no seam on the diagonals.

- `DirectionalLight2D` has no distance to its source, so the contact filter draws `PCF13` on it.
- `shadow_filter_smooth` does nothing for this filter.
- Compatibility has no `textureGather`, so every read of two texels is two reads: it costs more and draws the same picture as Forward+ and Mobile, to a few levels.
- The `contact_*` runs of `webgpu_tests/lighting_2d/` measure the penumbra against this formula (within a texel of the shadow map), look for light in the umbra and shadow in the open, and check that the three older filters render exactly as before.

## Light shapes

`PointLight2D.shape` can be Radial, Spot, Rect, Line or Polygon, so a light needs no texture. The node draws the texture itself and hands it to the renderer like any other, so every renderer lights it the same way at the same cost, and lights with equal parameters share one texture.

The Polygon shape lights the area inside `polygon` fully and fades out over `falloff_distance` beyond it, by the `falloff` curve. The outline can be concave; one that crosses itself has holes where it overlaps. In the 2D editor drag a point to move it, drag the small handle in the middle of an edge to add a point, right click a point to remove it (three stay). Each is one undo step. The outline is in the node's coordinates plus `offset`, and shadows still start at the node.

The pixel checks are `webgpu_tests/lighting_2d_shapes` (also on the web, `run_web.sh`) and the handles are driven by `tests/light_2d_gizmos`; `webgpu_tests/lighting_2d/run_all.sh` runs every 2D lighting check.

## Emission

A sprite can make its own light: a lamp, a screen, the eyes of something in a dark cave. `CanvasTexture` has an **Emission** group, `emission_texture` and `emission_energy`, and canvas item shaders have an `EMISSION` output (a `vec3`) and `EMISSION_TEXTURE`. VisualShader has an **Emission** port on the canvas item fragment output.

The emission is added to the item's colour after all the lights and ignores `CanvasModulate`, so with black ambient and no lights an emissive sprite is still fully visible. It is faded by the item's alpha, so transparent texels do not glow. `EMISSION` starts as `emission_texture * emission_energy` (or `vec3(0.0)` without a map), and `fragment()` can read it, change it or set it from nothing. Values above 1 are brighter than white: with `use_hdr_2d` and glow on a `WorldEnvironment` they bloom, and without HDR 2D a `glow_hdr_threshold` below 1 does the same job.

It costs one texture sample on items that have an emission map and nothing on the rest. Items without emission draw the same pixels as before (the whole `lighting_2d` reference set is unchanged). It works on every renderer. Compatibility has no HDR 2D, so there it stays within 0 to 1 and glow is not available. On its own it does not light the neighbours: for that mark the item as an emitter in the global illumination below.

How it is wired: the emission map is texture binding 5 of the canvas batch set on Forward+, Mobile and the web (texture unit `max - 9` on Compatibility), with a batch flag (`BATCH_FLAGS_DEFAULT_EMISSION_MAP_USED`, bit 11) and the energy in the push constant (a uniform on Compatibility). `canvas_texture_set_emission_energy()` and `CANVAS_TEXTURE_CHANNEL_EMISSION` are the `RenderingServer` side.

The `emission_*` runs of `webgpu_tests/lighting_2d/` render eight swatches (an emission map, its energy, half of a map black, a shader, a shader over the map's default, a half transparent sprite, `EMISSION_TEXTURE`, and two controls, one drawn after the emissive ones) with and without emission, in the dark and under ambient and a light, and check that the picture changes by exactly the emission times the alpha over a swatch and by nothing anywhere else.

## Global illumination

Light that bounces: a glowing sprite lights the walls and floor around it, tinted by what it bounces off, with soft shadows behind walls and light that turns corners. It is screen space radiance cascades (the technique of the 2D GI demos): the items that matter are drawn into a capture of the viewport (`RendererRD::CanvasGI`, `canvas_gi_jfa.glsl`, `canvas_gi_cascade.glsl`), a jump flood builds a distance field of it, and each cascade sphere traces its ray interval on that field and merges the cascade above. The result is added to the items' direct light in `canvas.glsl`.

It is off by default and free while off: no capture, no passes, no textures, and the canvas shader keeps its old code (a specialisation bit, `use_gi`, bit 6 of `sc_packed_0`). A scene with GI off draws bit for bit what it did.

Turn it on with `rendering/2d/gi/enabled` (every viewport) or `LightingEnvironment2D.gi_enabled` (one viewport). Then:

- `CanvasItem.gi_mode` says what an item gives: `None` (nothing, the default), `Emitter` (sends out light, blocks none), `Occluder` (blocks by its alpha and sends back a little of its colour, `rendering/2d/gi/occluder_bounce`), `Both`.
- `CanvasItem.gi_emission_energy` (1) scales what an emitter sends out, and `gi_emit_color` (on) adds the item's own colour to its `EMISSION`, so a plain sprite set to Emitter glows. The `RenderingServer` calls are `canvas_item_set_gi_mode()` and `canvas_item_set_gi_emission()`.
- `LightingEnvironment2D.gi_bounce_strength` (1) scales the light the items take, and `gi_item_mask` (layer 1) decides which items take it: an item does when its `light_mask` shares a bit with it.
- An item takes it as `base_color * irradiance * strength`, added after its lights. Without a normal map the irradiance is the mean of cascade 0's four direction bins. With one each bin is weighed by the normal against a light direction at 45 degrees of height, scaled so a flat normal gives the mean. Unshaded and light-only items take none.
- `Light2D.gi_contribute` (off) makes a `PointLight2D` bounce with no item under it. Every `LightOccluder2D` blocks the bounce; `LightOccluder2D.gi_color` sets its surface colour and, by its alpha, how much it blocks (0: not in GI).

Settings (all `rendering/2d/gi/`): `resolution` (Full, Half, Quarter, Eighth; Half costs about 0.35 ms at 1080p on an RTX 4080 SUPER), `cascades` (2 to 6, 5), `quality` (Low, Medium, High: iterations per interval, and the bilinear fix on High) and `occluder_bounce`. On a phone (the `mobile` feature, or a web export in a phone's browser) it does nothing unless `allow_on_mobile` is on, since the probe measured about 10 ms there at quarter resolution. On Compatibility it warns once and does nothing.

How the items bind it: `gi_texture` is texture binding 10 of the canvas base set, cascade 0 of the viewport while its passes ran this frame and a black texture otherwise. A render with GI takes its base set from the uniform set cache (the texture belongs to the viewport and can change), a render without keeps the set on the render target as before. The items that take it carry `INSTANCE_FLAGS_GI` (bit 30), and in the capture the same instance data says what an item gives: `gi_mode` in bits 0 and 1, "emit its colour" in bit 2 and the energy as a float in `lights[1]`.

### Where it runs, and what it costs

| Platform | `rendering/2d/gi/enabled` default | When on |
|---|---|---|
| Desktop, Forward+ or Mobile renderer | off | runs: Half resolution, 5 cascades, Medium |
| Web in a desktop browser (WebGPU) | off | runs, same settings, about 0.4 ms a frame at Half in Chrome on an RTX 4080 SUPER in the probe |
| Phone: Android or iOS app, or web in a phone's browser (`mobile`, `web_android`, `web_ios` features) | off | nothing, unless `rendering/2d/gi/allow_on_mobile`; then it runs with the settings as they are, so set `resolution` to Eighth |
| Compatibility (and web without WebGPU) | off | nothing, one warning |

Cost, GPU milliseconds a frame (five cascades, Medium unless said). GTX 1080, 1280 by 720, scene of 12 emitters and 40 occluders, build queue job 52 (the passes with and without items taking the light cost the same, 0.76 ms: the consume step is below what can be measured):

| resolution | GTX 1080, 720p | RTX 4080 SUPER, 1080p, native (probe) | RTX 4080 SUPER, 1080p, Chrome (probe) |
|---|---|---|---|
| Quarter | 0.23 | 0.12 to 0.16 (4 cascades) | 0.16 (4 cascades) |
| Half | 0.76 | 0.35 | 0.40 |
| Half, High | 1.47 | 0.65 | 0.70 |
| Full | 3.79 | 1.5 to 1.6 (6 cascades) | 1.62 (6 cascades) |

The engine's own passes in Chrome on WebGPU (RTX 4080 SUPER, 1280 by 720, job 56): quarter 0.10 ms, half 0.22 ms, half High 0.42 ms, full 0.69 ms.

Bouncing lights and occluders cost nothing until used (GTX 1080, Forward+, GI Half): 40 occluders add 5.6% GPU and 18.9% CPU (0.107 to 0.127 ms), 300 occluders 24% GPU and 110% CPU (0.107 to 0.225 ms), and 12 lights with `gi_contribute` 9% GPU (0.77 to 0.84 ms). With GI off, those lights cost nothing measurable.

Phone: the probe measured 10.2 ms at Quarter with 4 cascades on a Razr 60 (Mali-G615), so it is an opt-in there; the engine's own passes on the same phone (Chrome, WebGPU, 1280 by 720, `webgpu_tests/lighting_2d_gi/run_bench_phone.mjs`) took 4.7 ms at Eighth, 7.6 ms at Quarter (the same at Low quality) and 20.9 ms at Half, so even Eighth is above what a phone can spare.

A `TileMapLayer` takes `gi_mode`, `gi_emission_energy` and `gi_emit_color` on the layer itself: the setters are virtual and the layer copies them to the canvas items of its quadrants (a tile map set to Occluder blocks light; before this it blocked none, the quadrants being items of their own).

The authoring guide, with the cost by resolution and the limits, is the manual page 2D global illumination (`tutorials/2d/2d_global_illumination.rst`). The limits that are still open: one canvas feeds the passes.

Limits: one canvas of a viewport feeds the passes (the last drawn with marked items); items of canvases drawn after it still take the light. Items that clip children, sit in a canvas group or read the screen texture are left out of the capture. The targets of a viewport that was freed with GI on are freed the next time any canvas renders.

The checks are `webgpu_tests/lighting_2d_gi/` (`run.sh` natively on Forward+, Mobile and Compatibility, `run_web.sh` in real GPU Chrome): the passes against the geometry of a single emitter and a thin wall, and the `consume_*` runs, which read the lit pixels of small receiver boxes against the shader's formula and the physics, the bounce strength, the item mask, a wall, the draw order and normal maps, and prove each can fail (`MUTATE=1`).

## Where it lives

The shared code is `servers/rendering/canvas_lighting_2d.{h,cpp}`: the choice of lights, the settings and the counts. `RendererCanvasRenderRD` (Forward+, Mobile and the web) and `RasterizerCanvasGLES3` (Compatibility) call it, and both `canvas.glsl` files carry the blend. The pixel tests are `webgpu_tests/lighting_2d/`, natively on all three renderers and on the web in real GPU Chrome.
