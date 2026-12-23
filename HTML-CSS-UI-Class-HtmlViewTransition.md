**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

A running view transition of an [HtmlView](HTML-CSS-UI-Class-HtmlView): the page animating from its old state to its new one.

## Description

Returned by [`HtmlView.start_view_transition`](HTML-CSS-UI-Class-HtmlView#method-start-view-transition). A view transition captures the page as it is (the page itself, and each element with a `view-transition-name` on its own), runs the callback that changes the page, captures the new state and animates between the two, by default a cross-fade of 0.25 seconds with the named elements moving and growing from where they were to where they are.

While it runs the view adds a tree of elements to the document, the pseudo-elements, and hides the page behind them. They are styled and animated by the ordinary cascade, so a stylesheet restyles the transition with the selectors CSS defines for it:

```text
::view-transition                       /* the container, fixed over the whole view */
::view-transition-group(card)           /* one per name (and root): its position and size animate */
::view-transition-image-pair(card)      /* holds the two images */
::view-transition-old(card)             /* the old image, fading out */
::view-transition-new(card)             /* the new image, fading in */
```

`root` is the page without the named elements; `*` matches every name. Only the root part may come before the pseudo-element (`html::view-transition-old(card)`, `:root::view-transition-old(card)`). For example `::view-transition-group(card) { animation-duration: 600ms; animation-timing-function: cubic-bezier(.2, .8, .2, 1); }` slows the card's move, and `::view-transition-old(root) { animation: none; }` keeps the old page until the transition ends. The default animations are user agent rules, so any author rule wins over them. A group is animated with `left`, `top`, `width` and `height` (an author keyframes rule may use `transform` and `opacity` too).

The new image is live: it is drawn again whenever the page changes while the transition runs (an animation inside the element, a hover), and the group moves towards where the element is now, not where it was when the transition began. The old and the new image add (`mix-blend-mode: plus-lighter` in the isolated image pair), so a cross-fade of complementary opacities is an exact mix of the two.

Differences from a browser: the animations of the pseudo-elements start with the update, there is no `getAnimations()` to hold them; the images are textures drawn at the view's pixel scale, so a very large element (more than 8192 device pixels) is drawn less sharp.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [types](#property-types) |  |

## Methods

| Returns | Method |
| --- | --- |
| void | [add_type](#method-add-type)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [clear_types](#method-clear-types)() |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_names](#method-get-names)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_type](#method-has-type)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_finished](#method-is-finished)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_ready](#method-is-ready)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_skipped](#method-is-skipped)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_update_callback_done](#method-is-update-callback-done)() const |
| void | [remove_type](#method-remove-type)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [skip_transition](#method-skip-transition)() |
| [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) | [wait_finished](#method-wait-finished)() |
| [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) | [wait_ready](#method-wait-ready)() |
| [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) | [wait_update_callback_done](#method-wait-update-callback-done)() |

## Signals

<a id="signal-finished"></a>
### finished()

Emitted when the transition is over: its animations ran out, or it was skipped.

<a id="signal-ready"></a>
### ready()

Emitted (deferred) once the pseudo-elements exist and the animations have started.

<a id="signal-update-callback-done"></a>
### update_callback_done()

Emitted (deferred) after the update callback returned, or, when it returned a [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) or a coroutine to wait for, once that completed.

## Property Descriptions

<a id="property-types"></a>
### types: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html)

Accessors: `set_types(value)`, `get_types()`

The types of the transition, in the order they were added, each once. They come from [`HtmlView.start_view_transition`](HTML-CSS-UI-Class-HtmlView#method-start-view-transition), or for a page change from the `types` of the page's `@view-transition` rule (the page being left names the types that [`HtmlView.html_event`](HTML-CSS-UI-Class-HtmlView#signal-html-event) `pageswap` sees, the page that comes the ones `pagereveal` sees; the old page's are not passed on).

## Method Descriptions

<a id="method-add-type"></a>
### void add_type(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Adds a type to the transition. `html:active-view-transition-type(name)` matches the document element while the transition has `name`, so one set of rules can animate a forwards and a backwards page change differently. Types can change until the transition ends.

<a id="method-clear-types"></a>
### void clear_types()

Removes every type.

<a id="method-get-names"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_names() const

The names of the groups: `"root"` first, then the elements with a `view-transition-name` in document order (those only in the old state last). Empty for a transition that could not run.

<a id="method-has-type"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_type(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Whether the transition has this type.

<a id="method-is-finished"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_finished() const

Returns `true` once the transition is over, whether its animations ran out or it was skipped.

<a id="method-is-ready"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_ready() const

Returns `true` once the pseudo-elements exist and the animations have started ([`ready`](#signal-ready)).

<a id="method-is-skipped"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_skipped() const

Returns `true` when the transition did not run to its end: [`skip_transition`](#method-skip-transition) was called, another transition started, or it could not run (two elements share a name, or there is no document). The update callback has run in every case.

<a id="method-is-update-callback-done"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_update_callback_done() const

Returns `true` once the update callback is done: it returned, or what it returned (a [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html), a coroutine) completed.

<a id="method-remove-type"></a>
### void remove_type(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes a type.

<a id="method-skip-transition"></a>
### void skip_transition()

Ends the transition now. The page shows its new state at once, [`finished`](#signal-finished) is emitted, and [`is_skipped`](#method-is-skipped) returns `true`.

<a id="method-wait-finished"></a>
### [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) wait_finished()

A [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) that fires once the transition is over, to `await`. Fires at the next idle frame when it already is.

<a id="method-wait-ready"></a>
### [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) wait_ready()

A [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) that fires once the transition is ready, to `await`: `await transition.wait_ready()`. Unlike [`ready`](#signal-ready) it also fires when asked after the fact (at the next idle frame), and when the transition was skipped before it was ready (check [`is_skipped`](#method-is-skipped)).

<a id="method-wait-update-callback-done"></a>
### [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) wait_update_callback_done()

A [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) that fires once the update callback is done, to `await`. Fires at the next idle frame when it already is.

---
*Generated from `modules/html_ui/doc_classes/HtmlViewTransition.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
