Godot WebGPU models a real camera: its lens, its sensor or film, the processing it does before it records, and the aids on its monitor. Most of it lives on `CameraAttributes` (so both `CameraAttributesPhysical` and `CameraAttributesPractical` have it), a few glare effects live on `Environment`, and autofocus, handheld shake and the monitoring overlays live on `Camera3D`.

Every feature is **off by default**. A project that does not turn one on renders exactly as before and pays nothing for it.

## Pages

- [Lens](Engine-Additions-Camera-Lens): sensor formats, vignetting, distortion, chromatic aberration, anamorphic lenses, ND filters and T-stops, diffraction, focus breathing, the Panini projection.
- [Bokeh and Glare](Engine-Additions-Camera-Bokeh-and-Glare): depth of field at the size a real lens makes, aperture blades, cat's eye bokeh, tilt-shift, starburst, halation, and the Environment's lens flare, veiling glare and diffusion filter.
- [Motion Blur and Rolling Shutter](Engine-Additions-Camera-Motion): blur from the shutter angle or shutter speed, and a CMOS sensor's row-by-row readout.
- [Exposure Automation](Engine-Additions-Camera-Exposure): auto exposure metering modes (centre-weighted, spot, highlight-weighted), auto white balance and local exposure.
- [White Balance](Engine-Additions-White-Balance): the manual colour temperature and tint, and lights (`Light3D.light_temperature_enabled`) and colours (`Color.from_temperature()`) that match it.
- [Film Grain and LUTs](Engine-Additions-Camera-Film-Grain-and-LUTs): film grain and digital sensor noise driven by the ISO, and camera LUTs with display or camera-log input and a `.cube` importer.
- [Finishing and Monitoring](Engine-Additions-Camera-Finishing-and-Monitoring): in-camera noise reduction and sharpening, then zebras, focus peaking, false colour and a histogram that scripts can read.
- [Autofocus and Handheld Shake](Engine-Additions-Camera3D-Autofocus-and-Shake): `Camera3D` autofocus modes, handheld shake with presets, and image stabilization.

## Where to set things

A `CameraAttributes` resource on a `Camera3D` (its **Attributes** property) applies to that camera. One on the `WorldEnvironment` applies to every camera without its own, including the editor viewport. The `Environment` effects (lens flare, veiling glare, diffusion filter) follow the environment as usual.

## Feature support

"Web" is a web export running on WebGPU, which uses the Forward+ renderer and supports everything Forward+ does.

| Feature | Where | Forward+ | Mobile | Compatibility | Web |
|---|---|---|---|---|---|
| Sensor format, anamorphic squeeze, focus breathing | `CameraAttributesPhysical` | yes | yes | yes | yes |
| ND filter, T-stops | `CameraAttributesPhysical` | yes¹ | yes¹ | yes¹ | yes¹ |
| Vignetting, distortion, chromatic aberration | `CameraAttributes` | yes | yes | yes | yes |
| Diffraction | `CameraAttributesPhysical` | yes | yes | yes | yes |
| Panini projection | `CameraAttributes` | yes | yes | yes | yes |
| Depth of field at the lens's size | `CameraAttributesPhysical` | yes | yes | no (no depth of field) | yes |
| Aperture blades, cat's eye bokeh | `CameraAttributes` | yes | yes² | no (no depth of field) | yes |
| Tilt-shift | `CameraAttributesPhysical` | yes | yes | no (no depth of field) | yes |
| Longitudinal chromatic aberration | `CameraAttributes` | yes | yes | no (no depth of field) | yes |
| Starburst, halation | `CameraAttributes` | yes | yes³ | no | yes |
| Lens flare, veiling glare, diffusion filter | `Environment` | yes | yes³ | no | yes |
| Motion blur, rolling shutter | `CameraAttributes` | yes | no | no | yes |
| Metering modes, auto white balance | `CameraAttributes` | yes | no | no | yes |
| Local exposure | `CameraAttributes` | yes | no | no | yes |
| Manual white balance | `CameraAttributes` | yes | yes | yes | yes |
| Light temperature without physical light units | `Light3D` | yes | yes | yes | yes |
| Film grain and sensor noise | `CameraAttributes` | yes | yes | yes | yes |
| Camera LUT | `CameraAttributes` | yes | yes⁴ | yes | yes |
| Noise reduction, sharpening | `CameraAttributes` | yes | yes | yes | yes |
| Zebras, focus peaking, false colour | `Camera3D` | yes | yes | yes | yes |
| Histogram, and reading it from a script | `Camera3D` | yes | yes | no | yes |
| Autofocus, handheld shake | `Camera3D` | yes | yes | yes | yes |

