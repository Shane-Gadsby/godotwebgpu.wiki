Two halves: what a camera does to its image before recording it (noise reduction and sharpening, on `CameraAttributes`), and what its monitor draws over the image to help you expose and focus (zebras, focus peaking, false color and a histogram, on `Camera3D`).

Part of [Camera](Engine-Additions-Camera).

## In-camera noise reduction and sharpening

These run after tonemapping, on the display image at output resolution, so they act on everything in the frame, including grain and sensor noise and the LUT's output. Both are on `CameraAttributes`, so `CameraAttributesPractical` and `CameraAttributesPhysical` both have them. Both are off by default and cost nothing while off. Noise reduction runs first, then sharpening.

### Noise reduction

| Property | Default | Effect |
|---|---|---|
| `noise_reduction_enabled` | `false` | Turns it on. |
| `noise_reduction_strength` | `1.0` | How hard it smooths, typically `0` to `4`. |
| `noise_reduction_chroma_only` | `false` | Reduces only color noise and keeps luma detail. |

An edge-preserving filter: small fluctuations are averaged away, large steps (edges) are kept. At `1.0`, fluctuations up to about 4% of full scale (10 8-bit code values) are averaged over about 1.5 pixels of a 1080-line frame; at `4.0`, fine texture smears over 3 pixels, the waxy look of a phone at high ISO. Color noise is reduced twice as hard as luma noise, as cameras do. **Chroma Only** leaves luma alone, which keeps texture and removes the colored speckle of high-ISO digital noise. Sizes are relative to the frame, so it looks the same at every resolution.

An ISO 6400 night look:

```gdscript
var attributes := CameraAttributesPractical.new()
attributes.exposure_sensitivity = 6400.0
attributes.grain_enabled = true
attributes.grain_type = CameraAttributes.GRAIN_TYPE_DIGITAL
attributes.noise_reduction_enabled = true
attributes.noise_reduction_strength = 1.0
$Camera3D.attributes = attributes
```

### Sharpening

| Property | Default | Effect |
|---|---|---|
| `sharpening_enabled` | `false` | Turns it on. |
| `sharpening_amount` | `0.5` | How much contrast is added at edges, typically `0` to `4` (`0.5` = 50%). |
| `sharpening_radius` | `1.0` | Blur radius in pixels of a 1080-line frame, scaled with the output, so it looks the same at every resolution. |
| `sharpening_halo` | `0.25` | `0.0` to `1.0`: how far past its 3x3 neighborhood's range an edge may overshoot. `0.0` gives no halos at all, `1.0` a plain unsharp mask. |

An unsharp mask on luma only, so no color fringes appear, with a ringing limit like AMD's contrast adaptive sharpening. Small radii (0.5-1) give crisp detail; large radii (3-5) give local contrast. Keep the halo low to avoid the bright and dark outlines of an over-sharpened video camera, or raise it for exactly that look.

### Cost and limits

One copy plus one full-screen pass per enabled stage; noise reduction and sharpening read up to 9x9 pixels each.

- Works in Forward+, Mobile, Compatibility and on the web.
- Not applied in reflection probes or the viewport's debug draw modes. Single-view rendering only, not in XR.
- With a 2D HDR viewport they are applied on the sRGB-encoded image and converted back.

## Monitoring overlays

The exposure and focus aids of a camera's monitor, in `Camera3D`'s **Monitoring** group. They are drawn over this camera's finished image (after tonemapping, the LUT, noise reduction and sharpening), last, under any 2D UI.

**Visible in Output** (`monitoring_visible_in_output`, default `false`) decides where they show:

- **Off:** only in the editor, where the editor renders through this camera: the 3D viewport's camera **Preview** and the Camera3D inspector preview. A running game draws nothing and does no work for them, so you can leave them on while setting up shots.
- **On:** also in the running project, for an in-game camera UI, a viewfinder or a filmmaking tool.

### Zebras

Diagonal stripes, crawling as on a camera, over the parts of the image above a video level in IRE (percent of full-range Rec. 709 luma).

