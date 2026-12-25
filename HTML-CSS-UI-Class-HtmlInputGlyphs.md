**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

**Experimental:** this class may be changed or removed in future versions.

The glyphs `<godot-input>` draws for keys and buttons, per device family.

## Description

`<godot-input action="ui_accept"></godot-input>` shows the key, mouse button or gamepad button the action is bound to in the [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html), on the device the player used last (keyboard and mouse, a gamepad, or touch), and changes when the player switches device, remaps the action or changes the language. There is no HTML element for this, so it is a `godot-` element, like the engine's other additions: it cannot clash with a custom element of yours.

What it draws comes from, in this order, the glyph set named by the project setting `html_ui/input/glyphs` (a saved [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs)): a [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) of the set, an SVG of the set, a label of the set; then the built-in vector glyphs; then the label as text. The built-in set is Kenney's Input Prompts (CC0): monochrome vector art for the keyboard, mouse, Xbox, PlayStation and Switch pads, drawn as an inline `<svg>` `2em` square, so `font-size` sizes it and `color` colors it (the few highlights, such as the pressed direction of a D-pad, keep their own color). A pad that is none of the three families draws the Xbox art. Set the project setting `html_ui/input/glyph_style` to Text for key caps made of text and CSS (`Enter`, `A`, `Cross`, `LB`), which is also what a glyph without art shows.

Several bindings: the first one the action has on the device in use is shown, or every one with `bindings="all"` (separated by a `/`). A key chord is drawn as its keys with a `+`. An action with nothing for the device in use shows its binding on the other device rather than an empty prompt. `device="gamepad"` and `family="playstation"` pin a prompt to one device or pad family, whatever the player uses.

