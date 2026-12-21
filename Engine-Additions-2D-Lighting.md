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

## Where it lives

The shared code is `servers/rendering/canvas_lighting_2d.{h,cpp}`: the choice of lights, the settings and the counts. `RendererCanvasRenderRD` (Forward+, Mobile and the web) and `RasterizerCanvasGLES3` (Compatibility) call it, and both `canvas.glsl` files carry the blend. The pixel tests are `webgpu_tests/lighting_2d/`, natively on all three renderers and on the web in real GPU Chrome.
