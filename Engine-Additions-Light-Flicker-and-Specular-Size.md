Two properties on `Light3D` for lights as a camera sees them: flicker from AC mains, and a specular highlight the size of the lamp.

## Light flicker

A lamp on AC mains pulses in brightness at twice the mains frequency, 100 Hz on 50 Hz mains. An eye averages that out, but a camera with a short exposure does not: the picture beats, and a rolling shutter shows it as bands. `Light3D` models this for any light.

| Property | Default | Effect |
|---|---|---|
| `flicker_frequency` | `FLICKER_OFF` | The mains the lamp runs on: `FLICKER_OFF`, `FLICKER_50_HZ`, `FLICKER_60_HZ` or `FLICKER_CUSTOM`. |
| `flicker_custom_frequency` | `50.0` | The mains frequency in Hz with `FLICKER_CUSTOM`. The lamp pulses at twice this. |
| `flicker_depth` | `0.5` | How far the brightness dips in each pulse, from `0` (steady) to `1` (fully off at the bottom). Incandescent lamps flicker little, about `0.1`; magnetic-ballast fluorescent tubes and cheap LED drivers a lot, `0.5` to `1`. |
| `flicker_phase` | `0.0` | The phase of the pulse, in degrees. Lights on different phases of a three-phase supply are 120 degrees apart, so their flicker partly cancels. |

`RenderingServer.light_set_flicker()` sets the same values on a light directly.

### What the camera shows

The brightness is averaged over the camera's exposure time, from the [shutter speed or shutter angle](Engine-Additions-Camera-Motion#camera-frame-rate-and-shutter-angle). An exposure that covers whole pulses is steady, and one that does not beats:

| 50 Hz mains | Result |
|---|---|
| 1/50 s or 1/100 s | Steady: the exposure covers whole 100 Hz pulses. |
| 1/200 s, 1/1000 s | Beats from frame to frame. |
| A camera frame rate off the mains | Beats, as 30 fps footage does under 50 Hz lights unless the shutter is set to match. |

### Bands under a rolling shutter

With a [rolling shutter](Engine-Additions-Camera-Motion#rolling-shutter) on, each row of the image exposes at its own time, so omni and spot lights that flicker are evaluated per pixel at their row's time and bands appear across the image. Area and directional lights keep the average over the frame.

### Example

```gdscript
var lamp := OmniLight3D.new()
lamp.flicker_frequency = Light3D.FLICKER_50_HZ
lamp.flicker_depth = 0.8
add_child(lamp)

var attributes := CameraAttributesPhysical.new()
attributes.exposure_shutter_speed = 1000.0  # 1/1000 s beats under 100 Hz pulses.
attributes.rolling_shutter_enabled = true   # And shows them as bands.
$Camera3D.attributes = attributes
```

## Specular size

`light_specular_size` is the size of an `OmniLight3D` or `SpotLight3D` in meters, as its specular highlight sees it. The default is `0.0`, a point.

A glossy surface then reflects the light as a highlight of about that size at its distance. A key light set to a softbox's size gives a softbox-sized catchlight in a character's eyes that shrinks as the light moves away, and a near-mirror no longer shows a clipped point. The highlight's peak falls as it widens, as it should for the same light spread over more of the surface. Diffuse light and shadows are unchanged; for soft shadows, use `light_size`.

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| Flicker over the exposure | yes | yes | yes | yes |
| Bands under a rolling shutter | yes | yes | no, it keeps the frame average | yes |
| Specular size | yes | yes | no | yes |

Flicker is tested natively on all three renderers. Web exports run the same shaders but have no flicker test of their own; specular size is compared against a native render on the web too.

## Cost

Neither costs anything while no light uses it: the code is compiled out of the scene shaders. The first time a visible omni or spot light uses a specular size or per-row flicker, the engine compiles new pipelines, and the general shader draws until they are ready. Once one light uses either, every omni and spot light in that view pays for the check.

## See also

- [Motion Blur and Rolling Shutter](Engine-Additions-Camera-Motion)
- [Camera](Engine-Additions-Camera)
- [Engine Additions](Engine-Additions)
