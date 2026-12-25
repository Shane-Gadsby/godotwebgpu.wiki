**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

**Experimental:** this class may be changed or removed in future versions.

The data of one drag and drop in an [HtmlView](HTML-CSS-UI-Class-HtmlView), shared by every drag event.

## Description

A drag starts when the pointer moves with the button down on an element that has `draggable="true"`, when a touch is held on one (a long press), or when a focused one is picked up with the keyboard or a gamepad (see [`HtmlView.pick_up`](HTML-CSS-UI-Class-HtmlView#method-pick-up)). The page sees `dragstart`, `drag` and `dragend` on the dragged element, and `dragenter`, `dragover`, `dragleave` and `drop` on the elements it is carried over, in the order of the HTML Standard's drag and drop processing model. Every one of those events has this object as [`HtmlEvent.data_transfer`](HTML-CSS-UI-Class-HtmlEvent#property-data-transfer).

An element accepts a drop by canceling `dragover` ([`HtmlEvent.prevent_default`](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default)) while the data is over it. The element that canceled gets the CSS pseudo-class `:-godot-drop-target`, the dragged element `:-godot-dragging`.

Unlike a browser's `DataTransfer` this holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), Objects and Resources included, and [`get_data`](#method-get-data) works in every drag event, so a target can look at the item before it decides to accept it. The data stays inside the engine: nothing is serialized.

Godot's own drag and drop takes over where the pointer leaves the view. A normal [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) under the pointer is asked `_can_drop_data` and `_drop_data` with this object as the `data` argument. In the other direction, a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) that drags a value over an [HtmlView](HTML-CSS-UI-Class-HtmlView) gives the page `dragenter`, `dragover` and `drop` with a transfer that holds that value as `"application/x-godot-variant"` (and as `"text/plain"` when it is a [String](https://docs.godotengine.org/en/stable/classes/class_string.html), and one entry per [String](https://docs.godotengine.org/en/stable/classes/class_string.html) key when it is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)).

**Styling the drag image.** The default drag image is a translucent snapshot of the dragged element, drawn under the pointer ([`HtmlView.drag_ghost_opacity`](HTML-CSS-UI-Class-HtmlView#property-drag-ghost-opacity)). It is captured with the pseudo-class `:-godot-drag-image` set on the element (or on the element given to [`set_drag_image`](#method-set-drag-image)), so `.card:-godot-drag-image { transform: rotate(4deg); box-shadow: 0 8px 16px #0008; }` restyles the ghost without touching the original.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [drop_effect](#property-drop-effect) | `"none"` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [effect_allowed](#property-effect-allowed) | `"uninitialized"` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [glide](#property-glide) | `-1.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [pull](#property-pull) | `-1.0` |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [source](#property-source) |  |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [types](#property-types) | `PackedStringArray()` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [weight](#property-weight) | `-1.0` |

## Methods

| Returns | Method |
| --- | --- |
| void | [clear_data](#method-clear-data)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [get_data](#method-get-data)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_data](#method-has-data)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| void | [set_data](#method-set-data)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), data: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| void | [set_drag_image](#method-set-drag-image)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(0, 0)) |

## Property Descriptions

<a id="property-drop-effect"></a>
### drop_effect: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `"none"`

Accessors: `set_drop_effect(value)`, `get_drop_effect()`

The operation of the drag: `none`, `copy`, `link` or `move`. Each `dragover` starts with the first one [`effect_allowed`](#property-effect-allowed) permits, chosen by the modifier keys (Ctrl copies, Alt links, Shift moves) as browsers do; a listener may set it. A drop is accepted only when `dragover` is canceled and the effect is permitted. In `dragend` it is the operation that happened, `none` for a drag that was canceled or dropped nowhere.

<a id="property-effect-allowed"></a>
### effect_allowed: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `"uninitialized"`

Accessors: `set_effect_allowed(value)`, `get_effect_allowed()`

Which operations the source allows: `none`, `copy`, `copyLink`, `copyMove`, `link`, `linkMove`, `move`, `all` or `uninitialized` (everything). Set it in `dragstart`.

<a id="property-glide"></a>
### glide: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `-1.0`

Accessors: `set_glide(value)`, `get_glide()`

How long the image glides at the end of this drag, in milliseconds. Below 0, [`HtmlView.drag_glide`](HTML-CSS-UI-Class-HtmlView#property-drag-glide) decides.

<a id="property-pull"></a>
### pull: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `-1.0`

Accessors: `set_pull(value)`, `get_pull()`

How far the image leans to a slot that would take it, in this drag. Below 0, [`HtmlView.drag_pull`](HTML-CSS-UI-Class-HtmlView#property-drag-pull) decides. Set it in `dragstart`.

<a id="property-source"></a>
### source: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_source()`

The element being dragged, or `null`.

<a id="property-types"></a>
### types: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = `PackedStringArray()`

Accessors: `get_types()`

The types stored, in the order they were set.

<a id="property-weight"></a>
### weight: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `-1.0`

Accessors: `set_weight(value)`, `get_weight()`

How much the image trails the pointer in this drag. Below 0, [`HtmlView.drag_weight`](HTML-CSS-UI-Class-HtmlView#property-drag-weight) decides. Set it in `dragstart`.

## Method Descriptions

<a id="method-clear-data"></a>
### void clear_data(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Removes the data of `type`, or all of it when `type` is empty.

<a id="method-get-data"></a>
### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) get_data(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns what is stored under `type`, or `null`.

<a id="method-has-data"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_data(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns `true` when something is stored under `type`.

<a id="method-set-data"></a>
### void set_data(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), data: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Stores `data` under `type` (a MIME-like name, lower-cased; `"text"` means `"text/plain"`). Call it in `dragstart`.

<a id="method-set-drag-image"></a>
### void set_drag_image(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(0, 0))

Uses `element` (a rendered element, often one parked off-screen) as the drag image instead of the dragged element. `offset` is the point of the image that sits under the pointer. Call it in `dragstart`.

---
*Generated from `modules/html_ui/doc_classes/HtmlDataTransfer.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
