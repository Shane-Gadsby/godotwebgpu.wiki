A tone curve you shape yourself, on `Environment`: `tonemap_mode` **Custom** (`TONE_MAPPER_CUSTOM`). Its five controls are those of Unreal Engine's Film tonemapper (slope, toe, shoulder, black clip, white clip), with the same meaning and the same defaults, so a look built in Unreal carries over by copying the numbers.

## Overview

Godot's other tonemappers are fixed curves (Reinhard, Filmic, ACES) or a curve with one contrast control (AgX). With Custom you set the contrast of the midtones and how the shadows and the highlights roll off separately.

The curve maps scene brightness (linear light, after exposure) to display brightness. On a logarithmic brightness axis it is a straight line through the midtones, joined smoothly to a **toe** in the shadows and a **shoulder** in the highlights. Mid grey (0.18) always comes out as 0.18, so shaping the curve changes contrast and roll-off without making the image brighter or darker overall.

With the defaults it is Unreal's default Film curve, a close match of the ACES film look: 0.18 gives 0.18, 1.0 gives 0.72, 4.0 gives 0.94, and white is reached at about 10.

The custom tonemapper works in Forward+, Mobile and Compatibility, natively and on the web (WebGPU). Nothing changes until you select it: the other tonemappers render exactly as before.

## Properties

In the **Tonemap** group of the `Environment` inspector, set **Mode** to **Custom**. The five Custom properties appear, and **White** is hidden: the curve has its own white point, set by the shoulder and the white clip.

| Property | Type | Default | Range | Effect |
|---|---|---|---|---|
| `tonemap_mode` | int | Linear | | `TONE_MAPPER_CUSTOM` (5) selects this curve. |
| `tonemap_custom_slope` | float | `0.88` | 0.01 to 1 | Midtone contrast: the steepness of the straight part, in output per tenfold of input brightness. Higher makes shadows darker and highlights brighter around a fixed mid grey; lower flattens the image. |
| `tonemap_custom_toe` | float | `0.55` | 0 to 1 | Shadow compression: how much of the output range the toe covers (it ends at output `1 - toe`). Higher gives deeper, more compressed shadows and lower midtones. |
| `tonemap_custom_shoulder` | float | `0.26` | 0 to 1 | Highlight compression: the output level where the shoulder takes over. Higher keeps highlights linear longer and makes them reach white sooner; lower rolls them off earlier and more gently. Very low values also start to pull mid grey down. |
| `tonemap_custom_black_clip` | float | `0.0` | 0 to 1 | At `0.0` the shadows approach black without reaching it. Above `0.0` the darkest values are crushed to pure black. Small values, up to about `0.05`, are typical. |
| `tonemap_custom_white_clip` | float | `0.04` | 0 to 1 | At `0.0` the highlights approach white without reaching it. Above `0.0` bright values clip to pure white at a finite brightness (about 10 with the defaults). |

`tonemap_exposure` applies before the curve as with every tonemapper. Set it first, so that mid grey objects look right, then shape the curve: the slope for overall contrast, the toe for the shadows, the shoulder and the white clip for the highlights.

From code on the server: `RenderingServer.environment_set_tonemap_custom(env, slope, toe, shoulder, black_clip, white_clip)`, with `RenderingServer.ENV_TONE_MAPPER_CUSTOM` passed to `environment_set_tonemap()`.

## Example

A punchy, high-contrast look with crushed blacks:

```gdscript
var env: Environment = $WorldEnvironment.environment
env.tonemap_mode = Environment.TONE_MAPPER_CUSTOM
env.tonemap_custom_slope = 0.98
env.tonemap_custom_toe = 0.6
env.tonemap_custom_shoulder = 0.3
env.tonemap_custom_black_clip = 0.02
env.tonemap_custom_white_clip = 0.04
```

A soft, low-contrast look that holds highlight detail:

```gdscript
env.tonemap_mode = Environment.TONE_MAPPER_CUSTOM
env.tonemap_custom_slope = 0.7
env.tonemap_custom_toe = 0.4
env.tonemap_custom_shoulder = 0.15
env.tonemap_custom_white_clip = 0.0
```

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Custom tonemapper | yes | yes¹ | yes² | yes |

¹ Mobile stores the scene with values only up to 2.0, so nothing brighter reaches the shoulder: with the defaults the brightest output is about 0.86, not white, as with every tonemapper on Mobile. Raise `tonemap_exposure` or the shoulder, or lower the slope, if highlights look dull.
² Applied in the scene shader, like Compatibility's other tonemappers.

In Forward+ the curve is within 1/255 of its mathematical definition, and a web export gives the same pixels as native Forward+.

## Cost

A few instructions per pixel (two `tanh` and one `log2` per colour channel), only while Custom is selected.

## Limitations

- It is a curve for standard (SDR) output: the result is clipped at 1.0, as with Filmic and ACES, so it does not use extra HDR headroom.
- It works on each colour channel separately, like Filmic. Very saturated bright colours therefore shift towards yellow or white as their channels reach the shoulder at different times. Unreal also desaturates slightly and works in a wider colour space; this curve does neither, so a look copied from Unreal can differ in saturated highlights.
- A camera-log LUT (`CameraAttributes`, see [Film Grain and LUTs](Engine-Additions-Camera-Film-Grain-and-LUTs)) replaces the tonemapper, so the custom curve is not used while one is set.

## See also

- [Engine Additions](Engine-Additions)
- [Color Grading](Engine-Additions-Color-Grading), which works on the image after the tone curve
- [Camera](Engine-Additions-Camera), for where the tonemapper sits in the processing order
