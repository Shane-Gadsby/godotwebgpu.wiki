Color grading controls on `Environment`, the ones Unity (URP/HDRP), Unreal and DaVinci Resolve users expect: lift, gamma and gain; shadows, midtones and highlights; a channel mixer; split toning; a colour filter, hue shift and vibrance; and eight curves.

## Overview

Before this, the only way to grade in Godot was to grade a screenshot in another tool and export a LUT. Now the grade lives in the scene: you can tweak it in the editor while you look at the game, and animate it (a hit flash, a mood that changes from area to area).

Grading is **display-referred**: it works on the image after the tonemapper, sRGB-encoded, where the Adjustments' brightness, contrast and saturation already work. Whenever a grading property changes, every control is baked into one 33×33×33 3D lookup table, which the renderer applies where it applies the colour correction LUT. So grading costs the same however many controls you use: one texture lookup per pixel.

To change the tone curve itself (midtone contrast, how shadows and highlights roll off) rather than grade the image after it, use the [Custom Tonemapper](Engine-Additions-Custom-Tonemapper).

Color grading works in Forward+, Mobile and Compatibility, natively and on the web (WebGPU). It is off by default, and a scene without it renders exactly as before.

## Properties

In the **Color Grading** group of the `Environment` inspector, below Adjustments:

| Property | Type | Default | Range | Effect |
|---|---|---|---|---|
| `grading_enabled` | bool | `false` | | Turns grading on. |
| `grading_color_filter` | Color | white | | Multiplies the image by this colour in linear light, like a coloured filter on the lens. |
| `grading_hue_shift` | float | `0.0` | -180 to 180 degrees | Rotates every hue. |
| `grading_vibrance` | float | `0.0` | -1 to 1 | Positive: saturates muted colours the most and leaves saturated ones mostly alone, gentler on skin than `adjustment_saturation`. Negative: desaturates the most saturated colours the most; `-1` removes almost all colour. |
| `grading_lift` | Color | black | | Raises each channel's black level towards this colour; white stays white. |
| `grading_gamma` | Color | white | | Bends each channel's midtones (the result is raised to `1 / gamma`); above 1 brightens. Black and white stay put. |
| `grading_gain` | Color | white | | Scales each channel; black stays black. |
| `grading_shadows`, `grading_midtones`, `grading_highlights` | Color | white | | Tints that multiply the shadows, midtones and highlights, chosen by luminance, in linear light. |
| `grading_shadows_start`, `grading_shadows_end` | float | `0.0`, `0.3` | 0 to 1 | Shadows apply fully below the start and fade out by the end. |
| `grading_highlights_start`, `grading_highlights_end` | float | `0.55`, `1.0` | 0 to 1 | Highlights fade in from the start and apply fully above the end. |
| `grading_channel_mixer_red`, `_green`, `_blue` | Vector3 | identity | -2 to 2 (or beyond) | Each output channel as a mix of the input red, green and blue (`x`, `y`, `z`), in linear light. Negative weights are allowed. |
| `grading_split_toning_shadows`, `_highlights` | Color | middle grey | | Soft-light tints for the darks and the brights; middle grey is neutral. |
| `grading_split_toning_balance` | float | `0.0` | -1 to 1 | Gives the highlight tint more of the image (positive) or the shadow tint (negative). |
| `grading_curve_master`, `_red`, `_green`, `_blue` | Curve | none | | Tone curves: input on X (0 to 1), output on Y. |
| `grading_curve_hue_vs_hue` | Curve | none | | Shifts each hue by `Y - 0.5` turns; `0.5` is neutral. |
| `grading_curve_hue_vs_sat`, `_sat_vs_sat`, `_lum_vs_sat` | Curve | none | | Multiply the saturation by `2 * Y` as a function of hue, saturation or luminance; `0.5` is neutral. |

For the hue curves, make the two ends equal: hue wraps around, so X = 0 and X = 1 are the same red. A curve left empty, or without points, does nothing.

From code, the same controls are set through `RenderingServer.environment_set_color_grading()` and the `environment_set_color_grading_*` functions next to it.

## Order

The controls apply in the order URP uses:

1. Color filter, channel mixer, shadows/midtones/highlights (in linear light).
2. Lift, gamma and gain.
3. Split toning.
4. Hue shift and the hue and saturation curves, then vibrance.
5. The master curve, then the red, green and blue curves.

Brightness, contrast and saturation (Adjustments) come before the grade, and `adjustment_color_correction`, if set, applies to the graded image.

## Example

A teal-and-orange look with a slight film curve:

```gdscript
var env: Environment = $WorldEnvironment.environment
env.grading_enabled = true
env.grading_split_toning_shadows = Color(0.35, 0.5, 0.6)
env.grading_split_toning_highlights = Color(0.65, 0.5, 0.35)
env.grading_vibrance = 0.2
env.grading_lift = Color(0.02, 0.02, 0.03)

var curve := Curve.new()
curve.add_point(Vector2(0.0, 0.03))
curve.add_point(Vector2(0.25, 0.2))
curve.add_point(Vector2(0.75, 0.82))
curve.add_point(Vector2(1.0, 0.97))
env.grading_curve_master = curve
```

A red hit flash, animated with a Tween:

```gdscript
func hit_flash() -> void:
	env.grading_enabled = true
	var tween := create_tween()
	tween.tween_property(env, "grading_color_filter", Color(1.0, 0.6, 0.6), 0.05)
	tween.tween_property(env, "grading_color_filter", Color(1, 1, 1), 0.3)
```

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Color grading | yes | yes | yes¹ | yes |

¹ Turning grading on turns on Compatibility's post-processing pass.

## Cost

One 3D texture lookup per pixel (the one the colour correction LUT uses) and 288 KB of video memory per `Environment` with grading on. Changing a property rebakes the table on the CPU: about 1.5 ms on a desktop with every control on, spread over the worker threads, or about 4.6 ms on one core, as in a web export without threads. Animating a control rebakes it every frame. Nothing while off.

## Limitations

- Grading clamps the image to the 0-1 range, as the colour correction LUT does: with HDR output, values above 1.0 are clipped while grading is on.
- The table is sampled with linear interpolation, so very sharp curves (a step) are softened over about 1/32 of the range. On a colour chart, each control is within 1 level (of 255) of the exact maths in Forward+ and on the web, and within 2-3 levels in Mobile and Compatibility.
- Mobile renders into a 10-bit buffer, so its grade shows that buffer's banding in the darks, as the rest of its post-processing does.

## See also

- [Engine Additions](Engine-Additions)
- [Film Grain and LUTs](Engine-Additions-Camera-Film-Grain-and-LUTs), for camera LUTs from a `.cube` file
- [Custom Tonemapper](Engine-Additions-Custom-Tonemapper), the tone curve the grade follows
