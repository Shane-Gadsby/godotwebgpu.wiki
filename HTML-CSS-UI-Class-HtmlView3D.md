**Inherits:** [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html)

An [HtmlView](HTML-CSS-UI-Class-HtmlView) page on a surface in the 3D world: a panel, a curved screen or any mesh with UVs.

## Description

Owns a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) with an [HtmlView](HTML-CSS-UI-Class-HtmlView) in it ([`get_view`](#method-get-view)) and a mesh that shows the viewport's texture, and turns a ray into the mouse events the page would get on a 2D screen. Set [`document`](#property-document) (or call [`load_html_string`](#method-load-html-string)), [`size`](#property-size) in meters and [`resolution`](#property-resolution) in pixels, and pick a [`shape`](#property-shape).

**Rendering.** The page is drawn into the viewport only when it changed: the viewport updates once after the page painted (or a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) in one of its slots drew) and never otherwise, so an idle panel costs nothing per frame, and a panel no camera sees is not drawn and its page is paused until it is seen ([`redraw_when_offscreen`](#property-redraw-when-offscreen)). With [`mipmaps`](#property-mipmaps) on (the default, on the Forward+ and Mobile renderers) each redraw is copied into a texture with a mip chain (a [DrawableTexture2D](https://docs.godotengine.org/en/stable/classes/class_drawabletexture2d.html)) once the frame is over, and the surface samples that with anisotropic filtering, so small text stays readable at a slant and from a distance; the copy shows one frame after the viewport drew. The Compatibility renderer and headless runs sample the viewport's own texture, which has no mipmaps.

**Input.** A pointer is a ray in world space with an id: id `0` is the mouse, which is read from the camera ([`camera_path`](#property-camera-path), or the viewport's current [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html); a captured mouse points through the middle of the screen), and anything else (an XR controller, see [HtmlPointer3D](HTML-CSS-UI-Class-HtmlPointer3D), a gaze or a pinch) calls [`pointer_move`](#method-pointer-move), [`pointer_button`](#method-pointer-button) and [`pointer_scroll`](#method-pointer-scroll). The ray is mapped through the surface's UV to a page position and pushed into the viewport as ordinary mouse events, so hover, `:hover`, `:active`, click, double click, drag, wheel scrolling, text selection and focus behave exactly as in 2D. A press while a button is down on the panel keeps it, and the page follows the pointer past the edge (a flat or curved surface only). A panel in front of another on the same ray takes the pointer, and [`occlusion_mask`](#property-occlusion-mask) lets physics bodies in front block it too. Only one pointer drives the page at a time; of several the one that moved last wins, and one holding a button keeps it.

**Gamepad and keyboard.** While the panel has focus ([`grab_focus`](#method-grab-focus), or a press on it with [`focus_on_click`](#property-focus-on-click)) key, joypad and action events go to the page, so the D-pad moves focus between elements, accept presses, and the right stick scrolls, as on a 2D screen. One panel at a time has focus. Events the page does not handle go on to the game.

**HDR.** [`paper_white`](#property-paper-white) sets the nits the page's white is shown at on an HDR display, as [`HtmlView.paper_white`](HTML-CSS-UI-Class-HtmlView#property-paper-white) does for a screen-space view. SDR output is unchanged.

The surface faces `+Z` (the side to look at), is one sided unless [`double_sided`](#property-double-sided), and is lit by nothing but itself unless [`shading`](#property-shading) is [`SHADING_LIT`](#constant-shading-lit).

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [Anisotropy](HTML-CSS-UI-Class-HtmlView3D#enum-anisotropy) | [anisotropy](#property-anisotropy) | `0` |
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [background_color](#property-background-color) | `Color(1, 1, 1, 1)` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [brightness](#property-brightness) | `1.0` |
| [NodePath](https://docs.godotengine.org/en/stable/classes/class_nodepath.html) | [camera_path](#property-camera-path) | `NodePath("")` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [consume_input](#property-consume-input) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [curve_angle](#property-curve-angle) | `60.0` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [curve_segments](#property-curve-segments) | `32` |
| [Material](https://docs.godotengine.org/en/stable/classes/class_material.html) | [custom_material](#property-custom-material) |  |
| [Mesh](https://docs.godotengine.org/en/stable/classes/class_mesh.html) | [custom_mesh](#property-custom-mesh) |  |
| [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) | [document](#property-document) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [double_sided](#property-double-sided) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [focus_on_click](#property-focus-on-click) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [gamepad_input](#property-gamepad-input) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [lod_bias](#property-lod-bias) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [max_pointer_distance](#property-max-pointer-distance) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [max_redraw_rate](#property-max-redraw-rate) | `0.0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [mipmaps](#property-mipmaps) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [mouse_input](#property-mouse-input) | `true` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [occlusion_mask](#property-occlusion-mask) | `0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [paper_white](#property-paper-white) | `0.0` |
| [RedrawMode](HTML-CSS-UI-Class-HtmlView3D#enum-redrawmode) | [redraw_mode](#property-redraw-mode) | `0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [redraw_when_offscreen](#property-redraw-when-offscreen) | `false` |
| [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | [resolution](#property-resolution) | `Vector2i(1024, 576)` |
| [Shading](HTML-CSS-UI-Class-HtmlView3D#enum-shading) | [shading](#property-shading) | `0` |
| [Shape](HTML-CSS-UI-Class-HtmlView3D#enum-shape) | [shape](#property-shape) | `0` |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [size](#property-size) | `Vector2(1.6, 0.9)` |
| [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)[] | [stylesheets](#property-stylesheets) | `[]` |
| [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) | [texture_parameter](#property-texture-parameter) | `&"page"` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [transparent](#property-transparent) | `true` |

## Methods

| Returns | Method |
| --- | --- |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_blit_count](#method-get-blit-count)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_drag_route](#method-get-drag-route)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_hdr_multiplier](#method-get-hdr-multiplier)() const |
| [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html) | [get_mesh_instance](#method-get-mesh-instance)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_pointer_owner](#method-get-pointer-owner)() const |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_pointer_position](#method-get-pointer-position)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_redraw_count](#method-get-redraw-count)() const |
| [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) | [get_sub_viewport](#method-get-sub-viewport)() const |
| [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) | [get_texture](#method-get-texture)() const |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [get_view](#method-get-view)() const |
| void | [grab_focus](#method-grab-focus)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_focus](#method-has-focus)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_gamepad_input](#method-has-gamepad-input)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_mipmaps](#method-has-mipmaps)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_mouse_input](#method-has-mouse-input)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_on_screen](#method-is-on-screen)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_pointer_inside](#method-is-pointer-inside)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| void | [load_html_string](#method-load-html-string)(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html) | [page_to_world](#method-page-to-world)(page_position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [pointer_button](#method-pointer-button)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), button: `MouseButton`, pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [pointer_exit](#method-pointer-exit)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [pointer_move](#method-pointer-move)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), origin: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html), direction: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [pointer_scroll](#method-pointer-scroll)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), notches: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [raycast](#method-raycast)(origin: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html), direction: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html), max_distance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0) const |
| void | [release_focus](#method-release-focus)() |
| void | [request_redraw](#method-request-redraw)() |
| void | [set_hdr_test_environment](#method-set-hdr-test-environment)(active: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, reference_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0) |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [world_to_page](#method-world-to-page)(world_position: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html)) const |

## Signals

<a id="signal-pointer-entered"></a>
### pointer_entered(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

A pointer came onto the page.

<a id="signal-pointer-exited"></a>
### pointer_exited(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

A pointer left the page.

## Enumerations

<a id="enum-shape"></a>
### enum Shape

<a id="constant-shape-quad"></a>
- **SHAPE_QUAD** = `0`  
  A flat rectangle.
<a id="constant-shape-curved"></a>
- **SHAPE_CURVED** = `1`  
  An arc of a cylinder ([`curve_angle`](#property-curve-angle)).
<a id="constant-shape-custom"></a>
- **SHAPE_CUSTOM** = `2`  
  [`custom_mesh`](#property-custom-mesh).

<a id="enum-redrawmode"></a>
### enum RedrawMode

<a id="constant-redraw-on-change"></a>
- **REDRAW_ON_CHANGE** = `0`  
  The viewport draws once after the page changed.
<a id="constant-redraw-always"></a>
- **REDRAW_ALWAYS** = `1`  
  The viewport draws every frame, as a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) does by default.
<a id="constant-redraw-manual"></a>
- **REDRAW_MANUAL** = `2`  
  The viewport draws only on [`request_redraw`](#method-request-redraw).

<a id="enum-shading"></a>
### enum Shading

<a id="constant-shading-emissive"></a>
- **SHADING_EMISSIVE** = `0`  
  The page is the surface's own light, like a screen.
<a id="constant-shading-lit"></a>
- **SHADING_LIT** = `1`  
  The page is the surface's albedo, like a sign, shaded by the scene's lights.

<a id="enum-anisotropy"></a>
### enum Anisotropy

<a id="constant-anisotropy-default"></a>
- **ANISOTROPY_DEFAULT** = `0`  
  The viewport's own level.
<a id="constant-anisotropy-2x"></a>
- **ANISOTROPY_2X** = `1`  
  2x.
<a id="constant-anisotropy-4x"></a>
- **ANISOTROPY_4X** = `2`  
  4x.
<a id="constant-anisotropy-8x"></a>
- **ANISOTROPY_8X** = `3`  
  8x.
<a id="constant-anisotropy-16x"></a>
- **ANISOTROPY_16X** = `4`  
  16x.

## Property Descriptions

<a id="property-anisotropy"></a>
### anisotropy: [Anisotropy](HTML-CSS-UI-Class-HtmlView3D#enum-anisotropy) = `0`

Accessors: `set_anisotropy(value)`, `get_anisotropy()`

The anisotropic filtering the surface asks for. [`ANISOTROPY_DEFAULT`](#constant-anisotropy-default) leaves the viewport's level (project setting `rendering/textures/default_filters/anisotropic_filtering_level`); another value raises the viewport the panel is in to at least that, and never lowers it.

<a id="property-background-color"></a>
### background_color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = `Color(1, 1, 1, 1)`

Accessors: `set_background_color(value)`, `get_background_color()`

What is behind the page when [`transparent`](#property-transparent) is off.

<a id="property-brightness"></a>
### brightness: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `1.0`

Accessors: `set_brightness(value)`, `get_brightness()`

Scales an emissive page's light. Multiplied by [`get_hdr_multiplier`](#method-get-hdr-multiplier).

<a id="property-camera-path"></a>
### camera_path: [NodePath](https://docs.godotengine.org/en/stable/classes/class_nodepath.html) = `NodePath("")`

Accessors: `set_camera_path(value)`, `get_camera_path()`

The camera the mouse is read through. Empty is the viewport's current [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html).

<a id="property-consume-input"></a>
### consume_input: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_consume_input(value)`, `get_consume_input()`

Whether input the panel took (a click on it, a key it handled) is marked handled, so the game does not act on it too.

<a id="property-curve-angle"></a>
### curve_angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `60.0`

Accessors: `set_curve_angle(value)`, `get_curve_angle()`

The arc the page's width covers, in degrees, for [`SHAPE_CURVED`](#constant-shape-curved). Positive bends the edges towards the viewer (a curved monitor), negative away. The width is the arc length, so the screen keeps its [`size`](#property-size) while it bends.

<a id="property-curve-segments"></a>
### curve_segments: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `32`

Accessors: `set_curve_segments(value)`, `get_curve_segments()`

How many columns the curved mesh is made of.

<a id="property-custom-material"></a>
### custom_material: [Material](https://docs.godotengine.org/en/stable/classes/class_material.html)

Accessors: `set_custom_material(value)`, `get_custom_material()`

Replaces the built-in material. It gets the page in the shader parameter named [`texture_parameter`](#property-texture-parameter) and, if it has one, `brightness`.

<a id="property-custom-mesh"></a>
### custom_mesh: [Mesh](https://docs.godotengine.org/en/stable/classes/class_mesh.html)

Accessors: `set_custom_mesh(value)`, `get_custom_mesh()`

The surface for [`SHAPE_CUSTOM`](#constant-shape-custom): any mesh with UVs, whose `(0, 0)` is the page's top left. Pointers hit its triangles.

<a id="property-document"></a>
### document: [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument)

Accessors: `set_document(value)`, `get_document()`

The page, as [`HtmlView.document`](HTML-CSS-UI-Class-HtmlView#property-document).

<a id="property-double-sided"></a>
### double_sided: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_double_sided(value)`, `is_double_sided()`

Draws and picks the back as well.

<a id="property-focus-on-click"></a>
### focus_on_click: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_focus_on_click(value)`, `get_focus_on_click()`

Whether a press on the panel calls [`grab_focus`](#method-grab-focus), and a click anywhere else releases it.

<a id="property-gamepad-input"></a>
### gamepad_input: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_gamepad_input(value)`, `is_gamepad_input()`

Whether a focused panel gets key, joypad and action events.

<a id="property-lod-bias"></a>
### lod_bias: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_lod_bias(value)`, `get_lod_bias()`

Added to the mip level the surface samples: negative is sharper (and shimmers more), positive softer.

<a id="property-max-pointer-distance"></a>
### max_pointer_distance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_max_pointer_distance(value)`, `get_max_pointer_distance()`

How far a pointer reaches, in meters. `0` is unlimited.

<a id="property-max-redraw-rate"></a>
### max_redraw_rate: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_max_redraw_rate(value)`, `get_max_redraw_rate()`

The most redraws per second. A change that comes sooner waits. `0` is unlimited.

<a id="property-mipmaps"></a>
### mipmaps: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_mipmaps(value)`, `is_mipmaps()`

Whether the surface samples a mipmapped copy of the page (see the class description).

<a id="property-mouse-input"></a>
### mouse_input: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_mouse_input(value)`, `is_mouse_input()`

Whether the mouse is read through the camera. Other pointers are unaffected.

<a id="property-occlusion-mask"></a>
### occlusion_mask: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `set_occlusion_mask(value)`, `get_occlusion_mask()`

Physics layers whose bodies in front of the panel block pointers. `0` checks nothing.

<a id="property-paper-white"></a>
### paper_white: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_paper_white(value)`, `get_paper_white()`

**Experimental:** this property may be changed or removed in future versions.

The luminance in nits the page's white is shown at on an HDR display, for an emissive surface: the emission is scaled by paper white over the window's reference luminance. `0` uses the project setting `html_ui/hdr/paper_white_nits`, then the reference white. The scene's tonemapper still shapes what reaches the display: the Linear tonemapper keeps it exact. SDR output is unchanged. A lit surface is lit by the scene, not scaled.

<a id="property-redraw-mode"></a>
### redraw_mode: [RedrawMode](HTML-CSS-UI-Class-HtmlView3D#enum-redrawmode) = `0`

Accessors: `set_redraw_mode(value)`, `get_redraw_mode()`

When the viewport draws.

<a id="property-redraw-when-offscreen"></a>
### redraw_when_offscreen: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_redraw_when_offscreen(value)`, `get_redraw_when_offscreen()`

Keeps drawing, and running the page, while no camera sees the panel.

<a id="property-resolution"></a>
### resolution: [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) = `Vector2i(1024, 576)`

Accessors: `set_resolution(value)`, `get_resolution()`

The size of the page in pixels: the viewport and the [HtmlView](HTML-CSS-UI-Class-HtmlView) have it, and it is the page's CSS viewport. Clamped to 16 to 8192.

<a id="property-shading"></a>
### shading: [Shading](HTML-CSS-UI-Class-HtmlView3D#enum-shading) = `0`

Accessors: `set_shading(value)`, `get_shading()`

Whether the page is the surface's own light or its albedo.

<a id="property-shape"></a>
### shape: [Shape](HTML-CSS-UI-Class-HtmlView3D#enum-shape) = `0`

Accessors: `set_shape(value)`, `get_shape()`

The surface.

<a id="property-size"></a>
### size: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = `Vector2(1.6, 0.9)`

Accessors: `set_size(value)`, `get_size()`

The size of a quad or curved screen in meters (the width is the arc length of a curved one).

<a id="property-stylesheets"></a>
### stylesheets: [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)[] = `[]`

Accessors: `set_stylesheets(value)`, `get_stylesheets()`

Extra style sheets, as [`HtmlView.stylesheets`](HTML-CSS-UI-Class-HtmlView#property-stylesheets).

<a id="property-texture-parameter"></a>
### texture_parameter: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) = `&"page"`

Accessors: `set_texture_parameter(value)`, `get_texture_parameter()`

The shader parameter of [`custom_material`](#property-custom-material) that receives the page.

<a id="property-transparent"></a>
### transparent: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_transparent(value)`, `is_transparent()`

Whether the page's transparency shows (blended, premultiplied). Off draws it over [`background_color`](#property-background-color), opaque.

## Method Descriptions

<a id="method-get-blit-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_blit_count() const

**Experimental:** this method may be changed or removed in future versions.

How many times the mipmapped copy was made.

<a id="method-get-drag-route"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_drag_route(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) const

The state of an HTML drag that this panel's pointer carries off its surface, or an empty dictionary when there is none. While the ray is off the panel, the drag is handed to whatever it points at: another panel's page (as a drag from outside, so its `dragenter`, `dragover` and `drop` run), or a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) of the viewport the panel is in (`_can_drop_data` and `_drop_data`, found through the ray's position on the screen of the panel's [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html)), and a ghost of the dragged element follows the ray on a quad in the world.

Keys: `active` (`true`), `target_panel` (an [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) or `null`), `target_control` (a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) that accepts the drag, or `null`), `ghost` (the [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) carrying the ghost, or `null`), `ghost_quad` (its [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)) and `screen` (the ray's position on the screen).

<a id="method-get-hdr-multiplier"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_hdr_multiplier() const

**Experimental:** this method may be changed or removed in future versions.

The factor [`brightness`](#property-brightness) is multiplied by for HDR output: paper white over the window's reference luminance while the window's HDR output is on, `1.0` otherwise.

<a id="method-get-mesh-instance"></a>
### [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html) get_mesh_instance() const

The mesh that shows the page. An internal node: do not free it.

<a id="method-get-pointer-owner"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_pointer_owner() const

The id of the pointer that drives the page now, or `-1`.

<a id="method-get-pointer-position"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_pointer_position(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Where the pointer with `pointer_id` last was on the page, in page pixels from the top-left corner of the page ([`resolution`](#property-resolution) is its size). Returns `Vector2(0, 0)` for an id that has never pointed at this surface; check [`is_pointer_inside`](#method-is-pointer-inside) first if that matters.

<a id="method-get-redraw-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_redraw_count() const

**Experimental:** this method may be changed or removed in future versions.

How many times the viewport was asked to draw. For tuning and tests.

<a id="method-get-sub-viewport"></a>
### [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) get_sub_viewport() const

The viewport the page is drawn into. An internal node.

<a id="method-get-texture"></a>
### [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) get_texture() const

The texture the surface shows: the mipmapped copy once there is one, else the viewport's own.

<a id="method-get-view"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) get_view() const

The page. Everything [HtmlView](HTML-CSS-UI-Class-HtmlView) offers (elements, events, styles, accessibility, [`HtmlView.sound_theme`](HTML-CSS-UI-Class-HtmlView#property-sound-theme)) is reached through it. An internal node: do not free it.

<a id="method-grab-focus"></a>
### void grab_focus()

Sends key, joypad and action events to the page, and focuses its first element when none is. Takes focus from any other [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D).

<a id="method-has-focus"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_focus() const

Whether the page has the keyboard and gamepad.

<a id="method-has-gamepad-input"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_gamepad_input() const

Old name of `is_gamepad_input()`.

<a id="method-has-mipmaps"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_mipmaps() const

Old name of `is_mipmaps()`.

<a id="method-has-mouse-input"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_mouse_input() const

Old name of `is_mouse_input()`.

<a id="method-is-on-screen"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_on_screen() const

Whether a camera saw the panel the last time the renderer culled. Always `true` without a renderer that culls.

<a id="method-is-pointer-inside"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_pointer_inside(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Whether the pointer is on the page (or dragging off it with a button held).

<a id="method-load-html-string"></a>
### void load_html_string(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Loads a page, as [`HtmlView.load_html_string`](HTML-CSS-UI-Class-HtmlView#method-load-html-string).

<a id="method-page-to-world"></a>
### [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html) page_to_world(page_position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) const

The point on the surface, in world space, that shows the page pixel. For a custom mesh, the point of the triangle whose UVs contain it.

<a id="method-pointer-button"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) pointer_button(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), button: `MouseButton`, pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Presses or releases a mouse button for the pointer where it last was. Returns `false` when the pointer is not on the page or another pointer holds a button.

<a id="method-pointer-exit"></a>
### void pointer_exit(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

The pointer left the page: buttons it held are released and hover ends.

<a id="method-pointer-move"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) pointer_move(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), origin: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html), direction: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html))

Aims the pointer along a ray in world space. Returns `true` when it is on the page. Moves, enters and leaves are sent as mouse events.

<a id="method-pointer-scroll"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) pointer_scroll(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), notches: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Turns the wheel under the pointer by `notches` (48 px each, fractions allowed), as the DOM does: a positive `y` scrolls the page down, a positive `x` to the right.

<a id="method-raycast"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) raycast(origin: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html), direction: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html), max_distance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0) const

Where a ray (world space) first meets the surface: `{ hit, point, normal, uv, page_position, distance }`, or `{ hit = false }`. A one sided surface is missed from behind. A `max_distance` of `0` is unlimited.

<a id="method-release-focus"></a>
### void release_focus()

Stops sending key, joypad and action events to the page.

<a id="method-request-redraw"></a>
### void request_redraw()

Draws the viewport again (soon). The only thing that does in [`REDRAW_MANUAL`](#constant-redraw-manual).

<a id="method-set-hdr-test-environment"></a>
### void set_hdr_test_environment(active: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, reference_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0)

**Experimental:** this method may be changed or removed in future versions.

For tests and tools: answers as if the window's HDR output were `enabled` with the given reference luminance. `active` `false` asks the display again.

<a id="method-world-to-page"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) world_to_page(world_position: [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html)) const

The page position, in page pixels from the top-left corner (the same space as [`resolution`](#property-resolution)), of `world_position`, a point in world space. The point is taken as lying on the surface: it is projected onto it, so a point in front of or behind the page gives the position of the place straight above or below it. The result may lie outside `(0, 0)` to [`resolution`](#property-resolution) for a point beyond the edge.

---
*Generated from `modules/html_ui/doc_classes/HtmlView3D.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
