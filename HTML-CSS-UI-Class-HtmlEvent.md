**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

A DOM event delivered to listeners and `on:` handlers of an [HtmlView](HTML-CSS-UI-Class-HtmlView).

## Description

Events follow the DOM Standard dispatch: a capture phase from the document down to the target, the target, then a bubble phase for events that bubble. Event types: click, dblclick, contextmenu, mousedown, mouseup, mousemove, mouseover, mouseout, mouseenter, mouseleave, pointerdown, pointerup, pointermove, wheel, keydown, keyup, focus, blur, focusin, focusout, input, change, submit, scroll, transitionend and animationend.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [type](#property-type) |  |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [target](#property-target) |  |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [current_target](#property-current-target) |  |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [related_target](#property-related-target) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [event_phase](#property-event-phase) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [bubbles](#property-bubbles) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [cancelable](#property-cancelable) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [default_prevented](#property-default-prevented) |  |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [position](#property-position) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [button](#property-button) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [buttons](#property-buttons) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [detail](#property-detail) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [key](#property-key) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [code](#property-code) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [keycode](#property-keycode) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [repeat](#property-repeat) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [shift_key](#property-shift-key) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [ctrl_key](#property-ctrl-key) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [alt_key](#property-alt-key) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [meta_key](#property-meta-key) |  |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [delta](#property-delta) |  |
| [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) | [input_event](#property-input-event) |  |

## Methods

| Returns | Method |
| --- | --- |
| [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) | [create](#method-create)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), bubbles: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, cancelable: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) static |
| void | [stop_propagation](#method-stop-propagation)() |
| void | [stop_immediate_propagation](#method-stop-immediate-propagation)() |
| void | [prevent_default](#method-prevent-default)() |

## Enumerations

<a id="enum-phase"></a>
### enum Phase

- **PHASE_NONE** = `0`  
- **PHASE_CAPTURING** = `1`  
- **PHASE_AT_TARGET** = `2`  
- **PHASE_BUBBLING** = `3`  

## Property Descriptions

<a id="property-type"></a>
### type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `get_type()`

The event type, for example `"click"`.

<a id="property-target"></a>
### target: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_target()`

The element the event was dispatched to.

<a id="property-current-target"></a>
### current_target: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_current_target()`

The element whose listener is running.

<a id="property-related-target"></a>
### related_target: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_related_target()`

The other element of a mouseover, mouseout, mouseenter, mouseleave, focus or blur.

<a id="property-event-phase"></a>
### event_phase: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)

Accessors: `get_event_phase()`

1 capture, 2 at target, 3 bubble.

<a id="property-bubbles"></a>
### bubbles: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_bubbles()`

*No description.*

<a id="property-cancelable"></a>
### cancelable: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_cancelable()`

*No description.*

<a id="property-default-prevented"></a>
### default_prevented: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_default_prevented()`

*No description.*

<a id="property-position"></a>
### position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)

Accessors: `get_position()`

Mouse position in the view.

<a id="property-button"></a>
### button: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)

Accessors: `get_button()`

0 left, 1 middle, 2 right.

<a id="property-buttons"></a>
### buttons: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)

Accessors: `get_buttons()`

Bit mask of held buttons: 1 left, 2 right, 4 middle.

<a id="property-detail"></a>
### detail: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)

Accessors: `get_detail()`

Click count.

<a id="property-key"></a>
### key: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `get_key()`

The DOM [code skip-lint]key[/code] value.

<a id="property-code"></a>
### code: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `get_code()`

The DOM [code skip-lint]code[/code] value.

<a id="property-keycode"></a>
### keycode: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)

Accessors: `get_keycode()`

The Godot [`Key`](#enum-key).

<a id="property-repeat"></a>
### repeat: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_repeat()`

*No description.*

<a id="property-shift-key"></a>
### shift_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_shift_key()`

*No description.*

<a id="property-ctrl-key"></a>
### ctrl_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_ctrl_key()`

*No description.*

<a id="property-alt-key"></a>
### alt_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_alt_key()`

*No description.*

<a id="property-meta-key"></a>
### meta_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `get_meta_key()`

*No description.*

<a id="property-delta"></a>
### delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)

Accessors: `get_delta()`

Wheel scroll in pixels.

<a id="property-input-event"></a>
### input_event: [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html)

Accessors: `get_input_event()`

The Godot input event this came from, or `null`.

## Method Descriptions

<a id="method-create"></a>
### [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) create(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), bubbles: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, cancelable: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) static

Creates an event to pass to [`HtmlElement.dispatch_event`](HTML-CSS-UI-Class-HtmlElement#method-dispatch-event).

<a id="method-stop-propagation"></a>
### void stop_propagation()

Stops the event from reaching further elements.

<a id="method-stop-immediate-propagation"></a>
### void stop_immediate_propagation()

Stops the event from reaching further elements and from running the remaining listeners of the current one.

<a id="method-prevent-default"></a>
### void prevent_default()

Cancels the default action (for example a checkbox toggling). Ignored when [`cancelable`](#property-cancelable) is `false`.

---
*Generated from `modules/html_ui/doc_classes/HtmlEvent.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
