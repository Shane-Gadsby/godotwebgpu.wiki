A lens does more to light than focus it. Its aperture gives out-of-focus highlights a shape, its barrel clips them towards the frame's edges, a tilted lens tilts the plane of focus, its blades diffract bright points into starbursts, and stray light inside the lens and the film makes flare, veiling glare and halation. Each of these is modelled from the camera's physical settings where possible, with a strength slider on top.

All of them are off by default.

Part of [Camera](Engine-Additions-Camera).

| Effect | Where | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|---|
| Depth of field at the lens's size | `CameraAttributesPhysical`, Depth of Field group | yes | yes | no (no depth of field) | yes |
| Aperture blades (bokeh shape) | `CameraAttributes`, Aperture group | yes | yes¹ | no (no depth of field) | yes |
| Cat's eye bokeh | `CameraAttributes`, Cat's Eye group | yes | yes¹ | no | yes |
| Tilt-shift | `CameraAttributesPhysical`, Tilt-Shift group | yes | yes | no | yes |
| Longitudinal chromatic aberration | `CameraAttributes`, Longitudinal Chromatic Aberration group | yes | yes⁴ | no (no depth of field) | yes |
| Starburst | `CameraAttributes`, Starburst group | yes | yes² | no³ | yes |
| Halation | `CameraAttributes`, Halation group | yes | yes² | no³ | yes |
| Lens flare | `Environment`, Lens Flare group | yes | yes² | no³ | yes |
| Veiling glare | `Environment`, Veiling Glare group | yes | yes | no³ | yes |
| Diffusion filter | `Environment`, Diffusion Filter group | yes | yes | no³ | yes |

