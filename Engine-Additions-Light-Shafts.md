Screen-space light shafts ("god rays"): when the sun is behind trees, a window frame or a cloud edge, the bright sky around it streaks towards the viewer, and whatever hides the sky cuts dark gaps into the streaks.

## Overview

The effect blurs the bright sky around the sun towards the sun's position on screen. Leaves, beams and buildings that hide the sky block it, so they cast the dark gaps between the shafts. It is much cheaper than volumetric fog and works in every renderer, but it only scatters light that is visible on screen.

Light shafts work in Forward+, Mobile and Compatibility, natively and on the web (WebGPU). They are off by default, and a scene without them renders exactly as before.

## Turning it on

Two switches, both needed:

1. On the `DirectionalLight3D` that is your sun, turn on **Light Shafts Enabled** (`light_shafts_enabled`, default `false`). If several lights opt in, only one of them is used.
2. On the `Environment`, enable the **Light Shafts** group.

## Properties

In the **Light Shafts** group of the `Environment` inspector:

| Property | Type | Default | Range | Effect |
|---|---|---|---|---|
| `light_shafts_enabled` | bool | `false` | | Turns the effect on. Off, nothing is computed. |
| `light_shafts_intensity` | float | `1.0` | 0 to 16 (or more) | Brightness of the shafts. At `1.0`, a pixel looking straight at the sun gets as much light again as the sky there. |
| `light_shafts_threshold` | float | `1.0` | 0 to 16 (or more) | Only sky brighter than this casts shafts (linear scene light before exposure and tonemapping, like glow's HDR threshold). Raise it to keep the shafts to the sun and its glare; lower it to let the whole sky cast them. |
| `light_shafts_decay` | float | `2.0` | 0.01 to 16 (or more) | How fast the shafts fade with distance. `1 / decay` is their mean length as a fraction of the frame height: `2.0` gives shafts about half the screen long, `0.5` shafts that cross the whole frame. |
| `light_shafts_tint` | Color | white | | Multiplies the shafts' colour, which is otherwise the colour of the sky that casts them. |

The quality is a project setting, **Rendering > Environment > Light Shafts > Quality** (`rendering/environment/light_shafts/quality`): Low (16 samples per pixel), Medium (32, the default) or High (64). The shafts look the same at every quality; lower qualities are slightly noisier and cheaper.

Shafts are measured in fractions of the frame, so they look the same at every resolution. They fade out as the sun leaves the frame (gone half a frame height past the edge) and are off while it is behind the camera.

From code: `RenderingServer.environment_set_light_shafts(env, enable, intensity, threshold, decay, tint)`, `RenderingServer.light_directional_set_light_shafts(light, enable)` and `RenderingServer.environment_set_light_shafts_quality(quality)`.

## Example

A forest at sunset:

```gdscript
$Sun.light_shafts_enabled = true            # The DirectionalLight3D.
var env: Environment = $WorldEnvironment.environment
env.light_shafts_enabled = true
env.light_shafts_threshold = 0.8            # The sky near the sun, not only the disk.
env.light_shafts_decay = 1.0                # Long shafts.
env.light_shafts_tint = Color(1.0, 0.85, 0.6)
```

The sky must be bright near the sun for anything to scatter: a `ProceduralSkyMaterial` or `PhysicalSkyMaterial` with a sun disk works out of the box. If you see no shafts, lower the threshold.

## How it works

It is the radial blur of Kenny Mitchell, "Volumetric Light Scattering as a Post-Process" (GPU Gems 3, chapter 13), reformulated so the result does not depend on the sample count or the resolution:

1. **Mask**, at a quarter of the frame's width and height: sky pixels (nothing drawn there) brighter than the threshold.
2. **Radial blur**: each pixel takes the mean of the mask along the line towards the sun, weighting each point by `exp(-decay * distance)`, distances in frame heights. Each sample is itself averaged along the line, so a small, bright sun is never missed between samples.
3. **Composite**: the result, times intensity and tint, is added to the scene's light before depth of field, motion blur, auto exposure, glow and tonemapping, so the camera effects treat it as real light.

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Light shafts | yes | yes¹ | yes² | yes |
| Cost | about 0.2 ms at 1080p on an RTX 4080 SUPER | similar | the passes plus the post-processing pass | about 0.07 ms at 1152x648 in Chrome |

¹ Mobile's frame tops out at about 2.0 in linear light, so very bright suns give weaker shafts than in Forward+.
² Single view only: multiview (XR) viewports have no shafts. The frame is clipped before the shafts see it, at about 30 in linear light with a 10-bit 3D buffer and otherwise at 1.0, so keep the threshold below that. Enabling the effect turns on Compatibility's post-processing pass, which changes the frame very slightly (at most 2/255) even when no light opts in.

## Limitations

- Only light **visible on screen** scatters: a sun hidden behind a wall, or sky outside the frame, casts nothing. For shafts from off-screen light, or inside fog, use volumetric fog (Forward+).
- Orthogonal cameras get parallel shafts along the sun's direction.
- Extremely bright suns can leave a faint fine pattern far from the sun; raise the quality or the threshold.

## See also

- [Engine Additions](Engine-Additions)
- [Bokeh and Glare](Engine-Additions-Camera-Bokeh-and-Glare), for lens flare, veiling glare and the diffusion filter
