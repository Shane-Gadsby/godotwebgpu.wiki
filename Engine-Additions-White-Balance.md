A white balance setting on `CameraAttributesPractical` and `CameraAttributesPhysical`: a color temperature in Kelvin and a green-magenta tint, with the meaning they have on a real camera.

## Overview

The temperature is the light the camera is balanced for. At the default, 6500 K, nothing changes. A lower value tells the camera the light is warmer than daylight, so it compensates by turning the image blue: at 3200 K a scene lit by tungsten light looks neutral, and a daylight scene looks blue. A higher value does the opposite, for overcast or shade, and turns a daylight scene orange.

The tint corrects a green or magenta cast that the temperature alone cannot. A positive tint compensates for a green light (fluorescent tubes, foliage bounce) and turns the image magenta; a negative tint turns it green. This is the direction and the -150 to 150 scale of the tint slider in Lightroom and most raw converters.

White balance works in Forward+, Mobile and Compatibility, natively and on the web (WebGPU), with or without physical light units.

## Properties

Both are in the **White Balance** group of the inspector, on the shared `CameraAttributes` base class, so `CameraAttributesPractical` and `CameraAttributesPhysical` both have them.

| Property | Type | Default | Range | Effect |
|---|---|---|---|---|
| `white_balance_temperature` | float (K) | `6500.0` | 2000 to 10000 | Color temperature of the light the camera is balanced for. |
| `white_balance_tint` | float | `0.0` | -150 to 150 | Green-magenta correction, 1/3000 Duv per unit (0.05 Duv at either end). Positive turns the image magenta. |

From code, `RenderingServer.camera_attributes_set_white_balance(camera_attributes, temperature, tint)` sets both on a camera attributes RID. Values outside the ranges are clamped.

As with exposure, a `CameraAttributes` on a `Camera3D` overrides the one on the `WorldEnvironment`, which is used by every camera without its own, including the editor viewport.

## Matching lights

The temperature is read on the same curve `Light3D.light_temperature` uses (with physical light units enabled). So a light set to a temperature, seen through a white balance of the same temperature, looks exactly like a default 6500 K light at the default white balance. To make a tungsten-lit interior look neutral, set the lights to 3200 K and the camera's white balance to 3200 K.

## How it works

- The light's color is taken on the Planckian (black body) locus at the given temperature, in CIE 1960 UCS, with the Krystek approximation `Light3D` uses. The tint moves it perpendicular to the locus by `tint / 3000` Duv, so the full range of ±150 spans ±0.05 Duv, the extent Unreal Engine's `WhiteTint` has at ±1.
- A von Kries chromatic adaptation in Bradford cone space maps that white onto the white of the same model at 6500 K and tint 0. Using the model's own 6500 K, rather than D65, is what makes the default exactly neutral.
- The CPU computes the three cone gains when the property changes. The tonemapper applies them in linear scene-referred color: after exposure, FXAA and the glow that is added before tonemapping, before the tonemapper itself. So white balance happens before the tonemapping curve, the way a camera balances the sensor's raw data before rendering the picture.
- At exactly 6500 K and tint 0 the step is skipped, so the default costs nothing and the image is identical to one without the feature.

Unreal applies its post-process white balance at the same point (CAT02 rather than Bradford, which differ little in this range); Blender's color management offers the same two controls.

## Limitations

- Values far from 6500 K (below about 2500 K) push saturated colors out of the sRGB gamut; they are clamped to zero before tonemapping.
- In Compatibility, the background of a `BG_CANVAS` environment is not white balanced (it is copied with the exposure only), unlike in Forward+ and Mobile.
- Auto exposure measures the scene before white balance, as before.

## Auto white balance

On Forward+ (and the web), `white_balance_auto` estimates the light's color from the frame and corrects it, with these manual settings applied on top as a bias. See [Exposure Automation](Engine-Additions-Camera-Exposure).

## See also

- [Camera](Engine-Additions-Camera)
- [Engine Additions](Engine-Additions)