¹ Works with both `CameraAttributesPractical` and `CameraAttributesPhysical`. (Before 2026-10-28, Mobile's depth of field ignored `CameraAttributesPhysical`, so a physical camera had no blur at all on Mobile; it now matches Forward+.)
² Mobile stores the frame in a format that clips highlights at about twice display white, so very bright sources make weaker glare than in Forward+.
³ Compatibility tonemaps in its scene shader: its post-processing only sees light clipped near white, without the highlights glare is made of.
⁴ Mobile blends the sharp and the blurred image with one amount for all three colours, so with `CameraAttributesPhysical` the in-focus area is blended very slightly towards the half-resolution blur.

The aperture, cat's eye and tilt-shift change the depth of field, so they need depth of field to be on (blur on a Practical camera, or a Physical camera with a wide enough aperture).

## Depth of field at the lens's size

By default a `CameraAttributesPhysical` camera blurs a fixed number of pixels, as in upstream Godot: the lens's blur circle in millimetres, divided by 5, is used as a fraction of a 64-pixel radius. The sensor size and the render resolution do not enter it, so a small sensor shows no more blur than a full-frame one with the same lens, and the image gets sharper as the resolution goes up.

Turn on **Depth of Field > Physical Blur Size** (`dof_physical_blur_size`, default `false`) and the blur is the size a real lens makes. A point at distance *d* blurs into a circle of diameter

    c(d) = f² / (N · (u − f)) · |d − u| / d

on the sensor, with focal length *f* (`frustum_focal_length`), f-number *N* (`exposure_aperture`) and focus distance *u* (`frustum_focus_distance`). That circle covers the same share of the image as it covers of the sensor:

- **Sensor size counts.** On Micro Four Thirds (13 mm tall) the same lens and aperture blur 24 / 13 = 1.85 times as many pixels as on full frame (24 mm tall), as on a real crop sensor.
- **Resolution doesn't change the look.** At 1440p the blur is twice as many pixels as at 720p, so the picture looks the same at any resolution, including with 3D resolution scaling or FSR.
- The blur is measured against the sensor height, which the field of view is fitted to; for an anamorphic lens (`lens_anamorphic_squeeze` above 1) it is measured against the desqueezed width.

Example: a 50 mm lens at f/1.4 focused at 2.5 m, on full frame, rendering at 1280 × 720. A wall at 5 m blurs by 0.5 × 0.729 mm × (2.5 / 5) / 24 mm × 720 = **5.5 pixels** of radius; at 2560 × 1440, 11 pixels.

```gdscript
var lens := CameraAttributesPhysical.new()
lens.sensor_format = CameraAttributesPhysical.SENSOR_FORMAT_FULL_FRAME
lens.frustum_focal_length = 50.0
lens.exposure_aperture = 1.4
lens.frustum_focus_distance = 2.5
lens.dof_physical_blur_size = true
$Camera3D.attributes = lens
```

For a 16:9 frame cut from the full width of a sensor (a video mode), give the sensor size as that strip, `sensor_size = Vector2(36, 36 * 9.0 / 16.0)`, so the vertical field of view and the blur both use its 20.25 mm height.

### How far the blur can reach

**Project Settings > Rendering > Camera > Depth of Field > Depth of Field Physical Max Blur Size** (`rendering/camera/depth_of_field/depth_of_field_physical_max_blur_size`, default **6%**) is the largest blur radius, as a percentage of the image height: 65 pixels at 1080p, 86 at 1440p, 130 at 4K. It applies only to cameras with Physical Blur Size on; other cameras always reach 32 pixels. A bigger blur is clamped to it and looks smaller than it should. The default fits a long lens wide open: a 200 mm lens at f/2.8 focused at 5 m blurs the far background by about 80 pixels at 1440p (5.6% of the height).

That reach applies to **Box** and **Hexagon**. **Circle**, and a custom aperture (`aperture_enabled`), reach at most **3%** of the image height whatever the setting (a smaller setting still lowers it): their cost grows with the square of the reach, so 6% would cost them four times as much. A larger blur clamps visibly at 3%, so for big background blur with a long lens use Box or Hexagon. With the 200 mm f/2.8 example at 1440p, Hexagon draws all 80 pixels and Circle draws 43 (3% of 1440).

What it costs at 2560 × 1440 on WebGPU (desktop GPU, default setting):

| Shape and quality | Reach | Cost |
|---|---|---|
| Hexagon Low | 6% | 0.38 ms |
| Hexagon High | 6% | 1.54 ms |
| Circle Medium | 3% | 7.8 ms |
| Custom aperture (6 blades), Medium | 3% | 8.4 ms |
| Upstream Circle Medium (32 pixels) | | 4.0 ms |

- **Box** and **Hexagon** take the same number of samples at any value, spread wider, so they cost about the same. Spread wider, they draw small blurs more coarsely: at 6% each quality draws a small blur about as the next lower quality does at 3%, and **Very Low draws a blur under about 1% of the image height almost sharp**. Use Low or higher (or a smaller value) if small blurs matter.

### Keeping upstream's look (legacy gather)

**Depth of Field > Legacy Gather** (`dof_legacy_gather`, default `false`, shown once Physical Blur Size is on) keeps the lens's blur size but draws it the way upstream Godot draws its physically based depth of field:

- The gather always reaches 32 pixels; a larger blur is clamped there, at any resolution, and the project setting above does not apply.
- Box and Hexagon divide by every sample up to that reach, so a blur much smaller than 32 pixels is drawn mostly sharp (a 5-pixel blur keeps about a fifth of its width).
- Very Low and Low blur twice as wide as Medium and High.

Use it when a project's look was tuned through upstream's Box or Hexagon depth of field and should not change. It is **not physically correct**: the look depends on the render resolution and on the quality. Circle and custom apertures are affected only by the 32-pixel reach.

```gdscript
var attributes := CameraAttributesPhysical.new()
attributes.dof_physical_blur_size = true # the lens decides the blur's size
attributes.dof_legacy_gather = true # ...drawn through upstream's gather, as before
$Camera3D.attributes = attributes
```

Below the resource, it is `RenderingServer.camera_attributes_set_dof_legacy_gather()`.

### Notes

- Off by default. With it off, the blur is exactly upstream Godot's, pixel for pixel.
- With it on, the Box and Hexagon shapes also size their samples to the blur, so a small blur is drawn at its full size. With the old fixed reach, a 5-pixel blur kept only 4 of its 25 samples and looked nearly sharp. The Circle shape was already right.
- At **Very Low** quality the Circle shape's first ring of samples sits 8 pixels out, so it cannot draw a blur smaller than about 8 pixels (as in upstream). Use Low or better, or the Hexagon.
- Autofocus (`Camera3D.autofocus_mode`) moves `frustum_focus_distance`, and the blur follows it.
- Forward+ and Mobile give the same sizes, within a few percent of the formula on every shape and quality, and the web (WebGPU) matches Forward+. Compatibility has no depth of field, so the setting does nothing there.
- Below the resource, `RenderingServer.camera_attributes_set_dof_physical_blur_size(camera_attributes, enable, frame_fraction, frame_horizontal)` takes the blur circle of a point at infinity as a fraction of the frame height (or width); `CameraAttributesPhysical` computes it for you.

## Aperture blades

Out-of-focus highlights take the shape of the lens's diaphragm: a polygon with as many corners as it has blades, with straight or curved edges.

| Property | Default | Effect |
|---|---|---|
| `aperture_enabled` | `false` | Draws this camera's bokeh in the aperture's shape, instead of the project's `rendering/camera/depth_of_field/depth_of_field_bokeh_shape`. |
| `aperture_blade_count` | `6` | Number of blades. Most lenses have 5 to 11. `0`, `1` and `2` mean round. |
| `aperture_blade_curvature` | `0.0` | `0.0` straight edges (a sharp polygon), `1.0` round. Modern lenses use curved blades. |
| `aperture_rotation` | `0.0` | Rotation in degrees, counterclockwise. At `0.0` a corner points right. |

A vintage 50 mm f/1.4 with 6 straight blades: `aperture_blade_count = 6`, `aperture_blade_curvature = 0.0`. A modern lens with 9 rounded blades: `aperture_blade_count = 9`, `aperture_blade_curvature = 0.6`. An anamorphic lens (`CameraAttributesPhysical.lens_anamorphic_squeeze`) makes the bokeh oval automatically.

**Cost and limits:** the shape is drawn by the circular bokeh's half-resolution gather, whatever the project's shape setting, so it costs what the circle costs at the project's bokeh quality, and looks a little smaller and grainier than the full-resolution box and hexagon shapes.

![Aperture blades](images/camera/bokeh_blades.png)

## Cat's eye bokeh

Towards the frame's edges the lens barrel cuts off part of the aperture, so bokeh become lemon shaped, squeezed along the line to the centre. As on a real fast lens it is strongest wide open and gone about two stops down.

| Property | Default | Effect |
|---|---|---|
| `cats_eye_enabled` | `false` | Turns it on. |
| `cats_eye_strength` | `1.0` | `1.0` is the physical model, `2.0` the most it allows. |

With `CameraAttributesPhysical` it follows `exposure_aperture` and `lens_max_aperture`, like the physical vignetting. With `CameraAttributesPractical` it is drawn as a lens wide open.

Example: a Physical camera with `lens_max_aperture = 1.4`, `exposure_aperture = 1.4` and `cats_eye_enabled = true` shows strong cat's eyes in the corners; at `exposure_aperture = 2.8` they are round again.

![Cat's eye bokeh](images/camera/cats_eye.png)

## Tilt-shift

Tilting the lens against the sensor tilts the plane of sharp focus. A reverse tilt leaves only a thin band sharp across a scene seen from above, the "miniature" look; a forward tilt puts a whole receding ground plane in focus, as landscape photographers use it.

On `CameraAttributesPhysical` only, since it needs the focal length:

| Property | Default | Effect |
|---|---|---|
| `tilt_shift_enabled` | `false` | Turns it on. Depth of field then runs even where the untilted lens would be sharp everywhere. |
| `tilt_shift_tilt` | `0.0` | The tilt in degrees. Positive focuses the bottom of the frame nearer than the top (along a ground plane); negative gives the miniature band. Real lenses tilt up to 8-15 degrees, and small tilts already matter. |
| `tilt_shift_axis` | `0.0` | Direction of the tilt's axis, in degrees counterclockwise: `0.0` gives a horizontal band, `90.0` a vertical one. |

The plane's angle follows from the tilt, the focal length and `frustum_focus_distance`, as on a real tilt-shift lens. Use a wide aperture for a narrow band. Example, a city seen from a rooftop: 50 mm, `exposure_aperture = 1.4`, `frustum_focus_distance` on the street, `tilt_shift_tilt = -6.0`. An orthogonal camera ignores it.

![Tilt-shift: no tilt, -6 degrees, +1 degree](images/camera/tilt_shift.png)

## Longitudinal chromatic aberration (bokeh fringing)

A lens focuses each colour at a slightly different distance. In a normal (achromatic) camera lens red and blue focus together a little behind green, so out-of-focus edges get coloured fringes: **green behind the plane of focus, magenta ("purple") in front of it**, the bokeh fringing fast lenses are known for. It is drawn by the depth of field, so it only appears where the image is out of focus, and it shrinks as you stop down.

| Property | Default | Effect |
|---|---|---|
| `longitudinal_chromatic_aberration_enabled` | `false` | Turns it on. |
| `longitudinal_chromatic_aberration_strength` | `1.0` | `1.0` is an ordinary achromat (red and blue focus 1/2200 of the focal length behind green). Fast lenses wide open show several times that: `3` to `10` gives the strong fringing of fast primes. Apochromats are below `1`. |

With `CameraAttributesPhysical` the fringe follows the lens: its width is the circle-of-confusion difference of a focus shift of 1/2200 of the focal length, so it halves from f/1.4 to f/2.8 and grows with the focus distance relative to the focal length. With `CameraAttributesPractical` (no lens) red and blue blur 2.7% more than green in front of the focus and 2.7% less behind it, times the strength, so the in-focus band stays sharp.

Example: a portrait lens wide open with visible fringing.

```gdscript
var attributes := CameraAttributesPhysical.new()
attributes.frustum_focal_length = 85.0
attributes.exposure_aperture = 1.4
attributes.frustum_focus_distance = 2.0
attributes.longitudinal_chromatic_aberration_enabled = true
attributes.longitudinal_chromatic_aberration_strength = 6.0
$Camera3D.attributes = attributes
```

The fringe is exactly the model's: red and blue blur as much as green would at the shifted focus (measured on a defocused edge, 50 mm f/1.4 and f/2.8). Lateral chromatic aberration, which does not depend on focus or aperture, is the Lens page's `chromatic_aberration_*`.

**Cost:** two extra smoothsteps per depth-of-field sample while it is on; nothing when off.

## Starburst

Bright points get diffraction spikes ("sunstars"). Each straight edge of the aperture spreads light perpendicular to itself, so an even blade count gives as many spikes as blades and an odd count twice as many (7 blades: 14 spikes). The spikes get stronger as the aperture closes: f/16 gives twice the spike light of f/8. Their light is taken from the highlight itself, so a flat bright area is unchanged and the picture never gets brighter overall.

| Property | Default | Effect |
|---|---|---|
| `starburst_enabled` | `false` | Turns it on. The spikes follow the Aperture group's blade count, curvature and rotation, whether or not `aperture_enabled` is on. |
| `starburst_strength` | `20.0` | `1.0` is the physical amount, which only something as bright as the sun shows. The default `20` makes ordinary game lights show spikes (they usually want `10` to `50`). At most 90% of a highlight's light goes into spikes. |

With `CameraAttributesPhysical` the spike light follows the f-number and focal length; with `CameraAttributesPractical` a 50 mm lens at f/8 is assumed. Round blades (count `0`, or curvature `1.0`) have no spikes, and curved blades weaken them.

Example, a street light at night: `exposure_aperture = 16`, `aperture_blade_count = 7`, `starburst_enabled = true`, `starburst_strength = 30`.

**Cost:** the most expensive effect on this page: 16 filtered texture reads per spike line per pixel (48 for 6 blades, 112 for 7).

![Starburst](images/camera/starburst.png)

## Halation

The red-orange glow film shows around highlights: light reflects off the back of the film base and exposes the emulsion again, mostly its red layer. Light is moved into the halo, not added, so flat areas keep their colour.

| Property | Default | Effect |
|---|---|---|
| `halation_enabled` | `false` | Turns it on. |
| `halation_strength` | `1.0` | `1.0` sends 8% of the light into the halo, as film without its anti-halation backing (CineStill-like). |
| `halation_radius` | `1.0` | Scales the halo. At `1.0` it is the physical size, about 0.2 mm on the film, so a larger `sensor_format` has a tighter halo. Practical assumes a 24 mm tall frame. |
| `halation_high_quality` | `false` | Builds the glare at full resolution instead of half, which lowers the smallest halo the renderer can draw from about 4 px to about 1.9 px (see [Glare sizes](#glare-sizes)). It matters for small halos at low resolutions: at 720p the physical radius-1 halo (3.4 px) is drawn at its size instead of about 4 px. Costs a full-resolution blur and a 4x larger glare chain while halation is on (about 0.2 ms more at 1080p on a desktop GPU). Forward+ and web only; Mobile's chain already reaches about 2 px. |

Pairs well with film grain (`grain_type` Film) for a film look; see [Film Grain and LUTs](Engine-Additions-Camera-Film-Grain-and-LUTs).

**Limits:** a halo smaller than the renderer's smallest one is drawn at that size; see [Glare sizes](#glare-sizes).

## Lens flare

Bright light makes ghosts: reflections between lens surfaces that land mirrored through the frame's centre, each scaled, defocused and tinted by its coating, and a halo ring. Flare is computed from the image, so it follows every bright thing in the frame: lights, emissive materials, the sky's sun.

On `Environment`:

| Property | Default | Effect |
|---|---|---|
| `lens_flare_enabled` | `false` | Turns it on. |
| `lens_flare_threshold` | `1.0` | Only light brighter than this, where `1.0` is display white after exposure, makes flare. |
| `lens_flare_intensity` | `1.0` | Light in each ghost. `1.0` is 0.1% of the source per ghost, an older single-coated lens; modern multicoating is about a tenth of that. |
| `lens_flare_ghost_count` | `4` | Number of ghosts, up to 8. |
| `lens_flare_halo_intensity` | `1.0` | Light in the halo ring, on the same scale as the intensity. |
| `lens_flare_chromatic_aberration` | `1.0` | Fringes the ghosts red and blue; `1.0` is a 2% size difference per colour. |

Example: `lens_flare_enabled = true`, `lens_flare_intensity = 10.0`, `lens_flare_ghost_count = 6`, `lens_flare_halo_intensity = 3.0`.

![Lens flare, default scene, and a combined look](images/camera/flare_and_look.png)

## Veiling glare

Light scattered inside the lens spreads over the whole frame and lifts its blacks by a fraction of the frame's average brightness: the washed-out shadows of a shot towards a bright window.

On `Environment`: `veiling_glare_enabled` (default `false`) and `veiling_glare_strength` (default `1.0`, which spreads 2% of the light, a modern lens; old or uncoated lenses reach `5`-`10`).

## Diffusion filter

A Pro-Mist-style filter in front of the lens scatters part of all light into a wide soft halo: highlights bloom and the shadows near them lift. The light is spread, not added.

On `Environment`:

| Property | Default | Effect |
|---|---|---|
| `diffusion_filter_enabled` | `false` | Turns it on. |
| `diffusion_filter_strength` | `0.25` | The filter's grade, as printed on real filters: `0.125`, `0.25`, `0.5`, `1.0`, `2.0`. Each grade scatters 15% of the light. |
| `diffusion_filter_black` | `false` | A "black" filter (Black Pro-Mist): half the scatter into a tighter halo, so highlights bloom but shadows stay dark. |

![Halation, diffusion filter, veiling glare](images/camera/halation_diffusion_veiling.png)

## Glare sizes

Halation, the diffusion filter and the lens flare's ghosts each blur the light by a size given relative to the frame height, so they look the same at 720p and at 4K. They are within a few percent of their modelled size at every resolution, in Forward+, Mobile and on the web.

The smallest halo a renderer can draw is the sharpest level of its glare chain. A smaller one (a low `halation_radius`, or a large `sensor_format`) is drawn at that size:

| Renderer | Smallest halo (Gaussian sigma) |
|---|---|
| Forward+, web | about 4 px |
| Forward+, web, with `halation_high_quality` | about 1.9 px |
| Mobile | about 2 px |

The physical halo (`halation_radius` `1.0` on a 24 mm tall frame) is 0.47% of the frame height: 3.4 px at 720p, 5 px at 1080p, 10 px at 2160p. So from 1080p up, radius `1.0` is above the standard floor and `halation_high_quality` changes nothing for it; at 720p and below, or below radius `1.0`, it does.

Projects made before 2026-10-28 may see halation, the diffusion filter and the flare ghosts up to about 10% larger at 1080p and above: they used to come out too small there, and were correct only at 720p. On Mobile, large halos and diffusion also now sit centred on their light instead of a few pixels below and to the right of it. Starburst and veiling glare are unchanged, and scenes without glare render exactly as before.

## Cost

The aperture, cat's eye and tilt-shift add to the depth of field pass. Any of the glare effects (starburst, halation, lens flare, veiling glare, diffusion) builds one shared half-resolution blur chain (quarter resolution on Mobile) for that frame; with `halation_high_quality` the chain starts at full resolution instead (Forward+), and every glare effect of that camera reads it; their sizes stay the same. Each effect then reads it in the tonemap pass: halation, the diffusion filter and the flare read two levels of the chain and blend them to get the exact size (up to 48 reads per pixel for the flare). The starburst is the costly one. On Mobile, glare turns off the single-pass post-processing.

On an RTX 4080 SUPER at 1920x1080, halation costs about 0.08 ms of GPU time with the standard chain and 0.26 ms with `halation_high_quality` (measured before the two-level reads; not yet re-measured).

## On the web

Everything above runs in the WebGPU export and measures the same as native Vulkan. The starburst's spikes are slightly brighter in Chrome, whose texture filtering differs a little. Halo sizes measure within a few percent of native.

## See also

- [Camera](Engine-Additions-Camera)
- [Lens](Engine-Additions-Camera-Lens)
