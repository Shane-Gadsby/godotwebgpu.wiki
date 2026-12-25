**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Drives an [HtmlView](HTML-CSS-UI-Class-HtmlView) the way a player does, for a game's own tests.

## Description

Finds elements by CSS selector, clicks, hovers, types, presses actions, drags, waits, asserts on the page and compares pictures with goldens, so the UI of a game can be tested in continuous integration, from GUT, GdUnit or a plain script.

The tester owns the view's clock. Time moves only when the tester steps it ([`step`](#method-step), [`advance`](#method-advance), [`settle`](#method-settle), [`wait_for`](#method-wait-for) and every input call run frames of [`get_frame_time`](#method-get-frame-time)), so a transition, an animation or a long press takes the same frames on every machine and a wait for three seconds takes none. The caret does not blink. Fonts are the project's: use `@font-face` fonts from `res://` in pages that are compared with goldens, never system fonts.

Calls return `true` or `false` and never stop the test: a failure is added to [`get_failures`](#method-get-failures) with what was looked for and what the page held (an outline of the page when a selector matched nothing), and printed as an error unless [`set_print_failures`](#method-set-print-failures) is off.

```
func test_play_button_starts_the_game():
    var ui := HtmlUITester.create($HtmlView)
    assert_true(ui.click("#play"))
    assert_true(ui.wait_for("#hud", 2.0))
    assert_true(ui.assert_text("#score", "0"))
    assert_true(ui.compare_golden("res://tests/golden/hud.png", 0.001))
```

A target is a CSS selector, an [HtmlElement](HTML-CSS-UI-Class-HtmlElement), or a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) `{"role": "button", "name": "Buy"}`: the first element the accessibility tree gives that role and that accessible name (the whole name; add `"contains": true` for a part of it). A role and a name say what a player sees and survive a change of markup. [`wait_for`](#method-wait-for) takes the same three kinds of condition, and [HtmlUIRecorder](HTML-CSS-UI-Class-HtmlUIRecorder) writes scripts that use them.

Layout, style, DOM, events and input run `--headless`, from [`from_html`](#method-from-html) or a view in a scene. Pictures need a window ([`capture`](#method-capture)); on a build server run the tests under `xvfb-run` with a real or software Vulkan device.

## Methods

| Returns | Method |
| --- | --- |
| void | [advance](#method-advance)(msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_attribute](#method-assert-attribute)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_exists](#method-assert-exists)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_focused](#method-assert-focused)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_missing](#method-assert-missing)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_rect](#method-assert-rect)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.5) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_screen](#method-assert-screen)(document: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_shown_text](#method-assert-shown-text)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), contains: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_style](#method-assert-style)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_text](#method-assert-text)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), contains: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_value](#method-assert-value)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [assert_visible](#method-assert-visible)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), visible: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [blur](#method-blur)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [cancel](#method-cancel)() |
| [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) | [capture](#method-capture)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| void | [clear_failures](#method-clear-failures)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [click](#method-click)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), button: `MouseButton` = 1) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [compare_golden](#method-compare-golden)(golden_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [compare_image_golden](#method-compare-image-golden)(image: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), golden_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [count](#method-count)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) | [create](#method-create)(view: [HtmlView](HTML-CSS-UI-Class-HtmlView)) static |
| [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) | [create_for_stack](#method-create-for-stack)(stack: [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack)) static |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [diff_images](#method-diff-images)(expected: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), actual: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), channel_threshold: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.01) static |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [double_click](#method-double-click)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [drag](#method-drag)(from: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), to: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), steps: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 8) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [drag_by](#method-drag-by)(from: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), steps: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 8) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [exists](#method-exists)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [focus](#method-focus)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) | [from_html](#method-from-html)(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), size: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(800, 600), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_channel_threshold](#method-get-channel-threshold)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_failure_count](#method-get-failure-count)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_failures](#method-get-failures)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_focused](#method-get-focused)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_frame_time](#method-get-frame-time)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_last_comparison](#method-get-last-comparison)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_last_error](#method-get-last-error)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_outline](#method-get-outline)(max_nodes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 300) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_output_dir](#method-get-output-dir)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_print_failures](#method-get-print-failures)() const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_rect](#method-get-rect)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_screen](#method-get-screen)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_shown_text](#method-get-shown-text)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_strict_hit_test](#method-get-strict-hit-test)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_time](#method-get-time)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_update_goldens](#method-get-update-goldens)() const |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [get_view](#method-get-view)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [hover](#method-hover)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_deterministic](#method-is-deterministic)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [pick_up](#method-pick-up)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [press_action](#method-press-action)(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), hold_msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [press_key](#method-press-key)(keycode: `Key`, shift: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, ctrl: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, alt: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [put_down](#method-put-down)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [query](#method-query)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] | [query_all](#method-query-all)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [query_selector](#method-query-selector)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] | [query_selector_all](#method-query-selector-all)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [scroll](#method-scroll)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [scroll_into_view](#method-scroll-into-view)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| void | [set_channel_threshold](#method-set-channel-threshold)(threshold: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [set_deterministic](#method-set-deterministic)(deterministic: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_frame_time](#method-set-frame-time)(msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [set_output_dir](#method-set-output-dir)(dir: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_print_failures](#method-set-print-failures)(print: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_strict_hit_test](#method-set-strict-hit-test)(strict: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_update_goldens](#method-set-update-goldens)(update: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_view](#method-set-view)(view: [HtmlView](HTML-CSS-UI-Class-HtmlView)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [settle](#method-settle)(max_msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 10000.0) |
| void | [step](#method-step)(delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [type_text](#method-type-text)(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [wait_for](#method-wait-for)(condition: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [wait_for_screen](#method-wait-for-screen)(document: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [wait_for_text](#method-wait-for-text)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [wait_until_gone](#method-wait-until-gone)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0) |

## Method Descriptions

<a id="method-advance"></a>
### void advance(msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Runs frames until `msec` milliseconds have passed. A transition of one second is at its end after `advance(1000)`, whatever the machine's speed.

<a id="method-assert-attribute"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_attribute(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Whether `target` has the attribute `name` with the value `expected`.

<a id="method-assert-exists"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_exists(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1)

Whether `count` elements match `selector` (at least one when `count` is negative). A failure carries an outline of the page.

<a id="method-assert-focused"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_focused(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Whether `target` has focus.

<a id="method-assert-missing"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_missing(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Whether nothing matches `selector`.

<a id="method-assert-rect"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_rect(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.5)

Whether the border box of `target` is `expected`, give or take `tolerance` pixels.

<a id="method-assert-screen"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_screen(document: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Whether the top screen of the stack ([`create_for_stack`](#method-create-for-stack)) is `document`: the end of its document path, or its node name when it has none. On a tester made for a view, the view's own document or name.

<a id="method-assert-shown-text"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_shown_text(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), contains: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Whether the text the page shows for `target` (see [`get_shown_text`](#method-get-shown-text)) is `expected` (or contains it). [`assert_text`](#method-assert-text) compares the text in the document, which a translation does not change; this one compares what a player reads, so it is the one to use for localization tests.

<a id="method-assert-style"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_style(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Whether the computed value of `property` on `target` reads `expected`, as [`HtmlElement.get_computed_style`](HTML-CSS-UI-Class-HtmlElement#method-get-computed-style) gives it.

<a id="method-assert-text"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_text(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), contains: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Whether the text of `target`, white space collapsed and trimmed, is `expected` (or contains it).

<a id="method-assert-value"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_value(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), expected: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Whether the value of the form control `target` is `expected`.

<a id="method-assert-visible"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) assert_visible(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), visible: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true)

Whether `target` is visible (`visible`) or hidden: it has a box inside the view and inside every scrolling or clipping ancestor, `visibility` is not hidden and no ancestor has `opacity: 0`. A selector that matches nothing is hidden.

<a id="method-blur"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) blur()

Takes focus off whatever has it.

<a id="method-cancel"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) cancel()

Escape: the top modal dialog or the page gets a `cancel` event ([`HtmlView.request_cancel`](HTML-CSS-UI-Class-HtmlView#method-request-cancel)).

<a id="method-capture"></a>
### [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) capture(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

The picture of the whole view, or of `target`, as the window drew it. Needs the view in a scene tree of a windowed run (not `--headless`; use `xvfb-run` on a build server) and the window's content scale off, so view pixels are window pixels. `null`, with the reason in [`get_last_error`](#method-get-last-error), when there is nothing to read.

<a id="method-clear-failures"></a>
### void clear_failures()

Forgets the failures.

<a id="method-click"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) click(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), button: `MouseButton` = 1)

Scrolls `target` into view and clicks its center: `mousemove`, press, a frame, release, a frame. `button` is 1 (left), 2 (right) or 3 (middle). Fails like [`hover`](#method-hover). With [`set_strict_hit_test`](#method-set-strict-hit-test) off, the click goes to whatever is on top.

<a id="method-compare-golden"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) compare_golden(golden_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

[`capture`](#method-capture)s and compares with the PNG at `golden_path`. A pixel differs when a channel is off by more than [`set_channel_threshold`](#method-set-channel-threshold); the comparison passes when no more than `tolerance` (0 to 1) of the pixels differ and the sizes match. On a failure, `name.actual.png` and `name.diff.png` (differing pixels in red over a faded copy of the golden) are written to [`get_output_dir`](#method-get-output-dir), and the failure names them. A missing golden is a failure too, unless [`set_update_goldens`](#method-set-update-goldens) is on (or the environment variable `HTML_UI_UPDATE_GOLDENS` is set), when the golden is written and the comparison passes.

<a id="method-compare-image-golden"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) compare_image_golden(image: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), golden_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0)

[`compare_golden`](#method-compare-golden) for a picture the caller already has.

<a id="method-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) count(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

How many elements match `selector`.

<a id="method-create"></a>
### [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) create(view: [HtmlView](HTML-CSS-UI-Class-HtmlView)) static

Makes a tester for `view`. The tester takes over the view's clock ([`HtmlView.set_manual_clock`](HTML-CSS-UI-Class-HtmlView#method-set-manual-clock)), so animations, transitions and held presses move only when the tester steps them, and stops the caret blinking. The view stays the caller's.

<a id="method-create-for-stack"></a>
### [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) create_for_stack(stack: [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack)) static

Makes a tester for a whole [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack): it drives whichever screen is on top, so a script can open and close screens and go on with the next one ([`wait_for_screen`](#method-wait-for-screen) waits for it). [`press_action`](#method-press-action) reaches the stack the way a player's button does, so a `ui_cancel` goes back. The clock works as in [`create`](#method-create). This is what a script written by [HtmlUIRecorder](HTML-CSS-UI-Class-HtmlUIRecorder) on a stack plays on.

<a id="method-diff-images"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) diff_images(expected: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), actual: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), channel_threshold: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.01) static

Compares two pictures: `{same_size, expected_size, actual_size, differing_pixels, total_pixels, share, max_channel_difference, diff}`, `diff` being the picture with the differing pixels in red.

<a id="method-double-click"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) double_click(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Clicks `target` twice, the second marked as a double click.

<a id="method-drag"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) drag(from: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), to: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), steps: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 8)

Drags from the center of `from` to the center of `to` (selectors or elements): press, `steps` moves with a frame each, release. The drag and drop events happen as for a player, including the drag threshold.

<a id="method-drag-by"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) drag_by(from: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), steps: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 8)

Like [`drag`](#method-drag), to a point `offset` pixels from where it started.

<a id="method-exists"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) exists(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Whether anything matches `selector`.

<a id="method-focus"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) focus(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Gives `target` focus, with the focus ring showing as for the keyboard. `false` when it cannot take focus.

<a id="method-from-html"></a>
### [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) from_html(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), size: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(800, 600), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Makes a tester over a view of its own holding `html`, `size` pixels big, not in a scene tree. For layout, style, DOM and input tests that need no window; it has no pixels to [`capture`](#method-capture). The view is freed with the tester.

<a id="method-get-channel-threshold"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_channel_threshold() const

The channel threshold.

<a id="method-get-failure-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_failure_count() const

How many failures there are.

<a id="method-get-failures"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_failures() const

Every failure so far, oldest first: what was looked for and what the page held.

<a id="method-get-focused"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_focused()

The element with focus, or `null`.

<a id="method-get-frame-time"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_frame_time() const

The length of one frame.

<a id="method-get-last-comparison"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_last_comparison() const

What the last [`compare_golden`](#method-compare-golden) found: the keys of [`diff_images`](#method-diff-images) plus `golden`, `tolerance`, `passed` and, after a failure, `actual_path` and `diff_path`; `updated` after an update.

<a id="method-get-last-error"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_last_error() const

The newest failure.

<a id="method-get-outline"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_outline(max_nodes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 300)

An indented outline of the page, `tag#id.class` and the text, for a failure message.

<a id="method-get-output-dir"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_output_dir() const

The folder for failed comparisons.

<a id="method-get-print-failures"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_print_failures() const

Whether failures are printed.

<a id="method-get-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_rect(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

The border box of `target` (a selector or an [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) in the view's coordinates, scroll applied, where it is drawn: the box of its corners with every transform and perspective applied (what `getBoundingClientRect()` reports). [`click`](#method-click) and [`hover`](#method-hover) aim at the center of the part of this box inside the view.

<a id="method-get-screen"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_screen() const

What the top screen is called to [`wait_for_screen`](#method-wait-for-screen): its document path, or its node name when it has none. For a tester of a single view, the view's own.

<a id="method-get-shown-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_shown_text(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

The text of `target` as the page shows it: the text boxes layout made, after translation, with the white space collapsed by layout and the ends trimmed. Empty when the element has no box.

<a id="method-get-strict-hit-test"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_strict_hit_test() const

Whether the hit test is strict.

<a id="method-get-time"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_time() const

Milliseconds the tester has advanced the view by since it started.

<a id="method-get-update-goldens"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_update_goldens() const

Whether goldens are being written.

<a id="method-get-view"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) get_view() const

The view under test.

<a id="method-hover"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) hover(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Moves the mouse to the center of `target` (a selector or an [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) and runs a frame, so `:hover` and `mouseover` happen. `false`, with the reason in [`get_last_error`](#method-get-last-error), when there is no such element, it has no box, or something else covers its center.

<a id="method-is-deterministic"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_deterministic() const

Whether the tester is deterministic.

<a id="method-pick-up"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) pick_up(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

The keyboard and gamepad way to start a drag ([`HtmlView.pick_up`](HTML-CSS-UI-Class-HtmlView#method-pick-up)).

<a id="method-press-action"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) press_action(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), hold_msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0)

Presses the action as the player does ([InputEventAction](https://docs.godotengine.org/en/stable/classes/class_inputeventaction.html) through the view's input), runs `hold_msec` milliseconds of frames, and releases it: `action` events, the focused element's activation (`ui_accept` clicks it, or starts its hold-to-confirm) and a modal dialog's cancel all happen. For hold-to-confirm, pass the hold time. With a `player` from 1 to 7 the press is that player's pad ([`HtmlView.set_player_device`](HTML-CSS-UI-Class-HtmlView#method-set-player-device)): its own focus moves and its own `action` events run, and the first player's focus does not. [HtmlUIRecorder](HTML-CSS-UI-Class-HtmlUIRecorder) writes the player of a pad that belongs to one.

<a id="method-press-key"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) press_key(keycode: `Key`, shift: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, ctrl: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, alt: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Presses and releases a key, with the modifiers given. `ctrl` is the platform's command modifier, as shortcuts read it: Ctrl, or Cmd on macOS, so `press_key(KEY_A, false, true)` selects all everywhere.

<a id="method-put-down"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) put_down()

Drops what [`pick_up`](#method-pick-up) carries.

<a id="method-query"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) query(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Old name of [`query_selector`](#method-query-selector).

<a id="method-query-all"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] query_all(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Old name of [`query_selector_all`](#method-query-selector-all).

<a id="method-query-selector"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) query_selector(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

The first element matching the CSS `selector`, or `null`.

<a id="method-query-selector-all"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] query_selector_all(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Every element matching `selector`, in document order.

<a id="method-scroll"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) scroll(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Turns the mouse wheel over `target` (or the middle of the view when it is `null`) by `delta` pixels.

<a id="method-scroll-into-view"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) scroll_into_view(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Scrolls `target` into view.

<a id="method-set-channel-threshold"></a>
### void set_channel_threshold(threshold: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

How far a color channel may be off (0 to 1) before the pixel counts as different. The default is 2/255, which the same engine on another GPU stays inside.

<a id="method-set-deterministic"></a>
### void set_deterministic(deterministic: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

On by default: the caret does not blink and time moves only by the tester's frames. Off, the caret blinks as it does for a player.

<a id="method-set-frame-time"></a>
### void set_frame_time(msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

The length of one frame the clock steps by. In milliseconds; the default is 1/60 s (`16.667`).

<a id="method-set-output-dir"></a>
### void set_output_dir(dir: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Where failed comparisons write their pictures. The default is the environment variable `HTML_UI_TEST_OUTPUT`, else `user://html_ui_test_output`.

<a id="method-set-print-failures"></a>
### void set_print_failures(print: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Whether a failure is also printed as an error. On by default; test frameworks that count printed errors as failures get them for free, others turn it off and read [`get_failures`](#method-get-failures).

<a id="method-set-strict-hit-test"></a>
### void set_strict_hit_test(strict: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

With it on (the default), [`click`](#method-click), [`hover`](#method-hover) and [`drag`](#method-drag) fail when something other than the target (or a descendant) is at the point they would use, as a player would find the button covered. Off, the event goes to what is on top.

<a id="method-set-update-goldens"></a>
### void set_update_goldens(update: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Whether [`compare_golden`](#method-compare-golden) writes the golden instead of comparing. Off unless `HTML_UI_UPDATE_GOLDENS` is set in the environment.

<a id="method-set-view"></a>
### void set_view(view: [HtmlView](HTML-CSS-UI-Class-HtmlView))

Points the tester at another [HtmlView](HTML-CSS-UI-Class-HtmlView).

<a id="method-settle"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) settle(max_msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 10000.0)

Runs frames until nothing animates any more, or `max_msec` milliseconds have passed. `false` when something still runs (an infinite animation): a golden of such a page is then taken at a fixed time, which is still repeatable.

<a id="method-step"></a>
### void step(delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0)

Runs one frame of `delta` milliseconds (a negative value is the frame time): transitions, animations, held presses, drags, the update.

<a id="method-type-text"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) type_text(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Types `text` with key events into what has focus; with `target`, focuses it first. `false` when nothing has focus.

<a id="method-wait-for"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) wait_for(condition: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0)

Runs frames until `condition` holds, up to `timeout` milliseconds of the tester's clock. A selector or a `{"role", "name"}` [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) holds when it matches a visible element; a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) holds when it returns `true`. `false` on a timeout, with what was waited for in [`get_last_error`](#method-get-last-error). The clock is virtual, so a three second wait takes no real time.

<a id="method-wait-for-screen"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) wait_for_screen(document: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0)

Runs frames until the top screen of the stack ([`create_for_stack`](#method-create-for-stack)) is `document` (the end of its document path, or its node name when it has none) and has finished entering, up to `timeout` milliseconds of the tester's clock. `false` on a timeout, with the screen that was on top in [`get_last_error`](#method-get-last-error). Fails at once on a tester that was not made for a stack.

<a id="method-wait-for-text"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) wait_for_text(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0)

Runs frames until the first element matching `selector` holds `text`.

<a id="method-wait-until-gone"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) wait_until_gone(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), timeout: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 5000.0)

Runs frames until nothing visible matches `selector`.

---
*Generated from `modules/html_ui/doc_classes/HtmlUITester.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