| Property | Default | Effect |
|---|---|---|
| `monitoring_zebras_enabled` | `false` | Stripes over everything at or above the level. |
| `monitoring_zebras_level` | `95.0` | Level in IRE. 95 marks highlights about to clip. |
| `monitoring_zebras_color` | black | Stripe color. |
| `monitoring_zebras_second_enabled` | `false` | A second zebra, stripes running the other way, over a window of ±5 IRE around its level: the classic skin-exposure check. |
| `monitoring_zebras_second_level` | `70.0` | Center of the second zebra's window, in IRE. 70 is a common skin-tone target. |
| `monitoring_zebras_second_color` | white | The second zebra's stripe color. |

The colors are display colors: what you pick is what the monitor shows, like the focus peaking color. Where both zebras mark the same pixel, the first zebra's color wins. Pick colors that stand out from your scene: black stripes vanish in a dark-toned look, white ones in a bright one.

```gdscript
$Camera3D.monitoring_zebras_enabled = true
$Camera3D.monitoring_zebras_color = Color.RED	# Clipping in red.
$Camera3D.monitoring_zebras_second_enabled = true
$Camera3D.monitoring_zebras_second_color = Color(0, 0.5, 1)	# Skin window in blue.
```

### Focus peaking

| Property | Default | Effect |
|---|---|---|
| `monitoring_focus_peaking_enabled` | `false` | Paints in-focus edges. |
| `monitoring_focus_peaking_color` | red | The color edges are painted in. |
| `monitoring_focus_peaking_sensitivity` | `0.5` | `0.0` (only the strongest edges, a 40% luma step within a pixel) to `1.0` (edges of 3%). |

It works on the image's sharpness, as camera peaking does, so it shows what depth of field leaves sharp. Very low-contrast surfaces show no peaking even in focus.

### False color

`monitoring_false_color_enabled` (default `false`) replaces the image with an exposure map, using the ARRI ALEXA false color table:

| IRE | Color | Meaning |
|---|---|---|
| 0-2.5 | purple | black clipping |
| 2.5-4 | blue | just above black |
| 38-42 | green | 18% middle gray |
| 52-56 | pink | one stop over middle gray (light skin) |
| 97-99 | yellow | just below clipping |
| 99-100 | red | clipped |
| other | gray | the image's own luma |

![False color on a gray ramp](images/camera/false_color_ramp.png)

### Histogram

| Property | Default | Effect |
|---|---|---|
| `monitoring_histogram_enabled` | `false` | Draws a 256-bin histogram of the frame, counted on the GPU every frame, its bars scaled to the tallest bin. |
| `monitoring_histogram_mode` | Luma | `MONITORING_HISTOGRAM_LUMA` or `MONITORING_HISTOGRAM_RGB` (red, green and blue overlaid). |
| `monitoring_histogram_position` | bottom right | `MONITORING_HISTOGRAM_TOP_LEFT`, `MONITORING_HISTOGRAM_TOP_RIGHT`, `MONITORING_HISTOGRAM_BOTTOM_LEFT` or `MONITORING_HISTOGRAM_BOTTOM_RIGHT`. |
| `monitoring_histogram_size` | `0.25` | Width as a fraction of the image width; the height is half the width. |
| `monitoring_histogram_opacity` | `0.75` | Opacity over the image. |

A monitored camera for a filmmaking tool:

```gdscript
$Camera3D.monitoring_visible_in_output = true
$Camera3D.monitoring_zebras_enabled = true
$Camera3D.monitoring_focus_peaking_enabled = true
$Camera3D.monitoring_histogram_enabled = true
```

### Cost and limits

Nothing at all in a running project while **Visible in Output** is off. When drawn, the overlays cost a full-screen pass at output resolution, and the histogram a small compute pass to count it.

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Zebras, focus peaking, false color | yes | yes | yes | yes |
| Histogram | yes | yes | no (needs compute shaders) | yes |

- Measured on the display image, after tonemapping, the LUT, noise reduction and sharpening.
- Single-view rendering only, not in XR.

## See also

- [Camera](Engine-Additions-Camera)
- [Film Grain and LUTs](Engine-Additions-Camera-Film-Grain-and-LUTs)
