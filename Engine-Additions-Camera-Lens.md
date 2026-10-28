A real lens is not a perfect pinhole: it darkens the corners, bends straight lines, fringes edges with color and, at small apertures, softens the whole image. `CameraAttributes` can do all of this, and `CameraAttributesPhysical` derives it from the camera you describe (sensor, focal length, aperture, focus distance) instead of from free sliders.

Every effect is off by default. They act on the light before it reaches the sensor, so they come before white balance, grain, the tonemapper and the camera LUT. Sizes are relative to the frame, so the look is the same at any resolution.

Part of [Camera](Engine-Additions-Camera).

## Sensor

On `CameraAttributesPhysical`.

| Property | Default | Effect |
|---|---|---|
| `sensor_format` | Full Frame | Full Frame (36x24 mm), APS-C (23.6x15.6), Super 35 (24.89x18.66), Micro Four Thirds (17.3x13), Medium Format (44x33), 1-inch (13.2x8.8), or Custom. |
| `sensor_size` | `Vector2(36, 24)` | Width and height in millimeters. Picking a format sets it; typing another size makes the format Custom. |

The sensor sets the field of view of `frustum_focal_length`, the depth of field's circle of confusion, the size of film grain and halation, and the strength of diffraction. As on real cameras, a 50 mm lens on Micro Four Thirds frames like a 100 mm lens on full frame. `CameraAttributesPhysical.get_sensor_format_size(format)` returns a format's size.

## Lens

On `CameraAttributesPhysical`.

| Property | Default | Effect |
|---|---|---|
| `lens_max_aperture` | `1.8` | The lens's widest f-stop. Optical vignetting and cat's eye bokeh are strongest at this aperture and gone two stops down. |
| `lens_transmission_loss` | `0.0` | Light the glass loses, in stops: the gap between the T-stop and the f-stop. Darkens the exposure only; depth of field and diffraction keep the f-number. A typical lens loses 0.1-0.3 stops. |
| `lens_anamorphic_squeeze` | `1.0` | 1.0 is a spherical lens; 1.33, 1.5, 1.8 and 2.0 are common anamorphic squeezes. The horizontal field of view widens by the squeeze, and the camera keeps the horizontal field of view instead of the vertical one (`is_fov_horizontal()` returns `true`). Bokeh become ovals, taller than wide. |
| `lens_focus_breathing` | `0.0` | How the field of view changes with `frustum_focus_distance`. `1.0` is a stills prime that focuses by moving as a whole (it frames tighter up close), `0.0` a cinema lens that does not breathe, negative values an internally focusing zoom that widens up close. |
| `exposure_nd_filter` | `0.0` | A neutral density filter in stops; each stop halves the light. Lets you shoot wide open or with a slow shutter in bright light. |

`lens_transmission_loss` and `exposure_nd_filter` only work with **Physical Light Units** enabled (Project Settings > Rendering > Lights and Shadows), as the rest of the exposure does.

## Vignetting

On both classes.

| Property | Default | Effect |
|---|---|---|
| `vignetting_enabled` | `false` | Darkens the image toward the frame's edges. |
| `vignetting_strength` | `1.0` | Physical: scales the lens's own vignetting in stops (`1.0` is the physical amount, `0.0` none). Practical: the darkening at the corners, in stops. |
| `vignetting_falloff` | `2.0` | Practical only: the darkening grows with the distance from the center (1 at the corners) to this power. Higher values darken only the corners. |

With `CameraAttributesPhysical` the darkening comes from the lens: natural vignetting (wide lenses darken their corners more) plus optical vignetting, where the lens barrel clips the aperture off-axis, about half a stop at the corners wide open and none two stops down.

## Distortion

On both classes.

