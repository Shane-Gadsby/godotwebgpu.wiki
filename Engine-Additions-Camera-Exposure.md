A camera decides two things on its own when you let it: how bright to make the picture (auto exposure) and what colour the light is (auto white balance). `CameraAttributes` (both `CameraAttributesPractical` and `CameraAttributesPhysical`) lets you choose **where** auto exposure looks, the way a camera's metering modes do, and adds **auto white balance** and **local exposure**, which exposes each area of the frame by its own brightness.

All of them default to the old behaviour (Average metering, auto white balance and local exposure off). One deliberate exception: Average now really meters the whole frame (see the note under the modes table), so an auto-exposed scene can come out slightly brighter or darker than before. They run on the GPU every frame and never read anything back, so they cause no stall. They are **Forward+ only** (including web exports on WebGPU), like auto exposure itself.

Part of [Camera](Engine-Additions-Camera). The manual white balance is described on [White Balance](Engine-Additions-White-Balance).

## Metering modes

In the **Auto Exposure** group: turn on `auto_exposure_enabled`, then pick `auto_exposure_metering_mode`.

| Mode | What it meters | Use it for |
|---|---|---|
| **Average** (default) | The whole frame, every pixel weighted alike. | Evenly lit scenes. |
| **Center-Weighted** | The whole frame, with 75% of the weight in a central circle half the frame height across (Nikon's classic definition). | A subject in the middle with a bright sky or window around it. |
| **Spot** | Only a small circle, `auto_exposure_metering_spot_size` percent of the frame's area, centred at `auto_exposure_metering_spot_point`. | Exposing exactly for one thing: a face in a backlit doorway, a performer under a spotlight. Move the point from a script to follow a subject. |
| **Highlight-Weighted** | The brightest part of the frame: the `auto_exposure_metering_highlight_percentile`-th percentile is exposed just to the clipping point, so only the brightest 1% (by default) may blow out. | Keeping detail in skies, neon, fire or snow, at the cost of darker shadows. |

**Average changed in this engine.** Godot's original auto exposure reduction dropped the right and bottom edges of the frame: the right 20% of a 1080p frame and the bottom 27% of a 720p one never reached the meter, because each step of the reduction rounded its size down. Average now meters every pixel. A project auto-exposed with an earlier version, whose edges are brighter or darker than the rest of the frame, is exposed differently: in our test scene by 0.07 stop at 1080p and 0.32 stop at 720p. As a side effect, the same scene now meters the same at every resolution (it did not before).

| Property | Default | Effect |
|---|---|---|
| `auto_exposure_metering_mode` | Average | One of `METERING_MODE_AVERAGE`, `METERING_MODE_CENTER_WEIGHTED`, `METERING_MODE_SPOT`, `METERING_MODE_HIGHLIGHT_WEIGHTED`. |
| `auto_exposure_metering_spot_size` | `2.5` | Spot area in percent of the frame. Camera spot meters cover about 1.3% to 4%. |
| `auto_exposure_metering_spot_point` | `Vector2(0.5, 0.5)` | Spot centre in frame UV: `(0, 0)` top-left, `(1, 1)` bottom-right. |
| `auto_exposure_metering_highlight_percentile` | `99.0` | The percentile Highlight-Weighted exposes to the clipping point. |
| `auto_exposure_metering_log_average` | `false` | Average, Center-Weighted and Spot take the log-average of the frame (with their weights) instead of the arithmetic mean. Highlight-Weighted is a percentile, the same either way. |

All modes measure the same thing per pixel (the brightest colour channel, in linear light) and share the existing settings: `auto_exposure_scale` is still the exposure compensation (doubling it is one stop brighter; with Highlight-Weighted the default `0.4` puts the chosen percentile exactly at display white before tonemapping), `auto_exposure_speed` sets how fast it follows, and the min and max sensitivity (Practical) or exposure value (Physical) are the limits. The circles are relative to the frame, so a scene meters the same at any resolution or window size.

**A backlit interior:** a dark room with a bright window. Average exposes for the window and the room goes black. Center-Weighted brings the room up when your subject is in the middle; Spot on the subject exposes it exactly; Highlight-Weighted keeps the view out of the window and lets the room go dark.

```gdscript
var attributes := CameraAttributesPractical.new()

func _ready() -> void:
	attributes.auto_exposure_enabled = true
	attributes.auto_exposure_metering_mode = CameraAttributes.METERING_MODE_SPOT
	attributes.auto_exposure_metering_spot_size = 3.0	# Percent of the frame.
	$Camera3D.attributes = attributes

func _process(_delta: float) -> void:
	# Keep the spot meter on the player, as a camera's spot meter follows its focus point.
	var uv: Vector2 = $Camera3D.unproject_position($Player.global_position) / get_viewport().get_visible_rect().size
	attributes.auto_exposure_metering_spot_point = uv.clamp(Vector2.ZERO, Vector2.ONE)
```

### Arithmetic or log-average

A light meter adds up light, so by default every mode takes the **arithmetic mean** of the frame (with its weights).
Many games instead expose for the **log-average** (the geometric mean, `exp(mean(log(value + 0.0001)))`, the scene
"key" of Reinhard et al.'s photographic tone reproduction, 2002). Turn on `auto_exposure_metering_log_average` to use
it. The difference shows in contrasty frames: a lamp, the sun or a window raises the mean a lot but the log-average
very little, so with the log-average the frame is exposed brighter and the mid-tones stay put when a bright light
enters the picture. In the test scene (a dark room, a window, four lamps) the log-average reads 4 stops below the
mean for the whole frame and 2 stops below it centre-weighted; for a spot on an evenly lit subject the two agree.
Large black areas pull the log-average down hard; the max sensitivity (Practical) or max exposure value (Physical)
limits how far that brightens the frame.

```gdscript
attributes.auto_exposure_enabled = true
attributes.auto_exposure_metering_log_average = true	# Expose for the scene's key, not its mean.
```

## Auto white balance

In the **White Balance** group: turn on `white_balance_auto`. The camera then estimates the colour of the light from the picture and corrects it, so a grey card under a tungsten lamp comes out grey, and it follows the light as it changes (walking from a sunlit street into a lamp-lit room).

| Property | Default | Effect |
|---|---|---|
| `white_balance_auto` | `false` | Turns auto white balance on. |
| `white_balance_auto_speed` | `1.0` | How fast it follows a change of light: at `1.0` it covers 63% of the way in one second and 95% in three, at any frame rate. |
| `white_balance_auto_min_temperature` | `2500.0` | The warmest light (in K) it corrects fully. Warmer light, such as candles or a sunset, keeps some warmth. |
| `white_balance_auto_max_temperature` | `10000.0` | The coolest light (in K) it corrects fully. |

It averages the pixels that look grey once corrected, ignoring saturated colours and anything bright enough to clip, so it settles on the neutral surfaces of the scene (walls, floors, grey objects) rather than on whatever is most colourful.

The manual `white_balance_temperature` and `white_balance_tint` keep working **on top** of auto white balance, as a bias. At their defaults (6500 K, 0) they do nothing; at 5000 K the corrected picture comes out cooler, at 8000 K warmer, exactly as they shift a picture without auto white balance. When you turn auto white balance on, it starts from the manual setting and adapts from there.

**A warm interior that should stay a little warm:**

```gdscript
attributes.white_balance_auto = true
attributes.white_balance_auto_min_temperature = 3500.0	# Do not fully neutralize tungsten light.
attributes.white_balance_temperature = 7000.0	# And bias toward warm, like a camera's "ambience priority" mode.
```

## Local exposure

A camera has one exposure for the whole frame. In a room with a sunlit window it has to choose: expose for the room and the window is a white blank, expose for the window and the room goes black. Your eyes do not have that problem. **Local exposure** exposes each part of the frame again by how bright its surroundings are, so the window comes down and the room comes up, while every edge and texture stays where it was.

It works like Unreal Engine's local exposure (Bilateral method). The frame's brightness is split into two layers: the *base*, its large-scale brightness with strong edges kept (window, wall, doorway), and the *detail* on top of it (texture, small shapes). Local exposure pulls the base towards middle grey and leaves the detail alone. Colors are kept: only brightness changes.

On any `CameraAttributes` (Practical or Physical), open the **Local Exposure** group and turn it on:

| Property | Default | Range | Effect |
|---|---|---|---|
| `local_exposure_enabled` | `false` | | Turns local exposure on. |
| `local_exposure_highlight_contrast` | `0.6` | 0 to 1 (or more) | How much of the contrast above middle grey to keep. `1.0` leaves highlights untouched; at `0.5` an area 6 stops above middle grey comes out 3 stops above it. Lower brings windows and skies down. |
| `local_exposure_shadow_contrast` | `0.8` | 0 to 1 (or more) | The same for areas darker than middle grey. Lower lifts dark rooms. |
| `local_exposure_detail_strength` | `1.0` | 0 to 2 (or more) | Local detail. `1.0` keeps it; above `1.0` exaggerates texture (the "HDR photo" look); below flattens it. |
| `local_exposure_middle_gray_bias` | `0.0` EV | -5 to 5 (or beyond) | The brightness local exposure leaves alone, in stops from middle grey. Raise it and the whole frame comes out darker; lower it and brighter. |
| `local_exposure_blurred_luminance_blend` | `0.6` | 0 to 1 | How much of the base comes from a plain blur instead of the edge-aware grid. `0.0`: the crispest separation, but smooth gradients can show soft bands. `1.0`: smooth, but bright areas leak a halo of extra exposure onto dark surroundings. |
| `local_exposure_blurred_luminance_kernel_size` | `50.0` % | 1 to 100 | The size of that blur, in percent of the frame's width. |

With both contrasts and the detail strength at `1.0` the frame is unchanged. Everything is relative to the frame, so the result is the same at 720p, 1080p or 4K.

Local exposure applies right after the global exposure, manual or automatic, and before glow, glare, white balance and the tone curve. Auto exposure meters the frame *before* local exposure, so turn local exposure on and then adjust the global exposure as usual. It works with physical light units too.

```gdscript
var attributes := CameraAttributesPractical.new()
attributes.auto_exposure_enabled = true
attributes.local_exposure_enabled = true
attributes.local_exposure_highlight_contrast = 0.5	# Windows and sky down.
attributes.local_exposure_shadow_contrast = 0.7	# Interior up.
$Camera3D.attributes = attributes
```

From the server: `RenderingServer.camera_attributes_set_local_exposure(rid, true, 0.5, 0.7, 1.0, 0.0)` and `RenderingServer.camera_attributes_set_local_exposure_blurred_luminance(rid, 0.6, 50.0)`.

**Tips:**

- Start with the highlight contrast: most scenes need only that. Below about `0.4` the image starts to look flat and "tonemapped".
- A dark or bright rim along a strong edge (a window frame): lower the blurred luminance blend.
- Soft steps on smooth gradients (a sky, a lit wall): raise it.

## Cost

Metering modes and auto white balance: about 0.05 ms of GPU time each at 1080p on a desktop GPU, on top of auto exposure itself.

Local exposure: two small compute passes over a grid of about 30 x 16 x 33 cells, plus two texture reads per pixel in the tonemap pass: about 0.17 ms per frame at 1080p on an RTX 4080 SUPER, in a web export. Nothing while off.

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Metering modes | yes | no (no auto exposure) | no (no auto exposure) | yes |
| Log-average metering | yes | no (no auto exposure) | no (no auto exposure) | yes |
| Auto white balance | yes | no: the manual white balance applies alone | no: the manual white balance applies alone | yes |
| Local exposure | yes¹ | no² | no³ | yes, same result as native |

¹ Not applied to XR (multiview) rendering.
² Mobile's render buffer clips light at 2.0, so there are no highlights to bring down.
³ Compatibility tonemaps while it renders the scene, so there is no step before the tone curve to do it in.

The editor shows a warning when you turn them on in Mobile or Compatibility, and the setting is ignored there.

## Limitations

- Like every auto white balance that judges the light from the picture, a frame filled with one colour (a forest, a field of red flowers, a sunset sky) is partly read as coloured light and pulled towards grey. Narrow the temperature range for such scenes, or keep the manual white balance.
- Metering modes measure the image after motion blur and before white balance and grain.

## See also

- [Camera](Engine-Additions-Camera)
- [White Balance](Engine-Additions-White-Balance)
