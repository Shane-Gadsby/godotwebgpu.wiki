Real cameras record light over time. While the shutter is open, anything that moves across the frame is smeared along its path (motion blur), and most CMOS sensors read the image out row by row, so each row is a slightly later moment than the one above it (rolling shutter): a fast pan leans vertical lines, a passing car skews.

Both are on `CameraAttributes`, so `CameraAttributesPractical` and `CameraAttributesPhysical` both have them. Both are off by default and **Forward+ only** (including web exports on WebGPU).

Part of [Camera](Engine-Additions-Camera).

![Off, motion blur at 180 degrees, 360 degrees with a 30 ms rolling shutter](images/camera/motion_blur_rolling_shutter.jpg)

## Motion blur

The blur's length is how far something moves on screen while the shutter is open. The exposure time comes from one of two places:

| Setting | Exposure time | Example at 60 FPS |
|---|---|---|
| `exposure_shutter_angle` (both classes) | angle / 360 of each frame | 180 degrees (the cinema standard): half a frame's motion |
| `CameraAttributesPhysical.exposure_shutter_speed`, used while `motion_blur_use_shutter_speed` is on (the default) | 1 / shutter speed seconds | 1/50 s: 1.2 frames' worth of motion; 1/2000 s: almost none |

A shutter angle gives the same look at any frame rate. A shutter speed behaves like a real camera: the blur is speed times exposure time, whatever the frame rate, so 1/50 s blurs half as much (per frame) at 120 FPS as at 60. Camera motion (pans, dollies, shake) and moving objects both blur, each by its own speed, and the sky blurs with the camera's rotation. An object the camera follows stays sharp while the background streaks.

| Property | Default | Effect |
|---|---|---|
| `motion_blur_enabled` | `false` | Turns it on. Off, nothing is computed. |
| `exposure_shutter_angle` | `180.0` | 1-360 degrees. Smaller angles give the crisp, staccato motion of action and sports footage. Hidden on Physical while it uses the shutter speed. |
| `motion_blur_strength` | `1.0` | Multiplier on the blur length; `1.0` is what the exposure gives. |
| `motion_blur_max_length` | `0.05` | The longest blur, as a fraction of the frame height. Very fast motion, cuts and teleports are clamped to it. Larger values cost more. |
| `motion_blur_visible_in_editor` | `false` | Shows the blur in the editor too (see below). |
| `CameraAttributesPhysical.motion_blur_use_shutter_speed` | `true` | Takes the exposure time from `exposure_shutter_speed`. Works with or without physical light units; without them, the shutter speed only sets the blur. |

Quality is a project setting, **Rendering > Camera > Motion Blur > Motion Blur Quality** (`rendering/camera/motion_blur/motion_blur_quality`): Low (8 samples per pixel), Medium (16, the default) or High (32). Long blurs show fine noise at Low.

## Rolling shutter

| Property | Default | Effect |
|---|---|---|
| `rolling_shutter_enabled` | `false` | Exposes the frame row by row, top to bottom. |
| `rolling_shutter_readout_time` | `20.0` | Milliseconds from the top row to the bottom row. Stills and video cameras with CMOS sensors take 5-30 ms (phones at the slow end, cinema sensors with fast readout at the short end); a global shutter is `0`. |
| `rolling_shutter_visible_in_editor` | `false` | Shows the skew in the editor too (see below). |

The middle row shows the frame's moment, so the frame stays centered; rows above it are earlier and rows below it later. With motion blur on too, each row is blurred around its own moment.

## Camera frame rate and shutter angle

By default the shutter angle is a share of the rendered frame, so the exposure follows the game's frame rate. Give the camera a frame rate of its own and it follows the camera instead: 180 degrees at 24 fps is 1/48 s on any display.

| Property | Default | Effect |
|---|---|---|
| `frame_rate` | `0.0` | The camera's frame rate in frames per second, for example `23.976`, `24`, `25`, `29.97`, `30`, `48`, `50`, `59.94`, `60` or `120`. `0` uses the render rate. It also caps the exposure time and the rolling shutter's readout at one camera frame. |
| `frame_rate_hold` | `false` | With a `frame_rate`, the viewport shows a new image once per camera frame and holds it in between, as footage plays on a faster display: 24 fps on a 60 Hz screen judders. The game keeps running at its own rate, and motion blur stays speed times exposure time. Everything that viewport draws is held, 2D included, so draw a UI in another viewport. Not applied in the editor. |
| `exposure_shutter_angle` | `180.0` | The share of each frame the shutter is open, in degrees. It sets the exposure time of motion blur and of [flickering lights](Engine-Additions-Light-Flicker-and-Specular-Size). |
| `CameraAttributesPhysical.exposure_shutter_mode` | `SHUTTER_MODE_SPEED` | Which setting gives the exposure time. `SHUTTER_MODE_SPEED` uses `exposure_shutter_speed`. `SHUTTER_MODE_ANGLE` uses angle / 360 / `frame_rate` seconds (24 fps when `frame_rate` is `0`), which then sets the brightness under physical light units as well as the blur, and `exposure_shutter_speed` shows the speed that amounts to, read-only. |

`motion_blur_shutter_angle` is deprecated. Scenes that use it still load, and it is no longer saved.

The frame rate, the hold and the shutter modes work in Forward+, Mobile and Compatibility. They are tested natively on all three; web exports run the same engine code but have no test of their own.

## In the editor

Both effects come from the camera's motion, so in the editor they would smear and skew the 3D viewport every time you navigate it. They are therefore **off in the editor** unless you tick **Visible in Editor** in their group (`motion_blur_visible_in_editor`, `rolling_shutter_visible_in_editor`). Ticked, the editor viewport and camera previews show the effect, as they show depth of field and grain.

In the running project the tick boxes do nothing: an enabled effect always shows there.

## Example

```gdscript
var attributes := CameraAttributesPhysical.new()
attributes.exposure_shutter_speed = 50.0	# 1/50 s.
attributes.motion_blur_enabled = true	# Length from the shutter speed.
attributes.rolling_shutter_enabled = true
attributes.rolling_shutter_readout_time = 25.0	# A phone-like sensor.
$Camera3D.attributes = attributes

# A film look at any frame rate instead:
var film := CameraAttributesPractical.new()
film.motion_blur_enabled = true
film.exposure_shutter_angle = 180.0
```

## Accuracy

A square moving at a known speed renders a blur within 0.3% of the exact length (speed times exposure time), the same fraction of the frame at 720p and 1080p. A camera panning at a known rate leans vertical lines by readout time times screen speed within 1.1% (objects) and 0.5% (sky). WebGPU in Chrome matches native Vulkan.

## Cost

Turning either effect on turns on the motion vectors TAA uses, which costs a little in the scene pass. At Medium quality, motion blur costs roughly 1.4 times what TAA does; rolling shutter alone costs less than TAA. Web exports bake the extra shader variants automatically when the project uses these properties.

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Motion blur | yes | no | no | yes |
| Rolling shutter | yes | no | no | yes |

Mobile renders no motion vectors, and Compatibility has none either; both leave the image unchanged.

## Limitations

Like every screen-space motion blur:

- Transparent objects blur with whatever is behind them.
- Each pixel blurs along the dominant motion of its neighborhood, so two objects crossing near each other in different directions share one direction.
- Content a moving object uncovers is estimated from the pixels around it, and the rolling shutter repeats the nearest pixels there.
- A rotating object blurs along straight lines, not arcs.

## See also

- [Camera](Engine-Additions-Camera)
- [Autofocus and Handheld Shake](Engine-Additions-Camera3D-Autofocus-and-Shake): shake moves the camera, so it blurs too.