| Property | Default | Effect |
|---|---|---|
| `distortion_enabled` | `false` | The lens bends straight lines. |
| `distortion_automatic` | `true` | Physical only: uses a typical lens of the focal length and sensor instead of `distortion_k1` / `distortion_k2`: about 5% barrel at 14 mm on full frame, 2% at 24 mm, none around 50-60 mm, slight pincushion on short telephotos. Anamorphic lenses distort more horizontally. |
| `distortion_k1` | `0.0` | Main coefficient. Negative is barrel (wide angle), positive pincushion (telephoto). `-0.05` pulls the corners 5% toward the center. |
| `distortion_k2` | `0.0` | Acts mostly near the corners. Opposite signs of `k1` and `k2` give the "mustache" distortion of some wide-angle lenses. |
| `distortion_auto_crop` | `true` | Zooms in just enough that no black border shows, as a camera's lens correction does. Off, what lies outside the rendered image is black. |

Start with `distortion_k1 = -0.05` for a wide lens, or Automatic on a Physical camera.

## Chromatic aberration

On both classes: `chromatic_aberration_enabled` (default `false`) and `chromatic_aberration_strength` (default `1.0`).

This is lateral chromatic aberration (colors imaged at different sizes). Its focus-dependent sibling, longitudinal chromatic aberration (colored fringes on out-of-focus edges), is on the [Bokeh and Glare](Engine-Additions-Camera-Bokeh-and-Glare) page.

Each color is imaged at a slightly different size, so edges get red and blue/cyan fringes that grow toward the frame's edges. At `1.0` red and blue are spread by 0.1% of the distance from the center, a moderate real lens: about one pixel at the corners of a 1080p image. Negative values swap the colors. As on a real lens, stopping down does not reduce it.

## Diffraction

On `CameraAttributesPhysical`: `diffraction_enabled` (default `false`) and `diffraction_strength` (default `1.0`, the physical amount).

At small apertures, diffraction spreads every point into a soft disk whose size grows with the f-number (and with close focus). The blur is relative to the sensor, so it behaves as on a real camera: on a 24-megapixel full-frame sensor it shows past about f/11, but at 1080p, whose pixels are far larger, only past f/32 or so. Small sensors show it sooner. Raise `diffraction_strength` to exaggerate it.

## Example: anamorphic

```gdscript
var attributes := CameraAttributesPhysical.new()
attributes.sensor_format = CameraAttributesPhysical.SENSOR_FORMAT_SUPER_35
attributes.frustum_focal_length = 40.0
attributes.lens_anamorphic_squeeze = 2.0	# Classic 2x anamorphic: a wide horizontal field.
attributes.exposure_aperture = 2.8
attributes.lens_max_aperture = 2.8	# Wide open: strongest optical vignetting.
attributes.vignetting_enabled = true
attributes.distortion_enabled = true	# Automatic: barrel, stronger horizontally.
attributes.chromatic_aberration_enabled = true
attributes.chromatic_aberration_strength = 2.0
$Camera3D.attributes = attributes
```

Set the window or viewport to a wide aspect (2.39:1) for the full anamorphic frame.

## Cost

Vignetting, distortion and chromatic aberration are a few instructions in the tonemap pass. Diffraction costs 25 texture reads per pixel (75 with chromatic aberration) while it is visible, and nothing when it is far below a pixel. On Mobile, any lens effect turns off the single-pass post-processing, as glow does; on Compatibility, it turns on the post-processing pass.

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Sensor, focus breathing, anamorphic field of view, ND, T-stops | yes | yes | yes | yes |
| Vignetting, distortion, chromatic aberration, diffraction | yes | yes | yes | yes |

## Limitations

- Effects applied before the tonemap pass (depth of field, screen-space reflections, SMAA's input, compositor effects) see the undistorted image, as they would a camera's raw sensor data. FXAA follows the lens. Glow follows the distortion, but the glow map (lens dirt) stays in screen space, and Soft Light glow is added after tonemapping and is not vignetted.
- In Compatibility the diffraction blur measures about 5% narrower than in Forward+ and Mobile.
- Not yet tested with MSAA, XR or scaled 3D resolution.

## See also

- [Camera](Engine-Additions-Camera)
- [Bokeh and Glare](Engine-Additions-Camera-Bokeh-and-Glare)
