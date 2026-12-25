**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

A DOM event delivered to listeners and `on:` handlers of an [HtmlView](HTML-CSS-UI-Class-HtmlView).

## Description

Events follow the DOM Standard dispatch: a capture phase from the document down to the target, the target, then a bubble phase for events that bubble. Event types: click, dblclick, contextmenu, mousedown, mouseup, mousemove, mouseover, mouseout, mouseenter, mouseleave, pointerdown, pointerup, pointermove, wheel, keydown, keyup, focus, blur, focusin, focusout, input, change, submit, scroll, scrollend, scrollsnapchange, scrollsnapchanging, transitionend and animationend. Screens and input add action, actionup, holdstart, holdprogress, holdcomplete, holdcancel, cancel and close (a `<dialog>`), and screen-enter and screen-leave (the document element of a screen in an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack)). `contextmenu` is fired on a right click, a long press, the Menu key, Shift+F10 and the gamepad's Y button; its default action opens the context menu of a text field (`<input>` or `<textarea>`: Undo, Redo, Cut, Copy, Paste, Select All), so [`prevent_default`](#method-prevent-default) on it, or `data-godot-context-menu="off"` on the field, keeps the menu from opening. The menu is the field's `::-godot-context-menu` part, with `::-godot-context-item` rows, and a page styles it with CSS.

Drag and drop: dragstart, drag and dragend on the dragged element; dragenter, dragover, dragleave and drop on the elements it passes over (all bubble; see [HtmlDataTransfer](HTML-CSS-UI-Class-HtmlDataTransfer)). Gestures: `-godot-long-press`, `-godot-doubletap`, `-godot-swipe`, `-godot-gesturestart`, `-godot-pinch`, `-godot-rotate`, `-godot-gestureend` and `-godot-pan`; they are dispatched at the element under the gesture's start and bubble, and every one but `-godot-gestureend` is cancelable. [`prevent_default`](#method-prevent-default) on `-godot-long-press` stops the context menu and the pick-up of a draggable, on `-godot-gesturestart` stops that gesture's pinch and rotate events, on `-godot-pan` stops the scroll it would make. The thresholds are project settings under `html_ui/gestures/`.