The element is exposed to assistive technology as an image named, for example, `Press A to accept` (`Press {keys} to {action}` with the key names and the action's name, both looked up in the project's translations; the action name is `accept` for `ui_accept`, else the action with its underscores as spaces). An `aria-label` of your own replaces it. For CSS it carries `data-glyph-kind` (`svg`, `texture` or `text`), `data-glyph-family`, `data-glyph-token` and `data-glyph-label`; each glyph is a child `.-godot-glyph` (style `godot-input > svg` or `godot-input > img` for a bigger one), with `.-godot-glyph-separator` between them. The root of the document matches `:-godot-device(keyboard)`, `:-godot-device(gamepad)` or `:-godot-device(touch)`, and while a pad is in use `:-godot-device(xbox)`, `playstation`, `switch` or `generic`, so a page can show or hide hints per device; prompts are hidden on touch by the user agent style sheet. See also [`HtmlView.input_device_changed`](HTML-CSS-UI-Class-HtmlView#signal-input-device-changed).

To use a glyph pack of your own, create an [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs), assign a [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) ([`set_texture`](#method-set-texture)) or an SVG ([`set_svg`](#method-set-svg), markup with `currentColor` so `color` still tints it) to every input it should replace, save it, and set `html_ui/input/glyphs` to it. Inputs without one keep the built-in glyph, so a pack can start with the face buttons only. Texture glyphs are drawn as an `<img>` 1.6 em tall.

Glyphs are looked up by family and token: `keyboard` with the key name as the engine writes it (`Enter`, `Escape`, `A`, `PageUp`, `F5`; modifiers are drawn from the event's modifier flags as `Ctrl`, `Shift`, `Alt` and `Meta`); `mouse` with `mouse_left`, `mouse_right`, `mouse_middle`, `mouse_wheel_up`, `mouse_wheel_down`; and `xbox`, `playstation`, `switch` and `generic` (any other pad) with `south`, `east`, `west`, `north` (the face buttons by position), `back`, `start`, `guide`, `left_shoulder`, `right_shoulder`, `left_trigger`, `right_trigger`, `left_stick`, `right_stick`, `dpad_up`, `dpad_down`, `dpad_left`, `dpad_right`, `touchpad`, `misc1` and `left_stick_left` to `right_stick_down` for stick directions. A texture or SVG for `generic` is used for a family that has none of its own. The pad family comes from `Input.get_joy_name` and the SDL GUID's vendor id; a key's name is the one on the player's keyboard layout when the action is bound to a physical key (on a display server with no layout to ask, such as the web, it is the physical key's own name).

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [labels](#property-labels) | `{}` |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [svgs](#property-svgs) | `{}` |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [textures](#property-textures) | `{}` |

## Methods

| Returns | Method |
| --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [action_verb](#method-action-verb)(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)) static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [builtin_svg](#method-builtin-svg)(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [describe_action](#method-describe-action)(action: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), device: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), family: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) const |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [describe_bindings](#method-describe-bindings)(action: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), device: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), family: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), all: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) const |
| [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs) | [get_active](#method-get-active)() static |
| [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs) | [get_default](#method-get-default)() static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_label](#method-get-label)(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_svg](#method-get-svg)(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) | [get_texture](#method-get-texture)(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| void | [set_label](#method-set-label)(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), label: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_svg](#method-set-svg)(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), svg: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_texture](#method-set-texture)(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [token_for_event](#method-token-for-event)(event: [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html)) static |

## Property Descriptions

<a id="property-labels"></a>
### labels: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = `{}`

Accessors: `set_labels(value)`, `get_labels()`

Text overrides, keyed `"family/token"`.

<a id="property-svgs"></a>
### svgs: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = `{}`

Accessors: `set_svgs(value)`, `get_svgs()`

Inline SVG markup, keyed `"family/token"`; the paths take the prompt's `color` where they use `currentColor`.

<a id="property-textures"></a>
### textures: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = `{}`

Accessors: `set_textures(value)`, `get_textures()`

Textures, keyed `"family/token"`, for example `"xbox/south"` or `"keyboard/Enter"`.

## Method Descriptions

<a id="method-action-verb"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) action_verb(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)) static

What the action is called in the accessible name of a prompt: `accept` for `ui_accept`, `move up` for `ui_up`, and for any other action its name with underscores as spaces (`"jump"`, `"open map"`).

<a id="method-builtin-svg"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) builtin_svg(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

The built-in vector glyph for an input as inline `<svg>` markup (its paths are `currentColor`), or an empty string when there is none.

<a id="method-describe-action"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) describe_action(action: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), device: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), family: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) const

What to draw for the first binding of `action` on `device` (an [`HtmlUI.InputDevice`](HTML-CSS-UI-Class-HtmlUI#enum-inputdevice) value) with gamepad `family` (an [`HtmlUI.GamepadFamily`](HTML-CSS-UI-Class-HtmlUI#enum-gamepadfamily) value), as [`HtmlUI.get_input_device`](HTML-CSS-UI-Class-HtmlUI#method-get-input-device) and [`HtmlUI.get_gamepad_family`](HTML-CSS-UI-Class-HtmlUI#method-get-gamepad-family) return them: a dictionary with `kind` (`"svg"`, `"texture"`, `"text"` or `"none"`), `texture` or `svg`, `label`, `token`, `family`, `device` (the device the binding is on) and `modifiers` (an array of the same for Ctrl, Shift, Alt and Meta). An action with no binding on that device shows its binding on the other one.

**Note:** The names these took before (`"keyboard"`, `"gamepad"`, `"touch"`; `"xbox"`, `"playstation"`, `"switch"`, `"generic"`) still work, are deprecated, warn once and will be removed in 2.0.

<a id="method-describe-bindings"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) describe_bindings(action: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), device: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), family: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), all: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) const

What to draw for each binding of `action` on `device`, or only the first when `all` is `false`: an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of the dictionaries [`describe_action`](#method-describe-action) returns. Bindings that draw the same glyph appear once; an action without bindings gives an empty array.

<a id="method-get-active"></a>
### [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs) get_active() static

The glyph set in use: the one the project setting `html_ui/input/glyphs` names, else [`get_default`](#method-get-default).

<a id="method-get-default"></a>
### [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs) get_default() static

The built-in set: text key caps only. Setting textures on it changes every view.

<a id="method-get-label"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_label(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The text for an input: this set's label, else the built-in one.

<a id="method-get-svg"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_svg(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The SVG markup this set has for an input, or an empty string.

<a id="method-get-texture"></a>
### [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) get_texture(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The texture for an input, or `null`.

<a id="method-set-label"></a>
### void set_label(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), label: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Overrides the text of an input.

<a id="method-set-svg"></a>
### void set_svg(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), svg: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets an input's glyph to inline `<svg>` markup; an empty string removes it. Use `currentColor` for the parts that should take the prompt's `color` and size it with a `viewBox`: the prompt draws it `2em` square.

<a id="method-set-texture"></a>
### void set_texture(family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), token: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html))

Sets the texture of an input; `null` removes it.

<a id="method-token-for-event"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) token_for_event(event: [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html)) static

The token that names the key or button of an input event (a key's name without its modifiers, `mouse_left`, `south`, `left_stick_up`, ...), or an empty string.

---
*Generated from `modules/html_ui/doc_classes/HtmlInputGlyphs.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
