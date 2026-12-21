`PointLight2D` can draw its own light texture. A circle, a cone, a rectangle or a line, with a falloff curve and handles in the 2D editor, so you stop making a 256 x 256 `GradientTexture2D` for every light.

The default shape is the texture, as in stock Godot. A scene made before the property existed draws pixel for pixel as it did (checked against a build of the tree before the change, on Vulkan and OpenGL).

## Shapes

`PointLight2D.shape`:

| Shape | Properties | What it is |
|---|---|---|
| `SHAPE_TEXTURE` | `texture`, `texture_scale` | The light's texture, exactly as before. |
| `SHAPE_RADIAL` | `radius`, `inner_radius`, `falloff` | A circle: full brightness inside `inner_radius`, fading out to `radius`. |
| `SHAPE_SPOT` | `radius`, `inner_radius`, `cone_angle`, `cone_inner_angle`, `falloff` | A cone from the light's position along the node's +X axis (rotate the node to aim it). The edge is a smooth step from `cone_inner_angle` to `cone_angle`, both full angles in degrees. |
| `SHAPE_RECT` | `size`, `corner_radius`, `falloff_distance`, `falloff` | An emitting rectangle, a window or a screen. Full brightness inside `size`, fading out over `falloff_distance` beyond it. With a distance of 0 the edge is hard. |
| `SHAPE_LINE` | `length`, `width`, `falloff` | A capsule, tip to tip `length` by `width` across: a neon tube or a laser. Brightest along its middle line. |

Every shape also has `texture_size` (Low, Medium, High) and the usual `offset` and `height`. `texture_scale` is for the texture shape only: a shaped light is as big as its radius, size or length says, in pixels.

```gdscript
var torch := PointLight2D.new()
torch.shape = PointLight2D.SHAPE_RADIAL
torch.radius = 180
torch.inner_radius = 20
torch.shadow_enabled = true
add_child(torch)

var beam := PointLight2D.new()
beam.shape = PointLight2D.SHAPE_SPOT
beam.cone_angle = 40
beam.cone_inner_angle = 15
beam.radius = 500
beam.rotation = PI / 2   # points down
add_child(beam)
```

## The falloff curve

`falloff` is a `Curve`. Its x runs across the fade: 0 where the light is brightest, 1 where it ends. For a radial or spot light that is from `inner_radius` to `radius`, for a rectangle from the edge of `size` to `falloff_distance` beyond it, for a line from the middle line to half the `width`. Its y is the brightness, 0 to 1. Empty means the built in `(1 - x)^2`.

The curve is sampled 256 times, so a feature in it narrower than a texel is lost.

## How it works and what it costs

The node makes the light texture itself and hands it to the renderer like any other, so nothing about drawing changes. Shadows, blend modes, normal maps, `light_mask` and `light()` shaders work as for a textured light, on every renderer, and the cost per pixel is the same as a textured light's.

The texture is white and holds the shape in its alpha channel, stored as `LA8` (two bytes a texel), which is what Add, Sub and Mix all want.

- **When it is made.** Once, when the shape changes or the node enters the tree. A scene that sets six properties in a row makes one texture, and so does a handle drag (one per frame at most). A radial or spot light whose radius changes does not make a new texture at all, only a new scale.
- **Sharing.** Lights with the same parameters share one texture, counted and freed with the last of them. A radial or spot light's texture does not hold its radius, so any radius with the same softness shares it. A hundred radial lights of a hundred different radii add nothing to the texture memory.
- **Size.** About one texel to the pixel for a small light, up to `texture_size`: 128, 224 or 480 texels along the long side. A thin light gets at least 8 texels across it, up to eight times the cap along it. The sizes stop short of 256 and 512 on purpose: the renderer packs light textures into an atlas whose width is rounded up to a power of two after a 32 pixel border, so a 256 texel texture makes the atlas 512 wide and costs about four times the memory (1.1 MiB against 80 KiB, measured).
- **Time.** Measured in the editor build, a radial light's texture takes 0.2 ms at Low, 0.4 ms at Medium and 1.4 ms at High, and a rectangle or a line less. It is not made per frame.
- **Memory.** The `LA8` texture is 32, 98 and 450 KiB for a radial light at Low, Medium and High, the renderer's atlas holds a RGBA8 copy, and the atlas is shared by every light texture in the scene.

Edges are limited by the texture. A light larger on screen than its texture is scaled up, which blurs a hard edge by about a texel: a rectangle with no `falloff_distance` is as crisp as one texel in the pixel it covers. Choose a larger `texture_size` or a smaller light for that.

## Editor handles

Select a shaped light in the 2D editor to get handles:

| Shape | Handles |
|---|---|
| Radial | the radius (right), the inner radius (left, shown when above 0) |
| Spot | the radius (on the axis), the cone's edge (top, sets `cone_angle`), the inner cone (bottom), the inner radius (on the axis, when above 0) |
| Rect | the width (right), the height (bottom), both (corner), the falloff distance (left) |
| Line | the length (right end), the width (bottom) |

The outline of the shape is drawn behind them. A drag follows the editor's snapping, is one undo step, and a right click or the cancel key stops it. Dragging the radius under the inner radius pulls the inner radius in with it, and an edge of the cone under the inner cone does the same, both in the same undo step.

## Not done

The freeform `POLYGON` shape of the design (`webgpu_site/LIGHTING_2D_DESIGN.md` 6.2) is not built yet. Soft shadows from the area shapes are phase 3.

Class reference: `PointLight2D`. Tests: `tests/scene/test_light_2d_shapes.cpp` (the generated textures against formulas, the cache), `webgpu_tests/lighting_2d_shapes/run.sh` (the light footprints in a window, and the old scene against a baseline), `tests/light_2d_gizmos/run.sh` (the handles, with real drags).
