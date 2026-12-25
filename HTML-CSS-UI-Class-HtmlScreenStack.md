**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A stack of [HtmlView](HTML-CSS-UI-Class-HtmlView) screens: the top one is active, the ones below are inert and keep their focus.

## Description

Pushes, pops and replaces screens, each an [HtmlView](HTML-CSS-UI-Class-HtmlView) with its own document, focus and scroll state, the way a game UI's stack of activatable screens works. The top screen takes input; the screens below are made inert (unless pushed with `blocks_input: false`, for overlays such as a HUD) and keep what they had focused, which comes back when the screen above is popped.

A screen is an [HtmlView](HTML-CSS-UI-Class-HtmlView), an [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument), the path of a `.html` file or the tag of a registered component. The stack is a node of its own, rather than a role of one [HtmlView](HTML-CSS-UI-Class-HtmlView), so every screen keeps its own DOM, focus and scroll position and its own transition, screens built from documents and components work unchanged, and overlays are plain Godot controls drawn in tree order.

**Transitions.** The document element of every screen carries a class and a `data-state` attribute: `-godot-screen-entering` (`entering`) for the first frames after a push, `-godot-screen-active` (`active`) for the top screen, `-godot-screen-inactive` (`inactive`) for a screen that is covered, and `-godot-screen-leaving` (`leaving`) for one that was popped. CSS transitions on them are the enter and leave animations (for example `html.-godot-screen-entering { opacity: 0 } html { transition: opacity 0.2s }`). A popped screen stays until its transition has finished, or until [`transition_timeout`](#property-transition-timeout); while it does it is inert and takes no mouse input, so a click on the screen below it is not lost. The document element also receives `screen-enter` when the screen becomes the active one (pushed, or revealed again by a pop) and `screen-leave` when it stops being it.

**Input.** Input actions are routed to the top screen first and then down through the active screens, until a handler stops one (see [`HtmlView.route_action`](HTML-CSS-UI-Class-HtmlView#method-route-action)). A key that closes the last screen has its release seen too, so the next press of it is a new press. `ui_cancel` and the Android back button go back: [`back`](#method-back) closes a modal dialog on the top screen first, then gives the screen a cancelable `cancel` event (a screen that handles `cancel` by calling [`HtmlEvent.prevent_default`](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default) stays), and pops it otherwise.

**Mouse input.** The stack takes no mouse input itself, only its screens do: a full rectangle stack with no screens on it lets every click through to what is under it (a game's own controls, `Node._unhandled_input`), so set nothing on it. Each screen is an [HtmlView](HTML-CSS-UI-Class-HtmlView) and has its own `Control.mouse_filter`. A screen that is leaving (after [`pop`](#method-pop) or [`replace`](#method-replace), until its transition ends) lets the pointer through as well, so the screen below or the game answers at once.

**Freeing screens.** A screen is an ordinary node: `free()` or `queue_free()` on it (for example `stack.get_top().free()`) takes it off the stack, with no [`screen_popped`](#signal-screen-popped) or [`screen_removed`](#signal-screen-removed), and the screen under it becomes the top and the active one again at the next frame. A handler that runs inside the stack (an action, `screen-leave`, `screen-enter`, [`screen_removed`](#signal-screen-removed)) may push, pop, clear or free screens: the stack goes on with the screens that are still there.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [allow_pop_root](#property-allow-pop-root) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [handle_back](#property-handle-back) | `true` |
| [MouseFilter](https://docs.godotengine.org/en/stable/classes/class_control.html#enum-control-mousefilter) | [mouse_filter](#property-mouse-filter) | `2` |
| [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)[] | [stylesheets](#property-stylesheets) | `[]` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [transition_timeout](#property-transition-timeout) | `1000.0` |

## Methods

| Returns | Method |
| --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [back](#method-back)() |
| void | [clear](#method-clear)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_depth](#method-get-depth)() const |
| [State](HTML-CSS-UI-Class-HtmlScreenStack#enum-state) | [get_screen_state](#method-get-screen-state)(screen: [HtmlView](HTML-CSS-UI-Class-HtmlView)) const |
| [HtmlView](HTML-CSS-UI-Class-HtmlView)[] | [get_screens](#method-get-screens)() const |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [get_top](#method-get-top)() const |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [pop](#method-pop)(result: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [push](#method-push)(screen: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [replace](#method-replace)(screen: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [route_action](#method-route-action)(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, strength: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, echo: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) |

## Signals

<a id="signal-back-requested"></a>
### back_requested(screen: [HtmlView](HTML-CSS-UI-Class-HtmlView))

Emitted when [`back`](#method-back) was asked of the bottom screen and [`allow_pop_root`](#property-allow-pop-root) is off.

<a id="signal-screen-popped"></a>
### screen_popped(screen: [HtmlView](HTML-CSS-UI-Class-HtmlView), result: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Emitted when a screen leaves the stack, with the `result` given to [`pop`](#method-pop). The screen is freed once its leave transition has finished ([`screen_removed`](#signal-screen-removed)).

<a id="signal-screen-pushed"></a>
### screen_pushed(screen: [HtmlView](HTML-CSS-UI-Class-HtmlView))

Emitted when a screen is pushed (also by [`replace`](#method-replace)).

<a id="signal-screen-removed"></a>
### screen_removed(screen: [HtmlView](HTML-CSS-UI-Class-HtmlView))

Emitted just before a popped screen is freed.

## Enumerations

<a id="enum-state"></a>
### enum State

<a id="constant-state-entering"></a>
- **STATE_ENTERING** = `0`  
  Just pushed: the entering class is on for the first frames.
<a id="constant-state-active"></a>
- **STATE_ACTIVE** = `1`  
  The top screen.
<a id="constant-state-inactive"></a>
- **STATE_INACTIVE** = `2`  
  Covered by another screen: inert, with its focus remembered.
<a id="constant-state-leaving"></a>
- **STATE_LEAVING** = `3`  
  Popped, waiting for its leave transition.

## Property Descriptions

<a id="property-allow-pop-root"></a>
### allow_pop_root: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_allow_pop_root(value)`, `get_allow_pop_root()`

Whether [`back`](#method-back) may pop the bottom screen.

<a id="property-handle-back"></a>
### handle_back: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_handle_back(value)`, `get_handle_back()`

Whether `ui_cancel` and the Android back button call [`back`](#method-back).

<a id="property-mouse-filter"></a>
### mouse_filter: [MouseFilter](https://docs.godotengine.org/en/stable/classes/class_control.html#enum-control-mousefilter) = `2`

Accessors: `set_mouse_filter(value)`, `get_mouse_filter()`

Overrides the property of [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) with the same name; only its default differs here.

<a id="property-stylesheets"></a>
### stylesheets: [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)[] = `[]`

Accessors: `set_stylesheets(value)`, `get_stylesheets()`

Style sheets added to every screen the stack creates, for the look the screens share (and the screen transitions).

<a id="property-transition-timeout"></a>
### transition_timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `1000.0`

Accessors: `set_transition_timeout(value)`, `get_transition_timeout()`

The longest a popped screen is kept for its leave transition, in milliseconds.

## Method Descriptions

<a id="method-back"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) back()

Goes back one step: closes the top screen's modal dialog, else fires `cancel` at the top screen, else pops it. The bottom screen is only popped when [`allow_pop_root`](#property-allow-pop-root) is set; otherwise [`back_requested`](#signal-back-requested) is emitted instead. Returns `true` when something happened.

<a id="method-clear"></a>
### void clear()

Removes every screen at once, without transitions.

<a id="method-get-depth"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_depth() const

The number of screens on the stack (screens that are leaving are not counted).

<a id="method-get-screen-state"></a>
### [State](HTML-CSS-UI-Class-HtmlScreenStack#enum-state) get_screen_state(screen: [HtmlView](HTML-CSS-UI-Class-HtmlView)) const

The state of a screen: entering, active, inactive or leaving.

<a id="method-get-screens"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView)[] get_screens() const

The screens from the bottom to the top.

<a id="method-get-top"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) get_top() const

The active screen, or `null`.

<a id="method-pop"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) pop(result: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Pops the top screen: it becomes inert and leaves with its transition, the screen below becomes active again and gets its focus back. `result` is passed to [`screen_popped`](#signal-screen-popped). Returns the popped screen (it is freed after its transition).

<a id="method-push"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) push(screen: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {})

Pushes a screen: an [HtmlView](HTML-CSS-UI-Class-HtmlView), an [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument), the path of a `.html` file, or the tag of a registered component. The screen below becomes inert and its focus is remembered. `options` may hold `blocks_input` (`true` by default; `false` leaves the screen below active) and `hide_below` (`true` stops drawing and updating the screens under this one once its enter transition is over, and shows them again as soon as it is popped; `false` keeps them; left out, the screens under stay out of the way by themselves when this screen takes input and paints an opaque page (`html` or `body` with a solid background that is not faded) over the whole stack, which a see-through or smaller screen never does). Returns the new screen's view. A key of `options` that is none of these two prints a warning that names it and the one it is probably meant to be (`hide_bellow` for `hide_below`); the option is ignored.

<a id="method-replace"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) replace(screen: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {})

Pops the top screen and pushes `screen` in its place; the screen below stays covered throughout. `options` are those of [`push`](#method-push), and a misspelt key is warned about the same way.

<a id="method-route-action"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) route_action(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, strength: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, echo: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0)

Routes an action as if the player pressed or released it, top screen first. A `ui_cancel` press that nothing handled goes back ([`back`](#method-back)) when [`handle_back`](#property-handle-back) is set. The stack does this for the input events it receives; call it to drive the stack from script.

---
*Generated from `modules/html_ui/doc_classes/HtmlScreenStack.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