**Coordinates and units.** Every position (for example [`position`](#property-position)) is in the view's own space: pixels from the top-left corner of the [HtmlView](HTML-CSS-UI-Class-HtmlView), with the page's scrolling applied. One unit is one CSS pixel, the same space that [`HtmlElement.get_bounding_rect`](HTML-CSS-UI-Class-HtmlElement#method-get-bounding-rect), [`HtmlView.get_element_at_point`](HTML-CSS-UI-Class-HtmlView#method-get-element-at-point) and `getBoundingClientRect()` use, so a position can be compared with a rectangle directly. It is not the window's or the screen's space. Angles are in radians, speeds in pixels per second, times in seconds. A member that does not apply to the event's type keeps its default (an empty string, `0`, `false` or `null`); reading it is not an error.

```
func _on_slot_click(event: HtmlEvent) -> void:
    var slot := event.current_target
    var inside := event.position - slot.get_bounding_rect().position  # where in the slot
    print("clicked at ", inside, " with button ", event.button)
```

An event is only good while it is being dispatched: [`target`](#property-target) and [`current_target`](#property-current-target) are handles that go invalid when their element is removed, and calling [`prevent_default`](#method-prevent-default) or the two `stop_*` methods once dispatch has finished only changes the flags: nothing acts on them any more.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [action](#property-action) | `""` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [alt_key](#property-alt-key) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [bubbles](#property-bubbles) | `false` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [button](#property-button) | `0` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [buttons](#property-buttons) | `0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [cancelable](#property-cancelable) | `false` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [code](#property-code) | `""` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [ctrl_key](#property-ctrl-key) | `false` |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [current_target](#property-current-target) |  |
| [HtmlDataTransfer](HTML-CSS-UI-Class-HtmlDataTransfer) | [data_transfer](#property-data-transfer) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [default_prevented](#property-default-prevented) | `false` |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [delta](#property-delta) | `Vector2(0, 0)` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [detail](#property-detail) | `0` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [direction](#property-direction) | `""` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [event_phase](#property-event-phase) | `0` |
| [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) | [input_event](#property-input-event) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [input_name](#property-input-name) | `""` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_primary](#property-is-primary) | `true` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [key](#property-key) | `""` |
| `Key` | [keycode](#property-keycode) | `0` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [message](#property-message) | `""` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [meta_key](#property-meta-key) | `false` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [new_state](#property-new-state) | `""` |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [new_value](#property-new-value) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [old_state](#property-old-state) | `""` |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [old_value](#property-old-value) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [player](#property-player) | `0` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [pointer_id](#property-pointer-id) | `0` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [pointer_type](#property-pointer-type) | `""` |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [position](#property-position) | `Vector2(0, 0)` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [pressure](#property-pressure) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [progress](#property-progress) | `0.0` |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [related_target](#property-related-target) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [repeat](#property-repeat) | `false` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [return_value](#property-return-value) | `""` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [rotation](#property-rotation) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [rotation_delta](#property-rotation-delta) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [scale](#property-scale) | `1.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [scale_delta](#property-scale-delta) | `1.0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [shift_key](#property-shift-key) | `false` |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [snap_target_block](#property-snap-target-block) |  |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [snap_target_inline](#property-snap-target-inline) |  |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [source](#property-source) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [strength](#property-strength) | `0.0` |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [target](#property-target) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [touch_count](#property-touch-count) | `0` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [type](#property-type) | `""` |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [velocity](#property-velocity) | `Vector2(0, 0)` |
| [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) | [view_transition](#property-view-transition) |  |

## Methods

| Returns | Method |
| --- | --- |
| [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) | [create](#method-create)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), bubbles: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, cancelable: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) static |
| void | [prevent_default](#method-prevent-default)() |
| void | [stop_immediate_propagation](#method-stop-immediate-propagation)() |
| void | [stop_propagation](#method-stop-propagation)() |

## Enumerations

<a id="enum-phase"></a>
### enum Phase

<a id="constant-phase-none"></a>
- **PHASE_NONE** = `0`  
  The event is not being dispatched.
<a id="constant-phase-capturing"></a>
- **PHASE_CAPTURING** = `1`  
  The event is going down from the document to the target, so listeners added with `capture` set to `true` on the ancestors of the target are called.
<a id="constant-phase-at-target"></a>
- **PHASE_AT_TARGET** = `2`  
  The event is at its target, the element it was dispatched on.
<a id="constant-phase-bubbling"></a>
- **PHASE_BUBBLING** = `3`  
  The event is going back up from the target to the document, so ordinary listeners of the ancestors are called. Only events with [`bubbles`](#property-bubbles) set to `true` do this.

## Property Descriptions

<a id="property-action"></a>
### action: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_action()`

**Experimental:** this property may be changed or removed in future versions.

For `action`, `actionup` and `hold*` events: the [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) action. `action` fires when the action is pressed (with [`repeat`](#property-repeat) set for auto-repeat), `actionup` when it is released; both bubble, and `action` is cancelable.

<a id="property-alt-key"></a>
### alt_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_alt_key()`

If `true`, <kbd>Alt</kbd> was held when the event happened. Set for keyboard and pointer events.

<a id="property-bubbles"></a>
### bubbles: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_bubbles()`

If `true`, the event goes on to the parent elements after the target, up to the document. Events made with [`create`](#method-create) bubble only if asked to. Of the events the engine fires, `focus`, `blur`, `mouseenter` and `mouseleave` do not bubble, as in the DOM; most others do.

<a id="property-button"></a>
### button: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_button()`

Which mouse button changed, in the DOM's numbers: 0 left, 1 middle, 2 right, 3 back, 4 forward. These are *not* the bits of [`buttons`](#property-buttons). `0` on moves, wheel turns and events that are not mouse button events, and on a `click` made by the keyboard or a gamepad; `2` on a `contextmenu` from the mouse or the Menu key.

<a id="property-buttons"></a>
### buttons: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_buttons()`

Bit mask of the mouse buttons held when the event happened: 1 left, 2 right, 4 middle (Godot's `MouseButtonMask` bits, which are the DOM's). `0` when none is held and for events that did not come from a mouse.

<a id="property-cancelable"></a>
### cancelable: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_cancelable()`

If `true`, [`prevent_default`](#method-prevent-default) can cancel the default action of the event.

<a id="property-code"></a>
### code: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_code()`

The DOM `code` value: the physical key, whatever the player's layout (`"KeyA"`, `"Enter"`, `"ArrowLeft"`, `"Space"`). Empty on events that are not key events.

<a id="property-ctrl-key"></a>
### ctrl_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_ctrl_key()`

If `true`, <kbd>Ctrl</kbd> was held when the event happened. Set for keyboard and pointer events.

<a id="property-current-target"></a>
### current_target: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_current_target()`

The element whose listener is running now. Use this, not [`target`](#property-target), in a handler on a container. A handle: it is invalid if the element has been removed since, so check [`HtmlElement.is_valid`](HTML-CSS-UI-Class-HtmlElement#method-is-valid) before using one you kept.

<a id="property-data-transfer"></a>
### data_transfer: [HtmlDataTransfer](HTML-CSS-UI-Class-HtmlDataTransfer)

Accessors: `get_data_transfer()`

**Experimental:** this property may be changed or removed in future versions.

The data of the drag, on every drag and drop event (`dragstart`, `drag`, `dragenter`, `dragover`, `dragleave`, `drop`, `dragend`). `null` on every other event. A target accepts a drop only if [`prevent_default`](#method-prevent-default) is called in `dragover`.

<a id="property-default-prevented"></a>
### default_prevented: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_default_prevented()`

If `true`, [`prevent_default`](#method-prevent-default) was called on a cancelable event, so its default action is skipped.

<a id="property-delta"></a>
### delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = `Vector2(0, 0)`

Accessors: `get_delta()`

How far something moved, as a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) in pixels. `wheel`: one notch is 48 pixels (times the event's factor, so a trackpad gives fractions); positive `y` scrolls the page down and positive `x` to the right, as in the DOM, and Shift turns a vertical notch into a horizontal one. `-godot-swipe`: the whole movement of the finger; `-godot-pan`: the movement of this step. `transitionend` and `animationend`: `x` is the elapsed time in *seconds* (`elapsedTime` in the DOM) and [`key`](#property-key) names the property or animation. `Vector2(0, 0)` on every other event.

<a id="property-detail"></a>
### detail: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_detail()`

The click count: `1` on a `click` (also one made by the keyboard, a gamepad or [`HtmlElement.click`](HTML-CSS-UI-Class-HtmlElement#method-click)), `2` on the second click of a double click and on `dblclick`. The index of the tab that is opening on the `change` of a `role="tablist"`. `0` on every other event.

<a id="property-direction"></a>
### direction: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_direction()`

**Experimental:** this property may be changed or removed in future versions.

`-godot-swipe`: `"left"`, `"right"`, `"up"` or `"down"`, the axis the finger traveled most along. [`delta`](#property-delta) is the whole movement.

<a id="property-event-phase"></a>
### event_phase: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_event_phase()`

Which step of dispatch the event is in, as a [`Phase`](#enum-phase): [`PHASE_CAPTURING`](#constant-phase-capturing) (1), [`PHASE_AT_TARGET`](#constant-phase-at-target) (2) or [`PHASE_BUBBLING`](#constant-phase-bubbling) (3). [`PHASE_NONE`](#constant-phase-none) (0) before the event is dispatched and after it has finished.

<a id="property-input-event"></a>
### input_event: [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html)

Accessors: `get_input_event()`

The Godot [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) this came from, or `null` when none did: an event made by script ([`create`](#method-create)), by [`HtmlElement.click`](HTML-CSS-UI-Class-HtmlElement#method-click), by the engine (a transition ending, a popover toggling) or by activating an element with the keyboard. Its own position is in the local space of the view, as the view received it.

<a id="property-input-name"></a>
### input_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_input_name()`

For the `statemachineinput` and `statemachinefired` events of a `<lottie>` playing a dotLottie state machine: the input that changed or was fired.

<a id="property-is-primary"></a>
### is_primary: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `get_is_primary()`

Whether this is the first finger down (always `true` for the mouse).

<a id="property-key"></a>
### key: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_key()`

The DOM `key` value: what the key means on the player's layout (`"a"`, `"A"` with Shift, `"Enter"`, `"ArrowLeft"`, `" "` for the space bar). For `transitionend` and `animationend` it holds the name of the property (as CSS spells it, such as `"opacity"`) or of the animation that ended. Empty on every other event that is not a key event.

<a id="property-keycode"></a>
### keycode: `Key` = `0`

Accessors: `get_keycode()`

The Godot `Key` the player pressed, on the player's layout. `@GlobalScope.KEY_NONE` (`0`) on events that are not key events. See [`code`](#property-code) for the physical key.

<a id="property-message"></a>
### message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_message()`

For the `statemachinecustom` (a `FireCustomEvent` action), `statemachineerror` and `statemachineinternal` events of a `<lottie>`: the text. An `OpenUrl` action the machine's policy allows is opened ([`HtmlElement.state_machine_set_open_url_policy`](HTML-CSS-UI-Class-HtmlElement#method-state-machine-set-open-url-policy)); one whose address is not `http`, `https` or `mailto` is reported as `"OpenUrl: <url>"`, or `"OpenUrl: <url> | Target: <target>"`, and the page decides what to do with it.

<a id="property-meta-key"></a>
### meta_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_meta_key()`

If `true`, the meta key (<kbd>Cmd</kbd> on macOS, the Windows key on Windows) was held when the event happened. Set for keyboard and pointer events.

<a id="property-new-state"></a>
### new_state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_new_state()`

For `beforetoggle` and `toggle` events of a popover: `"open"` or `"closed"`, what the popover is becoming (or has become). For the `statemachinetransition` and `statemachinestateenter` events of a `<lottie>`: the state entered.

<a id="property-new-value"></a>
### new_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)

Accessors: `get_new_value()`

For `statemachineinput` events: the input's value after the change (a [float], [bool] or [String](https://docs.godotengine.org/en/stable/classes/class_string.html)). For the `change` of a `role="tablist"`: the index of the tab that is opening. For the `change` of a splitter (a focusable `role="separator"`): the size the primary pane is about to get, in percent of its container. For the `change` of a `menuitemcheckbox` or `menuitemradio`: whether it is now checked.

<a id="property-old-state"></a>
### old_state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_old_state()`

For `beforetoggle` and `toggle` events of a popover: `"open"` or `"closed"`, what the popover was. For the `statemachinetransition` and `statemachinestateexit` events of a `<lottie>`: the state left (empty for the first one).

<a id="property-old-value"></a>
### old_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)

Accessors: `get_old_value()`

For `statemachineinput` events: the input's value before the change. For the `change` of a tab list, a splitter or a menu item: what [`new_value`](#property-new-value) says about the state it has now (the index of the selected tab, the size in percent, whether it is checked).

<a id="property-player"></a>
### player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_player()`

**Experimental:** this property may be changed or removed in future versions.

The player whose input this event came from, or whose focus it is about (see [`HtmlView.set_player_device`](HTML-CSS-UI-Class-HtmlView#method-set-player-device)): `0` for the keyboard, the mouse, touch and any pad nobody else holds, and in a view with one player always.

<a id="property-pointer-id"></a>
### pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_pointer_id()`

Which pointer: the mouse is 1, a touch is 2 plus its finger index. 0 for a drag moved with the keyboard or a gamepad.

<a id="property-pointer-type"></a>
### pointer_type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_pointer_type()`

`"mouse"`, `"touch"` or `"pen"`; `"keyboard"` for a drag moved with the keyboard or a gamepad.

<a id="property-position"></a>
### position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = `Vector2(0, 0)`

Accessors: `get_position()`

Where a pointer event happened, as a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) in pixels from the view's top-left corner, with scrolling applied (see the description: the same space as [`HtmlElement.get_bounding_rect`](HTML-CSS-UI-Class-HtmlElement#method-get-bounding-rect)). Set on mouse, pointer, wheel, touch and gesture events (for a gesture, where it began or the centre of the touches), and on `contextmenu`. An element activated by the keyboard or a gamepad (`click`, or `contextmenu` from the Menu key) reports the centre of its border box, or the centre of the view for a `contextmenu` with nothing focused. `Vector2(0, 0)` on events that have no position (keys, focus, `action`, `input`).

<a id="property-pressure"></a>
### pressure: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `get_pressure()`

The pressure of the pointer, from `0.0` to `1.0`: the pen's own pressure, `0.5` while a mouse button or finger is down, `0.0` otherwise. `0.0` on events that are not pointer events.

<a id="property-progress"></a>
### progress: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `get_progress()`

**Experimental:** this property may be changed or removed in future versions.

For `holdstart`, `holdprogress`, `holdcomplete` and `holdcancel`: how much of the hold-to-confirm time has passed, 0 to 1.

<a id="property-related-target"></a>
### related_target: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_related_target()`

The other element of a mouseover, mouseout, mouseenter, mouseleave, focus or blur.

<a id="property-repeat"></a>
### repeat: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_repeat()`

If `true`, the key event comes from a held key that repeats, and not from the first press.

<a id="property-return-value"></a>
### return_value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_return_value()`

For `close` events of a `<dialog>`: its return value.

<a id="property-rotation"></a>
### rotation: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `get_rotation()`

**Experimental:** this property may be changed or removed in future versions.

Gestures: the angle in radians the two touches have turned since the gesture began, clockwise on screen. `0.0` outside gestures.

<a id="property-rotation-delta"></a>
### rotation_delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `get_rotation_delta()`

**Experimental:** this property may be changed or removed in future versions.

`-godot-rotate`: the angle of this step alone, in radians, clockwise on screen. `0.0` on every other event.

<a id="property-scale"></a>
### scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `1.0`

Accessors: `get_scale()`

**Experimental:** this property may be changed or removed in future versions.

Gestures: the factor of the pinch since the gesture began (`1.0` at the start, above 1 once the fingers have moved apart). A multiplier, not a distance. `1.0` outside gestures.

<a id="property-scale-delta"></a>
### scale_delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `1.0`

Accessors: `get_scale_delta()`

**Experimental:** this property may be changed or removed in future versions.

`-godot-pinch`: the factor of this step alone, so zoom can be multiplied by it (`zoom *= event.scale_delta`). `1.0` on every other event.

<a id="property-shift-key"></a>
### shift_key: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `get_shift_key()`

If `true`, <kbd>Shift</kbd> was held when the event happened. Set for keyboard and pointer events.

<a id="property-snap-target-block"></a>
### snap_target_block: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_snap_target_block()`

**Experimental:** this property may be changed or removed in future versions.

`scrollsnapchange` and `scrollsnapchanging`: the element the scroll container is (or would be) snapped to on the block (vertical) axis, or `null`.

<a id="property-snap-target-inline"></a>
### snap_target_inline: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_snap_target_inline()`

**Experimental:** this property may be changed or removed in future versions.

The same on the inline (horizontal) axis.

<a id="property-source"></a>
### source: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_source()`

For `beforetoggle` and `toggle` events of a popover that a button with `popovertarget` (or [`HtmlElement.show_popover`](HTML-CSS-UI-Class-HtmlElement#method-show-popover)) opened: that button. `null` otherwise.

<a id="property-strength"></a>
### strength: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `get_strength()`

**Experimental:** this property may be changed or removed in future versions.

For `action` events: how far the input is pressed, 0 to 1.

<a id="property-target"></a>
### target: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `get_target()`

The element the event was dispatched to: for a mouse or touch event the deepest element under the pointer, for a key event the focused element (the body when nothing is focused). A handle, invalid if the element has been removed since, so check [`HtmlElement.is_valid`](HTML-CSS-UI-Class-HtmlElement#method-is-valid) before using one you kept.

<a id="property-touch-count"></a>
### touch_count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_touch_count()`

**Experimental:** this property may be changed or removed in future versions.

Gestures: how many fingers are down (0 for a trackpad gesture).

<a id="property-type"></a>
### type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `get_type()`

The event type, for example `"click"`: the DOM's lower-case name, or a game event such as `"action"` or `"-godot-swipe"`.

<a id="property-velocity"></a>
### velocity: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = `Vector2(0, 0)`

Accessors: `get_velocity()`

**Experimental:** this property may be changed or removed in future versions.

`-godot-swipe`: the speed of the swipe in pixels per second, per axis (`Vector2(0, 0)` on every other event). A swipe is reported only above the speed set by the project setting `html_ui/gestures/swipe_velocity` (250 by default).

<a id="property-view-transition"></a>
### view_transition: [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition)

Accessors: `get_view_transition()`

For `pageswap` and `pagereveal` events: the view transition the page change runs, `null` when there is none (a page that did not opt in with `@view-transition { navigation: auto }`, or one a handler skipped). Its [`HtmlViewTransition.types`](HTML-CSS-UI-Class-HtmlViewTransition#property-types) can be changed before the transition goes on, and [`HtmlViewTransition.skip_transition`](HTML-CSS-UI-Class-HtmlViewTransition#method-skip-transition) ends it.

## Method Descriptions

<a id="method-create"></a>
### [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) create(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), bubbles: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, cancelable: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) static

Creates an event of the given `type` (any string, such as `"pulse"`) to pass to [`HtmlElement.dispatch_event`](HTML-CSS-UI-Class-HtmlElement#method-dispatch-event). All other members start at their defaults. `bubbles` and `cancelable` are fixed here: an event made with the defaults does not reach the target's ancestors, and [`prevent_default`](#method-prevent-default) on it does nothing.

<a id="method-prevent-default"></a>
### void prevent_default()

Cancels the default action (for example a checkbox toggling, or a link being followed). Ignored, without an error, when [`cancelable`](#property-cancelable) is `false`. After it, [`default_prevented`](#property-default-prevented) is `true`.

<a id="method-stop-immediate-propagation"></a>
### void stop_immediate_propagation()

Stops the event from reaching further elements and from running the remaining listeners of the current one. Does not cancel the default action: for that, call [`prevent_default`](#method-prevent-default).

<a id="method-stop-propagation"></a>
### void stop_propagation()

Stops the event from reaching further elements; the other listeners of the current element still run. Does not cancel the default action: for that, call [`prevent_default`](#method-prevent-default).

---
*Generated from `modules/html_ui/doc_classes/HtmlEvent.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