¹ Needs **Physical Light Units** (Project Settings > Rendering > Lights and Shadows).
² Works with both `CameraAttributesPractical` and `CameraAttributesPhysical` (Mobile ignored the physical focus model before 2026-10-28).
³ Mobile's frame clips highlights at about twice display white, so very bright sources make weaker glare than in Forward+.
⁴ Camera-log LUTs lose the brightest highlights on Mobile, for the same reason.

When a feature is not supported, the image is simply unchanged, with no error. For metering modes, auto white balance and local exposure the editor also shows a warning.

Compatibility has no glare because it tonemaps inside its scene shader: its post-processing only ever sees light clipped near white, without the bright highlights glare is made from. Several effects (lens effects, grain, LUT) make Compatibility run its post-processing pass, which costs a full-screen pass.

A camera that uses none of these pays nothing for them: passes that are off do not run, and the camera effects are compiled out of the tonemap pass.

## Physical or Practical

Both classes have every `CameraAttributes` feature. The difference is where the numbers come from:

- **`CameraAttributesPhysical`** describes a real camera: sensor, focal length, aperture, shutter speed, focus distance. Effects that depend on optics follow from those settings, and their strength sliders default to `1.0` = "what that camera would do". Vignetting follows the field angle and how far the lens is stopped down; distortion can be automatic for the focal length; cat's eye bokeh disappears two stops down; starburst grows as the aperture closes; motion blur can take its length from the shutter speed; the grain and halation follow the sensor size. Diffraction, tilt-shift, the lens group (max aperture, transmission loss, anamorphic squeeze, focus breathing) and the ND filter exist only here, because they need the optics.
- **`CameraAttributesPractical`** has no lens description. The same effects become free controls: vignetting has a strength and a falloff curve, distortion takes its coefficients directly, cat's eye is drawn as a lens wide open, starburst assumes a 50 mm lens at f/8, halation a 24 mm tall frame, and motion blur uses the shutter angle.

Use Physical when you want believable results from photographic settings, Practical when you want to dial a look directly.

## Processing order

A camera image is built in this order, and the effects apply in the same order here:

1. **Optics**, on the light before it reaches the sensor: depth of field with the aperture shape, cat's eye and tilt-shift; motion blur and rolling shutter; then the Panini projection, distortion, chromatic aberration and diffraction; starburst, halation, lens flare, veiling glare and the diffusion filter; vignetting.
2. **Sensor**: auto exposure metering, then local exposure, then white balance (manual and auto), then grain or sensor noise. All of this happens in linear scene light, before the tone curve. Local exposure is the one effect applied out of this order: right after the exposure, before the glare effects of step 1, so the light they add keeps its own brightness.
3. **Tone curve and LUT**: the Environment's tonemapper (a fixed curve, or the [Custom Tonemapper](Engine-Additions-Custom-Tonemapper)), then the camera's LUT (a camera-log LUT replaces the tonemapper instead), then the Environment's adjustments and its own colour correction LUT.
4. **In-camera finishing**: noise reduction, then sharpening, on the display image, at output resolution.
5. **Monitoring overlays**: zebras, focus peaking, false colour and the histogram, measured on the finished image and drawn last, under the 2D UI.

So noise reduction sees and smooths the grain, a LUT colours the grain as film stock colours its own, and zebras measure exactly what the viewer sees.

## Example: a documentary camera

```gdscript
var attributes := CameraAttributesPhysical.new()
attributes.sensor_format = CameraAttributesPhysical.SENSOR_FORMAT_SUPER_35
attributes.frustum_focal_length = 35.0
attributes.exposure_aperture = 2.8
attributes.vignetting_enabled = true
attributes.distortion_enabled = true          # Automatic for 35 mm on Super 35.
attributes.motion_blur_enabled = true         # Length from the 1/50 s shutter.
attributes.exposure_shutter_speed = 50.0
attributes.grain_enabled = true
attributes.grain_type = CameraAttributes.GRAIN_TYPE_DIGITAL
attributes.exposure_sensitivity = 1600.0
$Camera3D.attributes = attributes

$Camera3D.autofocus_mode = Camera3D.AUTOFOCUS_MODE_CONTINUOUS
$Camera3D.shake_enabled = true
$Camera3D.shake_preset = Camera3D.SHAKE_PRESET_SHOULDER_RIG
```

## See also

- [Engine Additions](Engine-Additions)
- [Physical light and camera units](https://docs.godotengine.org/en/stable/tutorials/3d/physical_light_and_camera_units.html) in the Godot documentation
