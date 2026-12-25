**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

One animation of an [HtmlView](HTML-CSS-UI-Class-HtmlView): the Web Animations `Animation` and its effect in one object.

## Description

Returned by [`HtmlElement.animate`](HTML-CSS-UI-Class-HtmlElement#method-animate), and by [`HtmlElement.get_animations`](HTML-CSS-UI-Class-HtmlElement#method-get-animations) and [`HtmlView.get_animations`](HTML-CSS-UI-Class-HtmlView#method-get-animations), which also list the CSS animations and CSS transitions that are running (their [`get_kind`](#method-get-kind) is `"css_animation"` or `"css_transition"`). The model, the timing and the interpolation are the ones CSS animations use: one clock (the view's), one cascade, one set of rules for how values blend, and the behavior follows Chrome's.

Times are milliseconds, as in the browsers. A script animation starts on the frame after it is made ([`is_pending`](#method-is-pending) is `true` until then). [`current_time`](#property-current-time) and [`start_time`](#property-start-time) are `null` when they have no value (an idle animation has no current time; a paused one has no start time).

```
var anim = element.animate([{"opacity": 0}, {"opacity": 1}], {"duration": 300, "fill": "forwards"})
await anim.finished
```

Everything the engine keeps lives in the view, so an animation goes on when the script drops its last reference to this object, and one that has played out with no effect left is freed. An animation that has finished and fills forwards is replaced (its [`get_replace_state`](#method-get-replace-state) becomes `"removed"`) once later animations cover everything it animates, so animating every frame does not pile them up; [`persist`](#method-persist) keeps one.

**Await.** [`finished`](#signal-finished) is emitted when the play state becomes `"finished"`. Await it on an animation that is still running; after the fact there is nothing to wait for (check [`play_state`](#property-play-state)).

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [current_time](#property-current-time) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [id](#property-id) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [play_state](#property-play-state) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [playback_rate](#property-playback-rate) |  |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [start_time](#property-start-time) |  |

## Methods

| Returns | Method |
| --- | --- |
| void | [cancel](#method-cancel)() |
| void | [commit_styles](#method-commit-styles)() |
| void | [finish](#method-finish)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_animation_name](#method-get-animation-name)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_computed_timing](#method-get-computed-timing)() const |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_keyframes](#method-get-keyframes)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_kind](#method-get-kind)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_replace_state](#method-get-replace-state)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_target](#method-get-target)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_timing](#method-get-timing)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_transition_property](#method-get-transition-property)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_pending](#method-is-pending)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_valid](#method-is-valid)() const |
| void | [pause](#method-pause)() |
| void | [persist](#method-persist)() |
| void | [play](#method-play)() |
| void | [reverse](#method-reverse)() |
| void | [set_keyframes](#method-set-keyframes)(keyframes: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| void | [update_playback_rate](#method-update-playback-rate)(rate: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [update_timing](#method-update-timing)(timing: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) |

## Signals

<a id="signal-canceled"></a>
### canceled(animation: [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation))

Emitted when the animation is canceled.

<a id="signal-cancelled"></a>
### cancelled(animation: [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation))

Old name of [`canceled`](#signal-canceled).

<a id="signal-finished"></a>
### finished(animation: [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation))

Emitted when the animation plays out (or runs back to its start when it plays backwards). `await animation.finished` waits for it.

<a id="signal-removed"></a>
### removed(animation: [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation))

Emitted when later animations replace this one (see [`get_replace_state`](#method-get-replace-state)).

## Property Descriptions

<a id="property-current-time"></a>
### current_time: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)

Accessors: `set_current_time(value)`, `get_current_time()`

Where the animation is, in ms (`null` while idle). Setting it seeks.

<a id="property-id"></a>
### id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_id(value)`, `get_id()`

A name for the animation (the `id` option of [`HtmlElement.animate`](HTML-CSS-UI-Class-HtmlElement#method-animate)).

<a id="property-play-state"></a>
### play_state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `get_play_state()`

`"idle"`, `"running"`, `"paused"` or `"finished"`.

<a id="property-playback-rate"></a>
### playback_rate: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_playback_rate(value)`, `get_playback_rate()`

How fast time runs for the animation: 1 normal, 2 twice as fast, negative backwards.

<a id="property-start-time"></a>
### start_time: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)

Accessors: `set_start_time(value)`, `get_start_time()`

The time on [`HtmlView.get_timeline_time`](HTML-CSS-UI-Class-HtmlView#method-get-timeline-time) at which the animation was (or will be) at zero, in ms; `null` while paused, idle or waiting for its first frame.

## Method Descriptions

<a id="method-cancel"></a>
### void cancel()

Stops the animation and removes its effect. The play state becomes `"idle"` and [`cancelled`](#signal-cancelled) is emitted. [`play`](#method-play) starts it again from the beginning.

<a id="method-commit-styles"></a>
### void commit_styles()

Writes the values the animation shows now into the element's style attribute, for the properties it animates, so they stay when the animation is canceled or replaced.

<a id="method-finish"></a>
### void finish()

Jumps to the end (or to the start when the playback rate is negative) and finishes. Pushes an error for an animation that never ends (infinite iterations) or whose playback rate is 0.

<a id="method-get-animation-name"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_animation_name() const

For a CSS animation, its `animation-name`; empty otherwise.

<a id="method-get-computed-timing"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_computed_timing() const

[`get_timing`](#method-get-timing) plus `endTime`, `activeDuration`, `localTime`, `progress` and `currentIteration` (the last three `null` when the effect is not in effect), and `fill` resolved (`"auto"` is `"none"`).

<a id="method-get-keyframes"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_keyframes() const

The keyframes of a script animation as Dictionaries: `offset` (`null` when none was given), `computedOffset`, `easing`, `composite` and the CSS values.

<a id="method-get-kind"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_kind() const

`"script"`, `"css_animation"` or `"css_transition"`.

<a id="method-get-replace-state"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_replace_state() const

`"active"`, `"removed"` (later animations cover everything this one animates, so it was replaced) or `"persisted"` (see [`persist`](#method-persist)).

<a id="method-get-target"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_target() const

The element the animation changes.

<a id="method-get-timing"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_timing() const

The timing of the effect: `delay`, `endDelay`, `fill`, `iterationStart`, `iterations`, `duration` (`"auto"` or ms), `direction` and `easing`.

<a id="method-get-transition-property"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_transition_property() const

For a CSS transition, the property it animates; empty otherwise.

<a id="method-is-pending"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_pending() const

`true` between [`play`](#method-play) (or [`HtmlElement.animate`](HTML-CSS-UI-Class-HtmlElement#method-animate)) and the next frame, which gives the animation its start time, and between [`pause`](#method-pause) and the frame that settles it.

<a id="method-is-valid"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_valid() const

Whether the view still has this animation (it does not once a transition has ended or an animation has been replaced and dropped).

<a id="method-pause"></a>
### void pause()

Holds the animation at its current time.

<a id="method-persist"></a>
### void persist()

Keeps the animation from being replaced by later ones.

<a id="method-play"></a>
### void play()

Starts or resumes the animation. One that has finished starts again from the beginning (from the end when it plays backwards).

<a id="method-reverse"></a>
### void reverse()

Negates the playback rate and plays.

<a id="method-set-keyframes"></a>
### void set_keyframes(keyframes: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Replaces the keyframes of a script animation (same forms as [`HtmlElement.animate`](HTML-CSS-UI-Class-HtmlElement#method-animate)).

<a id="method-update-playback-rate"></a>
### void update_playback_rate(rate: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Sets [`playback_rate`](#property-playback-rate) without changing where the animation is.

<a id="method-update-timing"></a>
### void update_timing(timing: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))

Changes the given keys of the timing (the names of [`get_timing`](#method-get-timing), in camelCase or snake_case).

---
*Generated from `modules/html_ui/doc_classes/HtmlAnimation.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
