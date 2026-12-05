Two things that give a camera its character after the lens: the grain or noise of its film or sensor, and the LUT that turns its image into a look. Both are on `CameraAttributes`, so `CameraAttributesPractical` and `CameraAttributesPhysical` both have them, and both work in every renderer and on the web.

Part of [Camera](Engine-Additions-Camera).

## Film grain and sensor noise

Grain is modelled on real film stocks and sensors at the ISO you set, and it looks equally grainy at any resolution: a lower resolution shows weaker, coarser noise per pixel, as a smaller print of the same negative does. A new pattern is drawn every frame.

| Property | Default | Effect |
|---|---|---|
| `grain_enabled` | `false` | Turns grain on. |
| `grain_type` | Film | `GRAIN_TYPE_FILM`, `GRAIN_TYPE_FILM_MONOCHROME` or `GRAIN_TYPE_DIGITAL` (see below). |
| `exposure_sensitivity` | `100.0` | The ISO: film speed or sensor gain. Higher values give coarser, stronger grain or noise. |
| `grain_intensity` | `1.0` | Multiplier on the amplitude. `1.0` is the modelled amount at that ISO; `0.0` disables grain. |
| `grain_size` | `1.0` | Multiplier on the grain size (for Digital, the noise's structure). Larger grain keeps its contrast, so it is also more visible. |

`exposure_sensitivity` also sets the exposure when **Physical Light Units** are on. Without them it only drives the grain, and the inspector shows it while grain is enabled. So without physical light units you can raise the ISO for grain without changing the brightness.

### Grain types

- **Film** (default, the most realistic for a filmic look): colour negative film. Its granularity follows Kodak's published figures across film speeds (about 8 at ISO 100, 11 at ISO 400, 18 at ISO 3200), and it grows with the negative's density, so grain is strongest in the midtones and fades in deep shadows and, once tonemapped, in the highlights. Each dye layer grains partly on its own, giving the grain a little colour.
- **Film Monochrome:** the same model for black-and-white film, with no colour in the grain.
- **Digital:** sensor noise from a full-frame sensor: photon shot noise plus read noise, which dominates the shadows, per colour channel. As on a real camera it is invisible at low ISO and shows from about ISO 1600. With auto exposure on, auto exposure acts as sensor gain (auto ISO): a dark scene brightened by auto exposure gets noisier.

With `CameraAttributesPhysical` the grain size follows the sensor (`sensor_format`): a smaller sensor shows coarser grain relative to the frame, as smaller film formats do. `CameraAttributesPractical` assumes a 36x24 mm frame.

Grain is added in linear scene light after exposure and white balance, before tonemapping, so the tonemapper compresses it in the highlights as a print or a camera's tone curve does. In-camera noise reduction, if on, then smooths it (see [Finishing and Monitoring](Engine-Additions-Camera-Finishing-and-Monitoring)).

Starting points: ISO 400 Film for a subtle 35 mm look; ISO 3200 Film for a gritty one; ISO 6400 Digital with noise reduction for a night video look.

```gdscript
var attributes := CameraAttributesPractical.new()
attributes.grain_enabled = true
attributes.grain_type = CameraAttributes.GRAIN_TYPE_FILM
attributes.exposure_sensitivity = 400.0
$Camera3D.attributes = attributes
```

**Cost:** a few instructions per pixel in the tonemap pass, nothing while off. In Compatibility, grain turns on the post-processing pass.

**Limits:**

- With FSR 1.0 upscaling or SMAA, the grain is drawn at the 3D resolution and upscaled with the image.
- Not drawn in reflection probes or the viewport's debug draw modes.
- Mobile and Compatibility have no auto exposure, so no auto-ISO noise there.
- The pattern repeats every 256 frames.

## Camera LUTs

A LUT (look-up table) maps every colour to another, the way cameras apply a LUT to their monitoring or recorded image and grading tools apply a "look".

| Property | Default | Effect |
|---|---|---|
| `lut_enabled` | `false` | Applies the LUT. |
| `lut_texture` | none | The LUT, a `Texture3D`. A `.cube` file imports as one automatically. |
| `lut_input` | Display | What the LUT expects as its input (see below). |
| `lut_strength` | `1.0` | `0.0` to `1.0`: blends between the image without the LUT and the LUT's result, as grading tools do. |

### Display or camera log input

- **Display** (`LUT_INPUT_DISPLAY`): for creative or "look" LUTs made for Rec.709/sRGB images. The LUT takes the tonemapped image and returns the final one, so the Environment's tonemapper still shapes the highlights first.
- **Camera log** (`LUT_INPUT_ARRI_LOGC3`, `LUT_INPUT_SONY_SLOG3`, `LUT_INPUT_PANASONIC_VLOG`, `LUT_INPUT_CANON_LOG3`, `LUT_INPUT_RED_LOG3G10`, `LUT_INPUT_ACESCCT`): for LUTs made for a camera's log footage, such as a manufacturer's "log to Rec.709" LUT or a film emulation built for log. The scene is converted to that camera's gamut and log curve, and the LUT turns it into the displayed image: it **replaces** the tonemapper, and `Environment.tonemap_mode` is not used. Set the exposure so middle grey lands where the camera expects it, as you would on set.

| Input | Encoding |
|---|---|
| ARRI LogC3 | LogC3 (EI 800) in ARRI Wide Gamut 3, for ALEXA LUTs |
| Sony S-Log3 | S-Log3 in S-Gamut3.Cine |
| Panasonic V-Log | V-Log in V-Gamut |
| Canon Log 3 | Canon Log 3 (v1.2) in Cinema Gamut |
| RED Log3G10 | Log3G10 in REDWideGamutRGB |
| ACEScct | ACEScct in ACES AP1 |

A log LUT gives you the highlight roll-off the LUT's author designed for that camera, instead of Godot's tonemapper.

### The .cube importer

Drop an Adobe/Resolve `.cube` file into the project and it imports as a `Texture3D` that `lut_texture` accepts. Supported: 3D tables, 1D tables, and a 1D shaper followed by a 3D table, with `DOMAIN_MIN`/`DOMAIN_MAX` and Resolve's `LUT_1D_INPUT_RANGE`/`LUT_3D_INPUT_RANGE`. A 3D table over the default 0-1 domain is kept exactly; anything else is resampled onto a 3D grid (at least 33 entries per side, 65 for a 1D table). Values are stored as uncompressed half floats, so outputs outside 0-1 are kept. The same imported texture also works as the Environment's `adjustment_color_correction`.

```gdscript
var attributes := CameraAttributesPhysical.new()
attributes.lut_enabled = true
attributes.lut_texture = load("res://luts/logc3_to_rec709.cube")
attributes.lut_input = CameraAttributes.LUT_INPUT_ARRI_LOGC3
attributes.lut_strength = 1.0
$Camera3D.attributes = attributes
```

### With the Environment's LUT

The camera's LUT is applied before the Environment's adjustments. If the Environment also has a LUT (`adjustment_enabled` with `adjustment_color_correction`), both apply, the camera's first: the camera's LUT is the camera's look, and the Environment then grades the result, as a colorist grades footage that already went through the camera's LUT.

### Cost and limits

One texture lookup per pixel while on. In Compatibility, a LUT turns on the post-processing pass.

- Display LUTs are SDR: with HDR output, brighter values are clipped to 1.0. LUT output is treated as sRGB.
- On Mobile, camera-log LUTs lose the brightest highlights (above about twice display white), because Mobile's frame clips them before the LUT.
- In Compatibility, display LUTs are slightly less exact (a few 8-bit code values), because of an approximate sRGB encoding it shares with its Environment LUT.
- A `.cube` file with both a 1D and a 3D table and `DOMAIN_*` lines applies the domain to the 1D table.
- Not applied in reflection probes or the viewport's debug draw modes.

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Film grain, sensor noise | yes | yes (no auto ISO) | yes (no auto ISO) | yes |
| Display LUT | yes | yes | yes | yes |
| Camera-log LUT | yes | yes, highlights clip | yes | yes |

## See also

- [Camera](Engine-Additions-Camera)
- [Finishing and Monitoring](Engine-Additions-Camera-Finishing-and-Monitoring)
