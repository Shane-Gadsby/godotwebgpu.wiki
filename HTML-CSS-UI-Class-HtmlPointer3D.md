**Inherits:** [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html)

A laser pointer for [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) panels: an XR controller, a gaze, a pinch or any aimed [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html).

## Description

Its `-Z` axis is the ray. Every frame it finds the nearest panel the ray hits and moves that panel's pointer ([`HtmlView3D.pointer_move`](HTML-CSS-UI-Class-HtmlView3D#method-pointer-move)), presses and releases the left button with the controller's trigger, scrolls with its thumbstick, and shows a thin beam and a dot where it lands. Put it under an [XRController3D](https://docs.godotengine.org/en/stable/classes/class_xrcontroller3d.html) and it reads [`button_action`](#property-button-action) and [`scroll_action`](#property-scroll-action) from it; anywhere else, drive it with [`set_pressed`](#method-set-pressed) and [`set_scroll_input`](#method-set-scroll-input) (a hand-tracking pinch, a gamepad-aimed laser, a test). A held button keeps the panel it went down on, so a drag carries on past the edge. Give each pointer its own [`pointer_id`](#property-pointer-id) (the mouse is `0`).

There is no pinch input of its own: aim the node along the hand (the wrist through a knuckle that a pinch does not move works well) and call [`set_pressed`](#method-set-pressed) while the thumb and index tips are close, with some hysteresis between pressing and releasing. Pulling the stick back scrolls down.

The trigger and thumbstick actions and a hand-tracking pinch are tested end to end against Monado's simulated OpenXR devices (an XR action map, [XRController3D](https://docs.godotengine.org/en/stable/classes/class_xrcontroller3d.html) and [XRHandTracker](https://docs.godotengine.org/en/stable/classes/class_xrhandtracker.html) in a running OpenXR session); it has not been tried on a real headset.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) | [button_action](#property-button-action) | `&"trigger_click"` |
| [NodePath](https://docs.godotengine.org/en/stable/classes/class_nodepath.html) | [controller_path](#property-controller-path) | `NodePath("")` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [enabled](#property-enabled) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [max_distance](#property-max-distance) | `10.0` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [pointer_id](#property-pointer-id) | `1` |
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [ray_color](#property-ray-color) | `Color(0.35, 0.75, 1, 0.85)` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [ray_width](#property-ray-width) | `0.004` |
| [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) | [scroll_action](#property-scroll-action) | `&"primary"` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [scroll_deadzone](#property-scroll-deadzone) | `0.25` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [scroll_speed](#property-scroll-speed) | `6.0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [show_ray](#property-show-ray) | `true` |

## Methods

| Returns | Method |
| --- | --- |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_hit_distance](#method-get-hit-distance)() const |
| [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html) | [get_hit_point](#method-get-hit-point)() const |
| [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) | [get_target](#method-get-target)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_target_hit](#method-has-target-hit)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_pressed](#method-is-pressed)() const |
| void | [set_pressed](#method-set-pressed)(pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_scroll_input](#method-set-scroll-input)(stick: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |

## Property Descriptions

<a id="property-button-action"></a>
### button_action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) = `&"trigger_click"`

Accessors: `set_button_action(value)`, `get_button_action()`

The controller button that presses.

<a id="property-controller-path"></a>
### controller_path: [NodePath](https://docs.godotengine.org/en/stable/classes/class_nodepath.html) = `NodePath("")`

Accessors: `set_controller_path(value)`, `get_controller_path()`

The [XRController3D](https://docs.godotengine.org/en/stable/classes/class_xrcontroller3d.html) to read. Empty uses the parent when it is one.

<a id="property-enabled"></a>
### enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_enabled(value)`, `is_enabled()`

Whether the pointer aims at panels. Off lets go of the panel it was on.

<a id="property-max-distance"></a>
### max_distance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `10.0`

Accessors: `set_max_distance(value)`, `get_max_distance()`

How far the ray reaches, in meters.

<a id="property-pointer-id"></a>
### pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `1`

Accessors: `set_pointer_id(value)`, `get_pointer_id()`

The id this pointer has on the panels.

<a id="property-ray-color"></a>
### ray_color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = `Color(0.35, 0.75, 1, 0.85)`

Accessors: `set_ray_color(value)`, `get_ray_color()`

The color of the beam and the dot.

<a id="property-ray-width"></a>
### ray_width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.004`

Accessors: `set_ray_width(value)`, `get_ray_width()`

The width of the beam in meters.

<a id="property-scroll-action"></a>
### scroll_action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) = `&"primary"`

Accessors: `set_scroll_action(value)`, `get_scroll_action()`

The controller's [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) input that scrolls.

<a id="property-scroll-deadzone"></a>
### scroll_deadzone: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.25`

Accessors: `set_scroll_deadzone(value)`, `get_scroll_deadzone()`

The thumbstick travel that does nothing.

<a id="property-scroll-speed"></a>
### scroll_speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `6.0`

Accessors: `set_scroll_speed(value)`, `get_scroll_speed()`

Wheel notches per second at full deflection.

<a id="property-show-ray"></a>
### show_ray: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_show_ray(value)`, `get_show_ray()`

Whether the beam and the dot are drawn.

## Method Descriptions

<a id="method-get-hit-distance"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_hit_distance() const

How far along the ray the target was hit.

<a id="method-get-hit-point"></a>
### [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html) get_hit_point() const

Where the ray hit the target, in world space.

<a id="method-get-target"></a>
### [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) get_target() const

The panel the pointer is on, or `null`.

<a id="method-has-target-hit"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_target_hit() const

Whether the ray is on the target's surface now (not dragging off it).

<a id="method-is-pressed"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_pressed() const

Whether the pointer's button is down on a panel.

<a id="method-set-pressed"></a>
### void set_pressed(pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Presses the button, as the trigger does. Combined with the controller's trigger.

<a id="method-set-scroll-input"></a>
### void set_scroll_input(stick: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

The thumbstick as the player holds it (x right, y up), for a pointer with no controller. Pulling back scrolls the page down.

---
*Generated from `modules/html_ui/doc_classes/HtmlPointer3D.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
