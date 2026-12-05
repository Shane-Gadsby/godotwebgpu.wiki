A white balance setting on `CameraAttributesPractical` and `CameraAttributesPhysical`: a colour temperature in Kelvin and a green-magenta tint, with the meaning they have on a real camera. Lights and colours can be given a temperature on the same scale, so they match it: see [Lights that match the white balance](#lights-that-match-the-white-balance).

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

## Lights that match the white balance

The white balance, light temperatures and `Color.from_temperature()` share one model of the colour of a blackbody: the Planckian locus as approximated by Krystek (1985), the same one Filament uses. A light at a temperature, under a white balance of that temperature, renders like a 6500 K light under the default white balance. So a set lit with 3200 K tungsten lights looks right with the camera at 3200 K, and the daylight through the window turns blue, as it does on a real camera.

There are two ways to give something a temperature:

- **`Light3D.light_temperature_enabled`** (**Temperature Enabled** in the light's Light section, off by default). Turn it on and `light_temperature` tints the light, with or without physical light units. The tint keeps the light's luminance constant: changing the temperature changes the colour, never the brightness, so your exposure stays right when you swap a 5600 K light for a 3200 K one. Leave `light_color` white for the pure blackbody colour; any other `light_color` is multiplied in on top.
- **`Color.from_temperature(kelvin)`** returns the same colour, linear, for anything that is not a light: an emissive material, a swatch in your UI, a "color of this light" readout. Convert it with `.linear_to_srgb()` before assigning it to a colour property, since most of them (including `light_color` and `BaseMaterial3D.emission`) are sRGB-encoded.

```gdscript
# A tungsten key light and a daylight fill, camera balanced for tungsten.
$KeyLight.light_temperature_enabled = true
$KeyLight.light_temperature = 3200.0
$FillLight.light_temperature_enabled = true
$FillLight.light_temperature = 5600.0
$Camera3D.attributes.white_balance_temperature = 3200.0

# The same color on a lamp's emissive bulb.
$Bulb.material_override.emission = Color.from_temperature(3200.0).linear_to_srgb()
```

### `Color.from_temperature()`

`Color.from_temperature(kelvin, normalization = Color.TEMPERATURE_NORMALIZATION_LUMINANCE)` is a static method. The normalisation decides how bright the colour is:

| Normalisation | Result |
|---|---|
| `TEMPERATURE_NORMALIZATION_LUMINANCE` (default) | Rec. 709 luminance `1.0`, so the brightness never changes with the temperature. Channels may exceed `1.0` (red at low temperatures, blue at high ones). This is what `light_temperature_enabled` uses. |
| `TEMPERATURE_NORMALIZATION_MAX_CHANNEL` | The brightest channel is `1.0`, so temperatures far from 6500 K are darker. This is what a light uses with physical light units and `light_temperature_enabled` off. |

The temperature is clamped to 1000-15000 K, the range of the approximation. Channels that would be negative (blue below about 1900 K) are `0.0`. It is available from GDScript (and GDExtension); C# does not have it yet.

### Lights: what Temperature Enabled changes

`light_temperature` used to do nothing unless **Physical Light Units** (`rendering/lights_and_shadows/use_physical_light_units`) was on, and the inspector hid it otherwise.

- **Off** (default): exactly as before. Without physical light units the temperature is ignored; with them it tints the light normalised to its brightest channel, so temperatures far from 6500 K make the light darker.
- **On**: the temperature tints the light with or without physical light units, at constant luminance. With physical light units this switches that light to the constant-luminance tint, so its lumens or lux no longer depend on its colour.

Existing projects render unchanged. `Light3D.get_correlated_color()`, the light's editor gizmo and LightmapGI bakes follow the setting; VoxelGI and SDFGI use the colour the light renders with. It works in Forward+, Mobile, Compatibility and on the web: the tint is applied to the light's colour on the CPU, so every renderer sees the same light.

### 6500 K is not exactly white

The D65 white point lies slightly off the blackbody curve, so a 6500 K light is a touch magenta: `Color.from_temperature(6500.0)` is about `Color(1.044, 0.983, 1.036)`. Under a white balance of T, a light of T looks like that 6500 K light, not like a pure white one. For a perfectly neutral light, leave `light_temperature_enabled` off and the light white.

## How it works

- The light's colour is taken on the Planckian (black body) locus at the given temperature, in CIE 1960 UCS, with the Krystek approximation `Light3D` uses. The tint moves it perpendicular to the locus by `tint / 3000` Duv, so the full range of ±150 spans ±0.05 Duv, the extent Unreal Engine's `WhiteTint` has at ±1.
- A von Kries chromatic adaptation in Bradford cone space maps that white onto the white of the same model at 6500 K and tint 0. Using the model's own 6500 K, rather than D65, is what makes the default exactly neutral.
- The CPU computes the three cone gains when the property changes. The tonemapper applies them in linear scene-referred colour: after exposure, FXAA and the glow that is added before tonemapping, before the tonemapper itself. So white balance happens before the tonemapping curve, the way a camera balances the sensor's raw data before rendering the picture.
- At exactly 6500 K and tint 0 the step is skipped, so the default costs nothing and the image is identical to one without the feature.

Unreal applies its post-process white balance at the same point (CAT02 rather than Bradford, which differ little in this range); Blender's colour management offers the same two controls.

## Limitations

- Values far from 6500 K (below about 2500 K) push saturated colours out of the sRGB gamut; they are clamped to zero before tonemapping.
- In Compatibility, the background of a `BG_CANVAS` environment is not white balanced (it is copied with the exposure only), unlike in Forward+ and Mobile.
- Auto exposure measures the scene before white balance, as before.

## Auto white balance

On Forward+ (and the web), `white_balance_auto` estimates the light's colour from the frame and corrects it, with these manual settings applied on top as a bias. See [Exposure Automation](Engine-Additions-Camera-Exposure).

## See also

- [Camera](Engine-Additions-Camera)
- [Engine Additions](Engine-Additions)
