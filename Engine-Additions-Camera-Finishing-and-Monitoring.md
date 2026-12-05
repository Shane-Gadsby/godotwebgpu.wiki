Two halves: what a camera does to its image before recording it (noise reduction and sharpening, on `CameraAttributes`), and what its monitor draws over the image to help you expose and focus (zebras, focus peaking, false colour and a histogram, on `Camera3D`).

Part of [Camera](Engine-Additions-Camera).

## In-camera noise reduction and sharpening

These run after tonemapping, on the display image at output resolution, so they act on everything in the frame, including grain and sensor noise and the LUT's output. Both are on `CameraAttributes`, so `CameraAttributesPractical` and `CameraAttributesPhysical` both have them. Both are off by default and cost nothing while off. Noise reduction runs first, then sharpening.

### Noise reduction

| Property | Default | Effect |
|---|---|---|
| `noise_reduction_enabled` | `false` | Turns it on. |
| `noise_reduction_strength` | `1.0` | How hard it smooths, typically `0` to `4`. |
| `noise_reduction_chroma_only` | `false` | Reduces only colour noise and keeps luma detail. |

An edge-preserving filter: small fluctuations are averaged away, large steps (edges) are kept. At `1.0`, fluctuations up to about 4% of full scale (10 8-bit code values) are averaged over about 1.5 pixels of a 1080-line frame; at `4.0`, fine texture smears over 3 pixels, the waxy look of a phone at high ISO. Color noise is reduced twice as hard as luma noise, as cameras do. **Chroma Only** leaves luma alone, which keeps texture and removes the coloured speckle of high-ISO digital noise. Sizes are relative to the frame, so it looks the same at every resolution.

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

An unsharp mask on luma only, so no colour fringes appear, with a ringing limit like AMD's contrast adaptive sharpening. Small radii (0.5-1) give crisp detail; large radii (3-5) give local contrast. Keep the halo low to avoid the bright and dark outlines of an over-sharpened video camera, or raise it for exactly that look.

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
| `monitoring_zebras_color` | black | Stripe colour. |
| `monitoring_zebras_second_enabled` | `false` | A second zebra, stripes running the other way, over a window of ±5 IRE around its level: the classic skin-exposure check. |
| `monitoring_zebras_second_level` | `70.0` | Centre of the second zebra's window, in IRE. 70 is a common skin-tone target. |
| `monitoring_zebras_second_color` | white | The second zebra's stripe colour. |

The colours are display colours: what you pick is what the monitor shows, like the focus peaking colour. Where both zebras mark the same pixel, the first zebra's colour wins. Pick colours that stand out from your scene: black stripes vanish in a dark-toned look, white ones in a bright one.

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
| `monitoring_focus_peaking_color` | red | The colour edges are painted in. |
| `monitoring_focus_peaking_sensitivity` | `0.5` | `0.0` (only the strongest edges, a 40% luma step within a pixel) to `1.0` (edges of 3%). |

It works on the image's sharpness, as camera peaking does, so it shows what depth of field leaves sharp. Very low-contrast surfaces show no peaking even in focus.

### False colour

`monitoring_false_color_enabled` (default `false`) replaces the image with an exposure map, using the ARRI ALEXA false colour table:

| IRE | Colour | Meaning |
|---|---|---|
| 0-2.5 | purple | black clipping |
| 2.5-4 | blue | just above black |
| 38-42 | green | 18% middle grey |
| 52-56 | pink | one stop over middle grey (light skin) |
| 97-99 | yellow | just below clipping |
| 99-100 | red | clipped |
| other | grey | the image's own luma |

![False colour on a grey ramp](images/camera/false_color_ramp.png)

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

### Reading the histogram from a script

The histogram is counted on the GPU from the finished image, and a script can read the same counts: for a histogram drawn in its own UI, an exposure meter or a clipping warning, without reading the frame back itself.

| `Camera3D` | Default | Effect |
|---|---|---|
| `monitoring_histogram_enabled` | `false` | Counts the histogram (and draws it, below). Nothing is counted while it is off. |
| `monitoring_histogram_draw` | `true` | Draws the histogram over the image. Off: counted for scripts only, nothing drawn. |
| `monitoring_histogram_update_interval` | `0.0` | Seconds between two readbacks; `0.0` reads it back every frame. |
| `get_monitoring_histogram(channel = MONITORING_HISTOGRAM_CHANNEL_LUMA)` | | The latest readback: a `PackedInt32Array` of 256 counts for Y', R', G' or B' (`MONITORING_HISTOGRAM_CHANNEL_LUMA`, `_RED`, `_GREEN`, `_BLUE`). |
| signal `monitoring_histogram_updated` | | A new readback has arrived. |

```gdscript
@onready var camera: Camera3D = $Camera3D

func _ready():
	camera.monitoring_histogram_enabled = true
	camera.monitoring_histogram_draw = false			# The UI draws its own.
	camera.monitoring_histogram_update_interval = 0.25	# Four updates a second is plenty for a panel.
	camera.monitoring_histogram_updated.connect(_on_histogram)

func _on_histogram():
	var luma := camera.get_monitoring_histogram()	# 256 bins.
	var clipping := false
	for i in range(250, 256):
		clipping = clipping or luma[i] > 0
	# ... redraw the panel
```

**What is counted.** The display-encoded image (the values as they are shown, nonlinear), after tonemapping, the LUT, noise reduction and sharpening, and **before** the monitoring overlays: zebras, false colour, focus peaking and the histogram itself never change the counts. Bin `i` counts the pixels whose value rounds to `i / 255`. Luma is Rec. 709 Y' of the display-encoded R'G'B'. Every channel adds up to the width times the height of the viewport's 3D render, so dividing by it gives a fraction of the frame.

**When it runs.** The readback runs on demand: it starts the first time a script calls `get_monitoring_histogram()` or connects to `monitoring_histogram_updated`, and then runs while the histogram is enabled, whether or not it is drawn and whether or not **Visible in Output** is on (that option still only decides what is drawn in the running project). A project that only draws the histogram, or only in the editor, reads nothing back. With drawing off, the image is counted only on the frames a readback is due, so at `0.25` s the counting costs a small compute pass four times a second.

**It never stalls.** The counts are copied out inside the frame and handed back when the engine next waits for that frame anyway (natively), or when the browser has mapped the buffer (web). Results are one or more frames old. Until the first readback arrives the method returns an empty array, which on the web lasts a few frames: check `is_empty()`, or wait for the signal.

**One histogram per camera.** Each camera has its own counts, so two SubViewports with their own cameras each read their own. A camera rendered into two viewports in the same frame returns whichever was read back last.

From `RenderingServer`: `camera_set_monitoring_histogram_readback(camera, enable, interval)`, `camera_get_monitoring_histogram(camera, channel)` and `camera_get_monitoring_histogram_serial(camera)` (which changes with each new readback). The two getters are thread-safe and do not wait for the rendering thread.

### Saving the picture without the overlays

The overlays are drawn into the camera's image, so a screenshot of the viewport shows the zebras, false colour, focus peaking and histogram. To save or show the picture the camera *records* while its monitor shows the overlays, ask the camera for its **clean frame**:

| `Camera3D` | Default | Effect |
|---|---|---|
| `monitoring_clean_texture_enabled` | `false` | While on, every frame the camera renders is also copied, without the overlays, into a texture. |
| `get_monitoring_clean_texture()` | | That texture (a `Texture2D`), or `null` while off. |

```gdscript
@onready var camera: Camera3D = $SubViewport/Camera3D

func save_photo():
	camera.monitoring_clean_texture_enabled = true
	var image: Image = await camera.get_monitoring_clean_texture().get_image_awaitable()
	camera.monitoring_clean_texture_enabled = false
	if image:
		image.save_png("user://photo.png")
```

Turning it on and reading it in the same function works: the read is of the frame drawn at the end of the current frame. Without `await`, use `get_image_async(callback)` and turn it off in the callback (see [Reading pixels back from the GPU](Engine-Additions-Web-Platform#reading-pixels-back-from-the-gpu)). The texture can also be drawn directly, in a `TextureRect` for example, as a clean feed beside the monitor.

**What is in it.** The finished 3D image: exposure, depth of field, white balance, grain, tonemapping, the LUT, and the noise reduction and sharpening above. **Not** in it: zebras, false colour, focus peaking, the drawn histogram, and any 2D drawn over the viewport. It is exactly what the viewport's own texture shows with the overlays off, at the same size and in the same format.

**What it costs.** Nothing while off. While on, one texture the size of the viewport (about 8 MB at 1080p) and one copy per rendered frame, whether or not an overlay is on. Turn it on only while you need it; turning it off frees the texture (a script that kept it then reads `null` from it). It works whatever **Visible in Output** says.

**One per camera.** Two viewports with their own cameras each have their own clean frame. A camera rendered into two viewports keeps the latest one's. Until the camera has rendered, the texture is a small placeholder; a viewport that stops updating keeps its last frame.

It works in Forward+, Mobile and Compatibility, natively and on the web (WebGPU); not in XR (multiview). From `RenderingServer`: `camera_set_monitoring_clean_texture(camera, texture)` copies into `texture` (a texture you created, for example with `texture_2d_placeholder_create()`, and free yourself) until you set an invalid RID.

### Cost and limits

Nothing at all in a running project while **Visible in Output** is off, unless a script reads the histogram or turns the clean frame on (above). When drawn, the overlays cost a full-screen pass at output resolution, and the histogram a small compute pass to count it. Reading it back every frame did not measurably lengthen the frame, natively or on WebGPU.

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Zebras, focus peaking, false colour | yes | yes | yes | yes |
| Histogram, and reading it from a script | yes | yes | no (needs compute shaders; `get_monitoring_histogram()` returns an empty array) | yes |
| Clean frame without the overlays | yes | yes | yes | yes |

- Measured on the display image, after tonemapping, the LUT, noise reduction and sharpening.
- Single-view rendering only, not in XR.

## See also

- [Camera](Engine-Additions-Camera)
- [Film Grain and LUTs](Engine-Additions-Camera-Film-Grain-and-LUTs)
