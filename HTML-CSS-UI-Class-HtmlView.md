**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

Shows an HTML document laid out and painted with CSS.

## Description

Loads an [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) (or a string), applies CSS, lays it out with the CSS box model, flexbox and grid, and draws it with the engine's canvas. Input becomes DOM events; `on:click="method"` attributes call `method(event)` (or `method()`, or `method(3, "text")` with the event last when the method takes one more) on the script of the component whose template the element is in, else the view's script, else its scene owner, else the nearest [`HtmlElement.model`](HTML-CSS-UI-Class-HtmlElement#property-model) set on an element around it, else [`model`](#property-model). An argument that is not a literal is an expression read when the event fires: inside a `bind:for` row, `on:click="select(item.id)"` and `on:click="remove_at($index)"` pass the row's values, a name outside a row is read from [`model`](#property-model), and `$event` is the event itself (`on:keydown="key($event.key)"`). A handler argument is an action, so it may call methods that change things (`on:click="take(queue.pop_front())"`); a `bind:*` expression and a `{{ }}` may only read. `bind:*` attributes tie text, attributes, classes, inline styles, visibility, lists, form values and sanitized markup (`bind:html`) to [`model`](#property-model) without script touching the document, and `{{ expression }}` in a text node or an attribute value of the page is replaced by its result as text. Child [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)s named like a `<godot-slot name="...">` are placed in that element; other child Controls are hidden. Gamepad actions `ui_up/down/left/right` move focus spatially and `ui_accept` clicks.

The page's text and its `placeholder`, `title`, `alt`, `aria-label`, button `value` and option `label` are translated with the [TranslationServer](https://docs.godotengine.org/en/stable/classes/class_translationserver.html), as a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) does with `Node.auto_translate_mode`: each text node is a message (white space collapsed), `data-tr-context` gives the message context, `data-tr="KEY"` makes the key the message (the page's text is the default), `data-tr-plural` with `data-tr-n` makes it a plural, and `translate="no"` leaves a subtree alone. What a `bind:text` writes is the data's and is not translated unless `translate="yes"` is on the element. The DOM keeps the source text; layout shows the translation.

**Screens and input.** The `inert` attribute removes a subtree from focus, hit testing and events, and `:-godot-inert` matches it. A `<dialog>` opens with [`HtmlElement.show`](HTML-CSS-UI-Class-HtmlElement#method-show) or [`HtmlElement.show_modal`](HTML-CSS-UI-Class-HtmlElement#method-show-modal); a modal one makes the rest of the page inert, keeps Tab and the D-pad inside it, closes on Escape or `ui_cancel` (after a cancelable `cancel` event, then `close`) and gives focus back to what had it. `-godot-focus-wrap: wrap` makes a container's focus wrap at its edges; `-godot-focus-group: group [left] [right] [up] [down]` keeps the arrows inside a group (leaving by the listed directions only) and remembers its last focused child. Actions are routed as `action` events (`on:action.ui_accept="_method"`); `-godot-hold-duration` (or a `hold-duration` attribute) makes an element hold-to-confirm, with `holdstart`, `holdprogress`, `holdcomplete` and `holdcancel` events and a `--hold-progress` custom property from 0 to 1. `<godot-input action="ui_accept"></godot-input>` draws the button or key for the action on the device in use, from an [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs) set. A stack of screens is an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack).

**The theme as custom properties.** A page reads the items of the theme that styles the view as custom properties, `var(--theme-Button-font_color)`: `--theme-<Type>-<item>`, with the dashes of the item as underscores (`--theme-Button-font-color` works too). A color is a color, a constant or a font size is in px. Only the names a style sheet or the page spells out are made, below every author rule, and the page styles again when the theme changes. With a [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html) linked to the same style sheet (`Theme.stylesheet`) the page and the native Controls share one source of style.

**Stability.** The parts of the API marked experimental (limits and sandbox, tests, drag and drop, gestures, screens and input, text rendering modes, data binding polling and preview) can change in any release; the rest changes only after a release that warns about it. [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) tests a view from a game's own test suite. **Limits.** [`max_dom_nodes`](#property-max-dom-nodes) and the other `max_*` members, [`update_budget_ms`](#property-update-budget-ms) and [`sandbox`](#property-sandbox) keep pages the game did not write from crashing, hanging or reading what they should not.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [allowed_roots](#property-allowed-roots) | `PackedStringArray("res://", "user://")` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [async_image_decode](#property-async-image-decode) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [auto_direction](#property-auto-direction) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [auto_lang](#property-auto-lang) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [bind_poll](#property-bind-poll) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [bind_preview](#property-bind-preview) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [clip_contents](#property-clip-contents) | `true` |
| [ColorScheme](HTML-CSS-UI-Class-HtmlView#enum-colorscheme) | [color_scheme](#property-color-scheme) | `0` |
| [ColorVision](HTML-CSS-UI-Class-HtmlView#enum-colorvision) | [color_vision](#property-color-vision) | `0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [color_vision_correction](#property-color-vision-correction) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [content_minimum_size](#property-content-minimum-size) | `true` |
| [ContrastPreference](HTML-CSS-UI-Class-HtmlView#enum-contrastpreference) | [contrast](#property-contrast) | `0` |
| [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) | [document](#property-document) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_ghost_opacity](#property-drag-ghost-opacity) | `0.7` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_glide](#property-drag-glide) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_pull](#property-drag-pull) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_weight](#property-drag-weight) | `0.0` |
| [FocusMode](https://docs.godotengine.org/en/stable/classes/class_control.html#enum-control-focusmode) | [focus_mode](#property-focus-mode) | `2` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [focus_on_click](#property-focus-on-click) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [font_load_delay](#property-font-load-delay) | `0.0` |
| [ForcedColors](HTML-CSS-UI-Class-HtmlView#enum-forcedcolors) | [forced_colors](#property-forced-colors) | `0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [haptics_enabled](#property-haptics-enabled) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [inert](#property-inert) | `false` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_animations](#property-max-animations) | `2048` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_dom_depth](#property-max-dom-depth) | `256` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_dom_nodes](#property-max-dom-nodes) | `200000` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_iframe_depth](#property-max-iframe-depth) | `3` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_image_dimension](#property-max-image-dimension) | `8192` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_image_pixels](#property-max-image-pixels) | `33554432` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_images](#property-max-images) | `1024` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_import_depth](#property-max-import-depth) | `8` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_selector_complexity](#property-max-selector-complexity) | `64` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_style_rules](#property-max-style-rules) | `50000` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_stylesheet_bytes](#property-max-stylesheet-bytes) | `4194304` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_svg_cache_bytes](#property-max-svg-cache-bytes) | `33554432` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [min_font_size](#property-min-font-size) | `0.0` |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [model](#property-model) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [mouse_passthrough_empty](#property-mouse-passthrough-empty) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [msdf_min_size](#property-msdf-min-size) | `64.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [paper_white](#property-paper-white) | `0.0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [picture_in_picture_enabled](#property-picture-in-picture-enabled) | `false` |
| [MotionPreference](HTML-CSS-UI-Class-HtmlView#enum-motionpreference) | [reduced_motion](#property-reduced-motion) | `0` |
| [SoundPreference](HTML-CSS-UI-Class-HtmlView#enum-soundpreference) | [reduced_sound](#property-reduced-sound) | `0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [report_text_overflow](#property-report-text-overflow) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [sandbox](#property-sandbox) | `false` |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [sandbox_allowed_calls](#property-sandbox-allowed-calls) | `PackedStringArray()` |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [sandbox_file_types](#property-sandbox-file-types) | `PackedStringArray("png", "jpg", "jpeg", "webp", "bmp", "svg", "ttf", "otf", "woff", "woff2", "wav", "ogg", "mp3", "ogv", "css", "html", "htm")` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [script_handlers_enabled](#property-script-handlers-enabled) | `true` |
| [ScrollbarStyle](HTML-CSS-UI-Class-HtmlView#enum-scrollbarstyle) | [scrollbar_style](#property-scrollbar-style) | `0` |
| [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) | [sound_bus](#property-sound-bus) | `&""` |
| [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme) | [sound_theme](#property-sound-theme) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [sounds_enabled](#property-sounds-enabled) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [stick_scroll_enabled](#property-stick-scroll-enabled) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [stick_scroll_speed](#property-stick-scroll-speed) | `900.0` |
| [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)[] | [stylesheets](#property-stylesheets) | `[]` |
| [TextRendering](HTML-CSS-UI-Class-HtmlView#enum-textrendering) | [text_rendering](#property-text-rendering) | `0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [text_scale](#property-text-scale) | `1.0` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [theme_variant](#property-theme-variant) | `""` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [title_tooltips](#property-title-tooltips) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [tooltip_delay](#property-tooltip-delay) | `0.5` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [touch_text_selection](#property-touch-text-selection) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [typewriter_accept](#property-typewriter-accept) | `true` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [update_budget_ms](#property-update-budget-ms) | `1000` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [user_agent_stylesheet](#property-user-agent-stylesheet) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [virtual_cursor_enabled](#property-virtual-cursor-enabled) | `false` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [virtual_cursor_speed](#property-virtual-cursor-speed) | `700.0` |

## Methods

| Returns | Method |
| --- | --- |
| void | [add_stylesheet_string](#method-add-stylesheet-string)(css: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [advance_typewriters](#method-advance-typewriters)() |
| void | [announce](#method-announce)(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), assertive: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [audit_accessibility](#method-audit-accessibility)() |
| void | [cancel_drag](#method-cancel-drag)() |
| void | [clear_fallback_fonts](#method-clear-fallback-fonts)() static |
| void | [clear_find](#method-clear-find)() |
| void | [clear_highlight](#method-clear-highlight)() |
| void | [clear_hyphenation_dictionaries](#method-clear-hyphenation-dictionaries)() static |
| void | [clear_selection](#method-clear-selection)() |
| void | [clear_stylesheet_strings](#method-clear-stylesheet-strings)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [compute_hdr_multiplier](#method-compute-hdr-multiplier)(paper_white_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), reference_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), hdr_output: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [create_element](#method-create-element)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [dump_layout](#method-dump-layout)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [edit_sheet_source](#method-edit-sheet-source)(sheet_index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [ensure_input_actions](#method-ensure-input-actions)() static |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [find_next](#method-find-next)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [find_previous](#method-find-previous)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [find_text](#method-find-text)(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), case_sensitive: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [find_text_overflows](#method-find-text-overflows)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [focus_next_element](#method-focus-next-element)(backward: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_currency](#method-format-currency)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), currency: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "symbol", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_date](#method-format-date)(unix_time: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "medium", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_number](#method-format-number)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_percent](#method-format-percent)(fraction: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_relative_time](#method-format-relative-time)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), unit: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "long", numeric: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "always", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_accessibility_tree](#method-get-accessibility-tree)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_accessibility_tree_text](#method-get-accessibility-tree-text)() |
| [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation)[] | [get_animations](#method-get-animations)() |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_binding_stats](#method-get-binding-stats)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_body](#method-get-body)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_computed_style](#method-get-computed-style)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_computed_styles](#method-get-computed-styles)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_css_warnings](#method-get-css-warnings)() |
| [DebugDraw](HTML-CSS-UI-Class-HtmlView#enum-debugdraw) | [get_debug_draw](#method-get-debug-draw)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_default_computed_properties](#method-get-default-computed-properties)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_document_element](#method-get-document-element)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element_at](#method-get-element-at)(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element_at_point](#method-get-element-at-point)(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element_by_id](#method-get-element-by-id)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_env_variable](#method-get-env-variable)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_find_current_index](#method-get-find-current-index)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_find_match_count](#method-get-find-match-count)() const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html)[] | [get_find_match_rects](#method-get-find-match-rects)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_focused_element](#method-get-focused-element)() |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_forced_state](#method-get-forced-state)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_gamepad_family](#method-get-gamepad-family)() static |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_hdr_multiplier](#method-get-hdr-multiplier)() const |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_inherited_declarations](#method-get-inherited-declarations)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_input_device](#method-get-input-device)() static |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_malloc_memory_usage](#method-get-malloc-memory-usage)() static |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_matched_declarations](#method-get-matched-declarations)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_paint_stats](#method-get-paint-stats)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_part_computed_style](#method-get-part-computed-style)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), part: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_raster_scale](#method-get-raster-scale)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_registered_components](#method-get-registered-components)() static |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_scroll_offset](#method-get-scroll-offset)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_selected_text](#method-get-selected-text)() |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_sheet_list](#method-get-sheet-list)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_theme_variants](#method-get-theme-variants)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_timeline_time](#method-get-timeline-time)() const |
| [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) | [get_ui_sound_bus](#method-get-ui-sound-bus)() const |
| [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) | [get_ui_sound_stream](#method-get-ui-sound-stream)(sound: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_update_stats](#method-get-update-stats)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_update_timings](#method-get-update-timings)() const |
| [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) | [get_view_transition](#method-get-view-transition)() const |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_virtual_cursor_position](#method-get-virtual-cursor-position)() const |
| void | [haptic](#method-haptic)(preset: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), device: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1) |
| void | [highlight_element](#method-highlight-element)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), layer: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_dragging](#method-is-dragging)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_input_device_locked](#method-is-input-device-locked)() static |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_manual_clock](#method-is-manual-clock)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_sound_reduced](#method-is-sound-reduced)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_system_fonts_enabled](#method-is-system-fonts-enabled)() static |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_update_suspended](#method-is-update-suspended)() const |
| void | [load_html_string](#method-load-html-string)(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [move_focus](#method-move-focus)(direction: [Direction](HTML-CSS-UI-Class-HtmlView#enum-direction)) |
| void | [notify_changed](#method-notify-changed)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| void | [notify_list_changed](#method-notify-list-changed)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [pick_up](#method-pick-up)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [play_ui_sound](#method-play-ui-sound)(sound: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), volume_db: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, pitch_scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0) |
| void | [process_frame_for_test](#method-process-frame-for-test)(delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [put_down](#method-put-down)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [query_selector](#method-query-selector)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] | [query_selector_all](#method-query-selector-all)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [register_component](#method-register-component)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| void | [register_component_source](#method-register-component-source)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script: [Script](https://docs.godotengine.org/en/stable/classes/class_script.html) = null) static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [register_property](#method-register-property)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), syntax: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), inherits: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), initial_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| void | [register_text_effect](#method-register-text-effect)(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), effect: [HtmlTextEffect](HTML-CSS-UI-Class-HtmlTextEffect)) |
| void | [reload_image](#method-reload-image)(url: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [request_cancel](#method-request-cancel)() |
| void | [rescan_components](#method-rescan-components)() static |
| void | [retranslate](#method-retranslate)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [route_action](#method-route-action)(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, strength: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, echo: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [scroll_by](#method-scroll-by)(delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0) |
| void | [scroll_to](#method-scroll-to)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [scroll_to_fragment](#method-scroll-to-fragment)(fragment: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [select_all_text](#method-select-all-text)() |
| void | [set_debug_draw](#method-set-debug-draw)(mode: [DebugDraw](HTML-CSS-UI-Class-HtmlView#enum-debugdraw)) |
| void | [set_emoji_font](#method-set-emoji-font)(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)) static |
| void | [set_env_variable](#method-set-env-variable)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_fallback_fonts](#method-set-fallback-fonts)(fonts: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)[], language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| void | [set_forced_state](#method-set-forced-state)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), hover: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), active: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), focus: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_hyphenation_dictionary](#method-set-hyphenation-dictionary)(language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), patterns: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| void | [set_input_device](#method-set-input-device)(device: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), gamepad_family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "generic") static |
| void | [set_input_device_locked](#method-set-input-device-locked)(locked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static |
| void | [set_manual_clock](#method-set-manual-clock)(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_raster_scale](#method-set-raster-scale)(scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [set_scroll_offset](#method-set-scroll-offset)(offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| void | [set_system_fonts_enabled](#method-set-system-fonts-enabled)(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static |
| void | [set_virtual_cursor_position](#method-set-virtual-cursor-position)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) | [start_view_transition](#method-start-view-transition)(update: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), types: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = PackedStringArray()) |
| void | [unregister_component](#method-unregister-component)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| void | [unregister_text_effect](#method-unregister-text-effect)(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)) |
| void | [update_now](#method-update-now)() |

## Signals

<a id="signal-accessibility-announced"></a>
### accessibility_announced(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), assertive: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

**Experimental:** this signal may be changed or removed in future versions.

Emitted with what a screen reader is told by a live region that changed (`aria-live`, `role="alert"`, `role="status"`, `aria-atomic`) or by [`announce`](#method-announce). Only while a screen reader is active (and for [`announce`](#method-announce) always), so a game can mirror it as a caption.

<a id="signal-file-dialog-requested"></a>
### file_dialog_requested(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), multiple: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), accept: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this signal may be changed or removed in future versions.

Emitted when the player activates an `input type="file"` (a click, Space or Enter) and something is connected to this signal: the view then shows no chooser of its own, and the page answers with [`HtmlElement.set_files`](HTML-CSS-UI-Class-HtmlElement#method-set-files). `accept` is the element's `accept` attribute and `multiple` whether it has `multiple`. Without a connection the view uses the system's native file dialog, or the engine's [FileDialog](https://docs.godotengine.org/en/stable/classes/class_filedialog.html) where there is none, and on the web the browser's own chooser.

<a id="signal-find-changed"></a>
### find_changed(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

**Experimental:** this signal may be changed or removed in future versions.

Emitted when the current match of [`find_text`](#method-find-text) or the number of matches changes: `index` is the current match (`-1` for none), `count` the number of matches.

<a id="signal-haptic-requested"></a>
### haptic_requested(preset: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), device: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

**Experimental:** this signal may be changed or removed in future versions.

Emitted when a haptic preset is played ([`haptic`](#method-haptic), or `-godot-haptic` on an activated element), whether or not a gamepad is connected, so a game can route it to its own feedback.

<a id="signal-html-event"></a>
### html_event(event: [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent))

Emitted for every dispatched event after DOM dispatch, unless a listener stopped its propagation.

<a id="signal-input-device-changed"></a>
### input_device_changed(device: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), gamepad_family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this signal may be changed or removed in future versions.

Emitted, while the view updates, when the device in use ([`get_input_device`](#method-get-input-device)) or the family of the pad in use ([`get_gamepad_family`](#method-get-gamepad-family)) changes: the player picked up the pad, or went back to the keyboard. Not emitted for what the view saw when it started.

<a id="signal-painted"></a>
### painted()

**Experimental:** this signal may be changed or removed in future versions.

Emitted at the end of an update that changed what the page draws (it touched at least one canvas item). Not emitted by an update that found the picture as it was. [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) redraws its viewport on it.

<a id="signal-ui-sound-requested"></a>
### ui_sound_requested(sound: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), event: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), volume_db: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), pitch_scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

**Experimental:** this signal may be changed or removed in future versions.

Emitted for every UI sound that passed the rate limit (counted in the time of the view's frames, so a movie being written keeps it in step) and the reduced-sound preference, whether or not it plays (see [`sounds_enabled`](#property-sounds-enabled)). `sound` is the name or url from the style sheet, `event` is `"hover"`, `"press"`, `"focus"`, `"open"`, `"close"`, `"change"`, `"drag"`, `"drop"`, `"error"` or `"type"` (a character the typewriter showed; `""` for [`play_ui_sound`](#method-play-ui-sound)), `element` is the element whose property named it, `volume_db` comes from `-godot-sound-volume` and `pitch_scale` from `-godot-sound-pitch` (already picked at random from a range).

<a id="signal-view-transition-started"></a>
### view_transition_started(transition: [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition))

Emitted when loading another page started a view transition (both pages have `@view-transition { navigation: auto }`, see [`load_html_string`](#method-load-html-string)), once its pseudo-elements exist. A transition made by [`start_view_transition`](#method-start-view-transition) is returned by it and is not announced here.

## Enumerations

<a id="enum-colorscheme"></a>
### enum ColorScheme

<a id="constant-color-scheme-auto"></a>
- **COLOR_SCHEME_AUTO** = `0`  
  Ask the project setting, then the operating system.
<a id="constant-color-scheme-light"></a>
- **COLOR_SCHEME_LIGHT** = `1`  
  Light.
<a id="constant-color-scheme-dark"></a>
- **COLOR_SCHEME_DARK** = `2`  
  Dark.

<a id="enum-motionpreference"></a>
### enum MotionPreference

<a id="constant-motion-auto"></a>
- **MOTION_AUTO** = `0`  
  Ask the project setting, then the operating system.
<a id="constant-motion-no-preference"></a>
- **MOTION_NO_PREFERENCE** = `1`  
  `no-preference`.
<a id="constant-motion-reduce"></a>
- **MOTION_REDUCE** = `2`  
  `reduce`.

<a id="enum-contrastpreference"></a>
### enum ContrastPreference

<a id="constant-contrast-auto"></a>
- **CONTRAST_AUTO** = `0`  
  Ask the project setting, then the operating system.
<a id="constant-contrast-no-preference"></a>
- **CONTRAST_NO_PREFERENCE** = `1`  
  `no-preference`.
<a id="constant-contrast-more"></a>
- **CONTRAST_MORE** = `2`  
  `more`.
<a id="constant-contrast-less"></a>
- **CONTRAST_LESS** = `3`  
  `less`.

<a id="enum-forcedcolors"></a>
### enum ForcedColors

<a id="constant-forced-colors-auto"></a>
- **FORCED_COLORS_AUTO** = `0`  
  Ask the project setting; off when that is Auto.
<a id="constant-forced-colors-none"></a>
- **FORCED_COLORS_NONE** = `1`  
  `forced-colors: none`.
<a id="constant-forced-colors-active"></a>
- **FORCED_COLORS_ACTIVE** = `2`  
  `forced-colors: active`.

<a id="enum-colorvision"></a>
### enum ColorVision

<a id="constant-color-vision-none"></a>
- **COLOR_VISION_NONE** = `0`  
  **Experimental:** this value may be changed or removed in future versions.
  No filter (or the project setting's).
<a id="constant-color-vision-protanopia"></a>
- **COLOR_VISION_PROTANOPIA** = `1`  
  **Experimental:** this value may be changed or removed in future versions.
  Red-blind.
<a id="constant-color-vision-deuteranopia"></a>
- **COLOR_VISION_DEUTERANOPIA** = `2`  
  **Experimental:** this value may be changed or removed in future versions.
  Green-blind.
<a id="constant-color-vision-tritanopia"></a>
- **COLOR_VISION_TRITANOPIA** = `3`  
  **Experimental:** this value may be changed or removed in future versions.
  Blue-blind.
<a id="constant-color-vision-achromatopsia"></a>
- **COLOR_VISION_ACHROMATOPSIA** = `4`  
  **Experimental:** this value may be changed or removed in future versions.
  No color: luminance only.

<a id="enum-soundpreference"></a>
### enum SoundPreference

<a id="constant-sounds-auto"></a>
- **SOUNDS_AUTO** = `0`  
  **Experimental:** this value may be changed or removed in future versions.
  Ask the project setting.
<a id="constant-sounds-normal"></a>
- **SOUNDS_NORMAL** = `1`  
  **Experimental:** this value may be changed or removed in future versions.
  Every UI sound plays.
<a id="constant-sounds-reduced"></a>
- **SOUNDS_REDUCED** = `2`  
  **Experimental:** this value may be changed or removed in future versions.
  Hover, focus, change, drag and drop sounds are left out.

<a id="enum-scrollbarstyle"></a>
### enum ScrollbarStyle

<a id="constant-scrollbar-style-auto"></a>
- **SCROLLBAR_STYLE_AUTO** = `0`  
  **Experimental:** this value may be changed or removed in future versions.
  Follow the project setting `html_ui/scrollbars/style`.
<a id="constant-scrollbar-style-overlay"></a>
- **SCROLLBAR_STYLE_OVERLAY** = `1`  
  **Experimental:** this value may be changed or removed in future versions.
  Scrollbars float over the content and take no room.
<a id="constant-scrollbar-style-classic"></a>
- **SCROLLBAR_STYLE_CLASSIC** = `2`  
  **Experimental:** this value may be changed or removed in future versions.
  Scrollbars take room beside the content, as in a desktop browser.

<a id="enum-scrollbehavior"></a>
### enum ScrollBehavior

<a id="constant-scroll-behavior-auto"></a>
- **SCROLL_BEHAVIOR_AUTO** = `0`  
  **Experimental:** this value may be changed or removed in future versions.
  The container's `scroll-behavior` decides: `smooth` animates, `auto` jumps. Snapping containers always ease to the snap position.
<a id="constant-scroll-behavior-instant"></a>
- **SCROLL_BEHAVIOR_INSTANT** = `1`  
  **Experimental:** this value may be changed or removed in future versions.
  Jumps.
<a id="constant-scroll-behavior-smooth"></a>
- **SCROLL_BEHAVIOR_SMOOTH** = `2`  
  **Experimental:** this value may be changed or removed in future versions.
  Animates, whatever `scroll-behavior` says.

<a id="enum-textrendering"></a>
### enum TextRendering

<a id="constant-text-rendering-auto"></a>
- **TEXT_RENDERING_AUTO** = `0`  
  **Experimental:** this value may be changed or removed in future versions.
  MSDF glyphs for text that is scaled, rotated or skewed by a `transform`, text whose `font-size` is being animated, and text at least [`msdf_min_size`](#property-msdf-min-size) pixels on screen; hinted bitmap glyphs for everything else.
<a id="constant-text-rendering-bitmap"></a>
- **TEXT_RENDERING_BITMAP** = `1`  
  **Experimental:** this value may be changed or removed in future versions.
  Always bitmap glyphs.
<a id="constant-text-rendering-msdf"></a>
- **TEXT_RENDERING_MSDF** = `2`  
  **Experimental:** this value may be changed or removed in future versions.
  Always MSDF glyphs.

<a id="enum-debugdraw"></a>
### enum DebugDraw

<a id="constant-debug-draw-none"></a>
- **DEBUG_DRAW_NONE** = `0`  
  **Experimental:** this value may be changed or removed in future versions.
  The page as it is.
<a id="constant-debug-draw-overdraw"></a>
- **DEBUG_DRAW_OVERDRAW** = `1`  
  **Experimental:** this value may be changed or removed in future versions.
  Every painted area is tinted by how many painted layers (backgrounds, borders, shadows, images, text) cover it: blue 1, green 2, yellow 3, orange 4, red 5 or more. Clips and transforms are honored. The numbers are in [`get_update_stats`](#method-get-update-stats).
<a id="constant-debug-draw-paint-flash"></a>
- **DEBUG_DRAW_PAINT_FLASH** = `2`  
  **Experimental:** this value may be changed or removed in future versions.
  The regions an update recorded again flash red and fade out over about half a second. The first flash is the whole view, when the mode is turned on. The granularity is the painter's: a run of paint operations that changed is recorded again as a whole.

<a id="enum-direction"></a>
### enum Direction

<a id="constant-dir-up"></a>
- **DIR_UP** = `0`  
  Up.
<a id="constant-dir-down"></a>
- **DIR_DOWN** = `1`  
  Down.
<a id="constant-dir-left"></a>
- **DIR_LEFT** = `2`  
  Left.
<a id="constant-dir-right"></a>
- **DIR_RIGHT** = `3`  
  Right.

## Property Descriptions

<a id="property-allowed-roots"></a>
### allowed_roots: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = `PackedStringArray("res://", "user://")`

Accessors: `set_allowed_roots(value)`, `get_allowed_roots()`

**Experimental:** this property may be changed or removed in future versions.

The folders `url()`, `<img src>`, `<link href>`, `@import` and `@font-face` may read from, as `res://` paths or `user://` ones (`"res://mods/frogs/"`). A path outside every root, one with a `..` that climbs out of it, and an absolute file system path are refused with one warning. The default is the project setting `html_ui/security/allowed_roots`; with [`sandbox`](#property-sandbox) on and no roots, nothing is read.

<a id="property-async-image-decode"></a>
### async_image_decode: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_async_image_decode(value)`, `get_async_image_decode()`

**Experimental:** this property may be changed or removed in future versions.

Whether the pictures of the page (`<img>`, `background-image`, `list-style-image`, `content: url()`, `border-image`, masks and the like) are decoded off the main thread. A picture that has not arrived is neither broken (no alt text, no broken image icon) nor sized: an `<img>` takes the size its `width` and `height` attributes or its CSS give it, else nothing, and only what uses the picture is laid out and painted again when it arrives. [`update_now`](#method-update-now) is the synchronous update: it decodes what the page needs in place, so a script that asks for the page now gets it as it will look. The default is the project setting `html_ui/images/async_decode` (on; off in the editor). The project setting `html_ui/debug/image_load_delay` holds every picture back for that many seconds, to see the pending state on a machine that loads files at once. Where there are no threads (a web export without thread support) the browser decodes the PNG, JPEG and WebP files on a worker (`html_ui/images/web_decode`), and the main thread decodes the pictures it cannot hand over (imported resources) in small slices of a frame.

<a id="property-auto-direction"></a>
### auto_direction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_auto_direction(value)`, `get_auto_direction()`

When `true`, the root element gets `dir="rtl"` while the view's layout direction is right to left (its locale, as for a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html): see `Control.layout_direction`), so the whole page mirrors, and loses it again otherwise. A `dir` the page's own `<html>` carries is never touched.

<a id="property-auto-lang"></a>
### auto_lang: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_auto_lang(value)`, `get_auto_lang()`

When `true`, the root element's `lang` is the locale (`fr-CA` for `fr_CA`) and follows it, which is what `:lang()`, the choice of CJK glyph forms and the fallback fonts read. Turn it off to keep the `lang` the page was written with.

<a id="property-bind-poll"></a>
### bind_poll: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_bind_poll(value)`, `get_bind_poll()`

**Experimental:** this property may be changed or removed in future versions.

When `true`, every data binding is evaluated every frame and compared with its last result, so the model can change without [`notify_changed`](#method-notify-changed). Only differences are written, but the evaluations themselves cost a little per binding per frame; leave it off for large pages and announce changes instead.

<a id="property-bind-preview"></a>
### bind_preview: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_bind_preview(value)`, `get_bind_preview()`

**Experimental:** this property may be changed or removed in future versions.

For tools that show a page without its game: while [`model`](#property-model) is `null`, bindings read the JSON of the document's `<script type="application/json" id="html-sample-model">` element as the model (when there is none, they leave the page's static content alone), and a binding that cannot be read is logged only with `--verbose`, never as a warning. The HTML UI editor's preview turns this on.

<a id="property-clip-contents"></a>
### clip_contents: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_clip_contents(value)`, `is_clipping_contents()`

Overrides the property of [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) with the same name; only its default differs here.

<a id="property-color-scheme"></a>
### color_scheme: [ColorScheme](HTML-CSS-UI-Class-HtmlView#enum-colorscheme) = `0`

Accessors: `set_color_scheme(value)`, `get_color_scheme()`

What `prefers-color-scheme` answers for this page. [`COLOR_SCHEME_AUTO`](#constant-color-scheme-auto) asks the project's theme variant first (`ThemeDB.theme_variant`: `dark` or `light` in its name), then the project setting `html_ui/accessibility/color_scheme`, and when that is Auto too, the operating system's dark mode. Forced colors use the dark or the light palette to match.

<a id="property-color-vision"></a>
### color_vision: [ColorVision](HTML-CSS-UI-Class-HtmlView#enum-colorvision) = `0`

Accessors: `set_color_vision(value)`, `get_color_vision()`

**Experimental:** this property may be changed or removed in future versions.

Shows the page as a person with a color vision deficiency sees it (or, with [`color_vision_correction`](#property-color-vision-correction), shifts the colors so they can be told apart), to design and check color coding: [`COLOR_VISION_PROTANOPIA`](#constant-color-vision-protanopia), [`COLOR_VISION_DEUTERANOPIA`](#constant-color-vision-deuteranopia), [`COLOR_VISION_TRITANOPIA`](#constant-color-vision-tritanopia) (Machado, Oliveira and Fernandes 2009, full severity, in linear light) or [`COLOR_VISION_ACHROMATOPSIA`](#constant-color-vision-achromatopsia) (luminance only). [`COLOR_VISION_NONE`](#constant-color-vision-none) defers to the project setting `html_ui/accessibility/color_vision`.

The filter is an internal [ColorRect](https://docs.godotengine.org/en/stable/classes/class_colorrect.html) over the whole view whose shader reads what is drawn under it from the screen texture, so it also colors whatever is behind a transparent page. While it is on it costs a copy of the view's region of the back buffer and one fetch and a 3x3 matrix multiply per pixel of the view each frame; with it off nothing is allocated.

<a id="property-color-vision-correction"></a>
### color_vision_correction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_color_vision_correction(value)`, `get_color_vision_correction()`

**Experimental:** this property may be changed or removed in future versions.

With a deficiency chosen in [`color_vision`](#property-color-vision), daltonizes instead of simulating: the part of each color the deficiency loses is moved into channels the viewer can tell apart.

<a id="property-content-minimum-size"></a>
### content_minimum_size: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_content_minimum_size(value)`, `get_content_minimum_size()`

When `true`, the view's minimum size follows its content: the narrowest width the page can take and the height it needs at that width, so a container grows the view to fit. The height is measured with no height to fill: a percentage of the view's height counts for nothing, and a page whose styles read the view's height (`vh` units, a media query on the height) gives no minimum height, since its height is the view's. When `false` the view keeps the size it is given and the page overflows (scrolls) like a browser window, which is what the parity harness needs.

<a id="property-contrast"></a>
### contrast: [ContrastPreference](HTML-CSS-UI-Class-HtmlView#enum-contrastpreference) = `0`

Accessors: `set_contrast(value)`, `get_contrast()`

What `prefers-contrast` answers. [`CONTRAST_AUTO`](#constant-contrast-auto) asks the project's theme variant first (`ThemeDB.theme_variant`: `high-contrast` or `low-contrast` in its name), then the project setting `html_ui/accessibility/contrast`, then the operating system's "increase contrast" setting (which answers `more`). Forced colors answer `custom`.

<a id="property-document"></a>
### document: [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument)

Accessors: `set_document(value)`, `get_document()`

The document to show. Parsed synchronously when set.

<a id="property-drag-ghost-opacity"></a>
### drag_ghost_opacity: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.7`

Accessors: `set_drag_ghost_opacity(value)`, `get_drag_ghost_opacity()`

**Experimental:** this property may be changed or removed in future versions.

How opaque the drag image is. The image is a snapshot of the dragged element, captured with `:-godot-drag-image` set so a stylesheet can restyle it.

<a id="property-drag-glide"></a>
### drag_glide: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_drag_glide(value)`, `get_drag_glide()`

How long the drag image takes, in seconds, to glide back when a drop is refused or canceled, or into the slot that took it. At `0.0` it is gone at once. [`HtmlDataTransfer.glide`](HTML-CSS-UI-Class-HtmlDataTransfer#property-glide) sets it for one drag. While it glides back, the element keeps `:-godot-dragging`.

<a id="property-drag-pull"></a>
### drag_pull: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_drag_pull(value)`, `get_drag_pull()`

How far the drag image leans from the pointer to the middle of a slot that would take it, from `0.0` to `1.0`. [`HtmlDataTransfer.pull`](HTML-CSS-UI-Class-HtmlDataTransfer#property-pull) sets it for one drag.

<a id="property-drag-weight"></a>
### drag_weight: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_drag_weight(value)`, `get_drag_weight()`

How much the drag image trails the pointer and leans with its speed, from `0.0` to `1.0`. [`HtmlDataTransfer.weight`](HTML-CSS-UI-Class-HtmlDataTransfer#property-weight) sets it for one drag. Like [`drag_glide`](#property-drag-glide) and [`drag_pull`](#property-drag-pull), it does nothing for users who prefer less motion.

<a id="property-focus-mode"></a>
### focus_mode: [FocusMode](https://docs.godotengine.org/en/stable/classes/class_control.html#enum-control-focusmode) = `2`

Accessors: `set_focus_mode(value)`, `get_focus_mode()`

Overrides the property of [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) with the same name; only its default differs here.

<a id="property-focus-on-click"></a>
### focus_on_click: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_focus_on_click(value)`, `get_focus_on_click()`

Whether clicking an element takes Godot focus for the view. A view whose `Control.focus_mode` is `Control.FOCUS_NONE` never takes it: its elements still get the click, quietly, as with any other [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) (a HUD of buttons that must not take the keyboard).

<a id="property-font-load-delay"></a>
### font_load_delay: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_font_load_delay(value)`, `get_font_load_delay()`

**Experimental:** this property may be changed or removed in future versions.

Seconds every `@font-face` font is held back (a debug setting). Faces load off the main thread ([ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) threaded loads, else a worker task) and the text that uses one is measured and drawn again when it arrives, and no other text is; at `0` that is as soon as the file is read, which on a local disk is a frame or two, and [`update_now`](#method-update-now) waits for it. With a delay (a slow disk, or a test, or the project setting `html_ui/debug/font_load_delay`) the periods run as in Chrome: text set in a face that is not there is invisible for `font-display: block` (and `auto`) for 3 s and for `fallback` and `optional` for 100 ms, in the fallback font after that and with `swap` from the start; the font swaps in when it arrives, except for `fallback` after 3 s and `optional` after 100 ms.

<a id="property-forced-colors"></a>
### forced_colors: [ForcedColors](HTML-CSS-UI-Class-HtmlView#enum-forcedcolors) = `0`

Accessors: `set_forced_colors(value)`, `get_forced_colors()`

Forced colors mode (`forced-colors: active`): the page's colors are replaced by a small system palette, as Windows High Contrast does (CSS Color Adjust Module Level 1). Text becomes `CanvasText` (`LinkText` on links, `GrayText` when disabled, `ButtonText` and `FieldText` on controls), backgrounds become `Canvas` (`ButtonFace`, `Field`) keeping their alpha, borders and outlines take the text color, shadows and gradients are removed and `url()` images stay. An element with `forced-color-adjust: none` keeps its own colors; `preserve-parent-color` keeps only its text color. The palette is black on white in a light color scheme and white on black in a dark one. [`FORCED_COLORS_AUTO`](#constant-forced-colors-auto) asks the project setting `html_ui/accessibility/forced_colors` and means off when that is Auto. Native controls (the range track, the progress bar) keep their own look.

<a id="property-haptics-enabled"></a>
### haptics_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_haptics_enabled(value)`, `get_haptics_enabled()`

**Experimental:** this property may be changed or removed in future versions.

When `false`, `-godot-haptic` vibrates nothing (it still emits [`haptic_requested`](#signal-haptic-requested) through [`haptic`](#method-haptic) calls).

<a id="property-inert"></a>
### inert: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_inert(value)`, `is_inert()`

**Experimental:** this property may be changed or removed in future versions.

Makes the whole view inert: it takes no input, nothing in it can be focused, and the document element matches `:-godot-inert`. The focus it had is kept and comes back when it is not inert any more. [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack) uses this for the screens below the top one.

<a id="property-max-animations"></a>
### max_animations: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `2048`

Accessors: `set_max_animations(value)`, `get_max_animations()`

**Experimental:** this property may be changed or removed in future versions.

How many elements may run transitions or keyframe animations at once. A new one past the cap jumps to its end state.

<a id="property-max-dom-depth"></a>
### max_dom_depth: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `256`

Accessors: `set_max_dom_depth(value)`, `get_max_dom_depth()`

**Experimental:** this property may be changed or removed in future versions.

The deepest element nesting. Parsed nodes below it are left out and an insertion that would pass it fails. This also keeps a hostile page from running layout out of stack.

<a id="property-max-dom-nodes"></a>
### max_dom_nodes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `200000`

Accessors: `set_max_dom_nodes(value)`, `get_max_dom_nodes()`

**Experimental:** this property may be changed or removed in future versions.

The most live nodes (elements, text, comments) the page may hold. The parser stops at the cap, [`create_element`](#method-create-element) fails past it and bound lists and templates stop making rows; one warning says so. `0` is no limit. The default is the project setting `html_ui/limits/max_dom_nodes`, as for every limit below.

<a id="property-max-iframe-depth"></a>
### max_iframe_depth: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `3`

Accessors: `set_max_iframe_depth(value)`, `get_max_iframe_depth()`

**Experimental:** this property may be changed or removed in future versions.

How many `<iframe>`s may sit inside one another. A frame past it stays empty and one warning is printed.

<a id="property-max-image-dimension"></a>
### max_image_dimension: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `8192`

Accessors: `set_max_image_dimension(value)`, `get_max_image_dimension()`

**Experimental:** this property may be changed or removed in future versions.

The longest side, in pixels, of an image the page may use. A bigger one is treated as missing.

<a id="property-max-image-pixels"></a>
### max_image_pixels: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `33554432`

Accessors: `set_max_image_pixels(value)`, `get_max_image_pixels()`

**Experimental:** this property may be changed or removed in future versions.

The most pixels (width times height) an image the page may use can have. The default, 32 million (8192 x 4096), is 128 MB as RGBA8, so a single image cannot take a large share of video memory, as Chrome also refuses what it cannot hold. A bigger one is treated as missing, with one warning, and a PNG, JPEG, WebP, BMP, DDS, TGA, HDR, EXR or KTX one is refused from its header before any pixel is decoded. `0` means no limit. [`max_image_dimension`](#property-max-image-dimension) still limits the longest side.

<a id="property-max-images"></a>
### max_images: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `1024`

Accessors: `set_max_images(value)`, `get_max_images()`

**Experimental:** this property may be changed or removed in future versions.

How many different images the page may use. The same image used again costs nothing.

<a id="property-max-import-depth"></a>
### max_import_depth: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `8`

Accessors: `set_max_import_depth(value)`, `get_max_import_depth()`

**Experimental:** this property may be changed or removed in future versions.

How many `@import` levels deep sheets are followed. `0` turns `@import` off. A sheet that imports itself, directly or through another, is loaded once.

<a id="property-max-selector-complexity"></a>
### max_selector_complexity: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `64`

Accessors: `set_max_selector_complexity(value)`, `get_max_selector_complexity()`

**Experimental:** this property may be changed or removed in future versions.

The most simple selectors in one selector, counting those inside `:is()`, `:not()` and the like. A rule with a more complex selector is dropped. Applies to the sheets the view makes (`<style>`, [`add_stylesheet_string`](#method-add-stylesheet-string)); a [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet) resource is parsed with the project setting.

<a id="property-max-style-rules"></a>
### max_style_rules: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `50000`

Accessors: `set_max_style_rules(value)`, `get_max_style_rules()`

**Experimental:** this property may be changed or removed in future versions.

The most rules in one stylesheet, rules inside `@media` and nested rules included. The rest are dropped and the sheet's errors say so.

<a id="property-max-stylesheet-bytes"></a>
### max_stylesheet_bytes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `4194304`

Accessors: `set_max_stylesheet_bytes(value)`, `get_max_stylesheet_bytes()`

**Experimental:** this property may be changed or removed in future versions.

The largest source text of one stylesheet (`<style>`, `<link>`, `@import`, [`stylesheets`](#property-stylesheets), [`add_stylesheet_string`](#method-add-stylesheet-string)). A bigger one is not parsed or used.

<a id="property-max-svg-cache-bytes"></a>
### max_svg_cache_bytes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `33554432`

Accessors: `set_max_svg_cache_bytes(value)`, `get_max_svg_cache_bytes()`

**Experimental:** this property may be changed or removed in future versions.

How many bytes of rasterized SVG the page may keep for reuse (width x height x 4 per picture; one cache is shared by all views). The least recently used go first when it is full, and a picture the page still draws is not freed by that.

<a id="property-min-font-size"></a>
### min_font_size: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_min_font_size(value)`, `get_min_font_size()`

**Experimental:** this property may be changed or removed in future versions.

A computed font size under this many pixels is raised to it (0 is off). The larger of this and the project setting `html_ui/accessibility/min_font_size` applies.

<a id="property-model"></a>
### model: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)

Accessors: `set_model(value)`, `get_model()`

The data the page's `bind:*` attributes read: an [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) (a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) or any script object), a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) or an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). A bare name in a binding expression is a property of it (`bind:text="player.name"`); methods can be called (`bind:text="player.describe()"`). Elements inside a component read the component's script object instead, and an element's [`HtmlElement.model`](HTML-CSS-UI-Class-HtmlElement#property-model) takes over for its descendants. The bindings are read again when the model is set; after that, announce changes with [`notify_changed`](#method-notify-changed). See "Data binding" in the HTML UI documentation for the attributes.

<a id="property-mouse-passthrough-empty"></a>
### mouse_passthrough_empty: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_mouse_passthrough_empty(value)`, `get_mouse_passthrough_empty()`

When `true`, points over nothing but a transparent root or body let the mouse through to what is under the view (for HUDs).

<a id="property-msdf-min-size"></a>
### msdf_min_size: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `64.0`

Accessors: `set_msdf_min_size(value)`, `get_msdf_min_size()`

**Experimental:** this property may be changed or removed in future versions.

With [`text_rendering`](#property-text-rendering) set to [`TEXT_RENDERING_AUTO`](#constant-text-rendering-auto), text whose size on screen (its `font-size` times the scale of the transforms above it) is at least this many pixels is drawn from MSDF glyphs. The project setting `html_ui/text/msdf_min_size` gives the default.

<a id="property-paper-white"></a>
### paper_white: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_paper_white(value)`, `get_paper_white()`

**Experimental:** this property may be changed or removed in future versions.

The luminance in nits the page's white is shown at on an HDR display. `0` uses the project setting `html_ui/hdr/paper_white_nits`, and when that is `0` too the page's white is the window's reference white, which is what an SDR page's white is. The page is scaled by [`paper_white`](#property-paper-white) over the window's reference luminance ([`get_hdr_multiplier`](#method-get-hdr-multiplier)), so a bright HUD can stand out in a dim game, or a menu can be kept at a comfortable level. It does nothing on an SDR display. Controls hosted in the page's `<godot-slot>` elements are Godot's own and are not scaled. For a page on a 3D surface see [`HtmlView3D.paper_white`](HTML-CSS-UI-Class-HtmlView3D#property-paper-white).

<a id="property-picture-in-picture-enabled"></a>
### picture_in_picture_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_picture_in_picture_enabled(value)`, `is_picture_in_picture_enabled()`

**Experimental:** this property may be changed or removed in future versions.

Whether the overflow menu of a `<video controls>` has *Picture-in-picture*, as `document.pictureInPictureEnabled` is in a browser. Off, because a view has no second window to put the picture in, and Chrome leaves the entry out where it cannot do it too. Turn it on when the game provides its own picture-in-picture: choosing the entry sends an `enterpictureinpicture` event to the video (it bubbles, and also reaches [`html_event`](#signal-html-event)), and the game does the rest. A video with `disablepictureinpicture` never shows it.

<a id="property-reduced-motion"></a>
### reduced_motion: [MotionPreference](HTML-CSS-UI-Class-HtmlView#enum-motionpreference) = `0`

Accessors: `set_reduced_motion(value)`, `get_reduced_motion()`

What `prefers-reduced-motion` answers. [`MOTION_AUTO`](#constant-motion-auto) asks the project setting `html_ui/accessibility/reduced_motion`, then the operating system. The page decides what to do about it with `@media (prefers-reduced-motion: reduce)`; transitions and animations are not stopped for it.

<a id="property-reduced-sound"></a>
### reduced_sound: [SoundPreference](HTML-CSS-UI-Class-HtmlView#enum-soundpreference) = `0`

Accessors: `set_reduced_sound(value)`, `get_reduced_sound()`

**Experimental:** this property may be changed or removed in future versions.

With [`SOUNDS_REDUCED`](#constant-sounds-reduced) the cues that come with every move of the pointer, the focus or a value (`-godot-sound-hover`, `focus`, `change`, `drag` and `drop`) play nothing and are not announced by [`ui_sound_requested`](#signal-ui-sound-requested); `press`, `open`, `close` and `error`, which answer something the player did, still do. [`SOUNDS_AUTO`](#constant-sounds-auto) asks the project setting `html_ui/accessibility/reduced_sound` (the operating system has no such preference to ask). [`play_ui_sound`](#method-play-ui-sound) is the game's own call and is not reduced.

Style sheets can read it as the media feature `(-godot-prefers-reduced-sound: reduce)` (`no-preference` otherwise). No browser or CSS specification has a sound preference, so this one carries the vendor prefix; a page that asks for `prefers-reduced-sound` gets nothing.

<a id="property-report-text-overflow"></a>
### report_text_overflow: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_report_text_overflow(value)`, `get_report_text_overflow()`

**Experimental:** this property may be changed or removed in future versions.

When `true`, every box whose text does not fit (see [`find_text_overflows`](#method-find-text-overflows)) gets a red outline, and a warning lists them when the set changes. For checking a layout against pseudolocalized or long translations.

<a id="property-sandbox"></a>
### sandbox: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_sandbox(value)`, `get_sandbox()`

**Experimental:** this property may be changed or removed in future versions.

For pages the game did not write (mods, downloads). Set [`allowed_roots`](#property-allowed-roots) to the mod's own folder.

**Files.** The page may read only inside [`allowed_roots`](#property-allowed-roots): a relative path with no document to be relative to is refused, and `-godot-stylebox`, `-godot-material` and `shader()`, which load any resource of the class (shader code included), are off. A file it names (`<img>`, `url()`, `<link>`, `@import`, `<iframe>`, `<video>`, sounds, `@font-face`) is read as plain bytes and decoded, never loaded as a Godot resource (a `.tres` or `.tscn` can carry a script that runs when it loads), and only of the types in [`sandbox_file_types`](#property-sandbox-file-types) (by default images `png jpg jpeg webp bmp svg`, fonts `ttf otf woff woff2`, sounds `wav ogg mp3`, video `ogv`, style sheets `css`, documents `html htm`). A `uid://` path, and a file that is only an import (`.import`, `.remap`, imported `.ctex` or `.fontdata`), is not followed: ship the source files of a mod, in `user://` or a folder next to the game.

**Calls.** A handler (`on:click="..."`) or binding (`{{ }}`, `bind:*`) of a sandboxed page cannot name an autoload or an engine singleton (`OS`, `Input`, `Engine`), cannot reach the game's scene with `%Name`, and may call only methods that its own view, component or model *script* defines (the engine's own methods of those objects, such as `call()`, `set()`, `queue_free()` or `get_tree()`, are not the page's), the methods of its own [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) and [HtmlElement](HTML-CSS-UI-Class-HtmlElement) objects, and the methods of plain values (`name.to_upper()`, `items.size()`). It cannot call a method of any other object (give the page a method on its model that does what it needs, or list an autoload's method in [`sandbox_allowed_calls`](#property-sandbox-allowed-calls)), and it cannot pass a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) or [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) to a call. The page can still read properties and the members of its model.

A call or file that is refused is reported once in the view's console (the Console panel of the DevTools) naming what was blocked and why, and the page carries on without it.

<a id="property-sandbox-allowed-calls"></a>
### sandbox_allowed_calls: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = `PackedStringArray()`

Accessors: `set_sandbox_allowed_calls(value)`, `get_sandbox_allowed_calls()`

**Experimental:** this property may be changed or removed in future versions.

The extra calls a [`sandbox`](#property-sandbox)ed page may make, empty by default. Each entry names an autoload or an engine singleton, as the page would write it: `"GameState"` lets the page call every method of that object, and `"GameState.add_coins"` lets it call that one method. A handler or binding such as `on:click="GameState.add_coins(5)"` then runs; any other call stays refused, with the console message. A name that is not an autoload or singleton at that moment (an autoload outside the running game, a node of the same name elsewhere) lists nothing.

Listing an object also lets the page name it and read its properties. Only the listed object is trusted: an object one of its methods returns is not, a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) or [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) is still never accepted as an argument, and `%Name` still reaches nothing. Prefer a method that does exactly one thing (`"GameState.add_coins"`) over a whole object, and never list `OS`, `Engine` or `Input` for a page you did not write. The default is the project setting `html_ui/security/sandbox_allowed_calls`. It has no effect while [`sandbox`](#property-sandbox) is off. A frame made by an `<iframe sandbox>` in a page that is not itself sandboxed does not inherit it.

<a id="property-sandbox-file-types"></a>
### sandbox_file_types: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = `PackedStringArray("png", "jpg", "jpeg", "webp", "bmp", "svg", "ttf", "otf", "woff", "woff2", "wav", "ogg", "mp3", "ogv", "css", "html", "htm")`

Accessors: `set_sandbox_file_types(value)`, `get_sandbox_file_types()`

**Experimental:** this property may be changed or removed in future versions.

The file extensions a [`sandbox`](#property-sandbox)ed page may load, in lower case without the dot (a `"*.png"` or `".PNG"` is read as `"png"`). The default is the plain file types: images, fonts, sounds, video, style sheets and documents. Remove an entry to narrow it (without `"css"` a mod cannot bring its own style sheet) or add one to widen it (add `"tga"` and the page can load a Targa image). A file of a listed type is still only read as bytes and decoded, never loaded as a Godot resource, so listing `"tres"` does not make a `.tres` run its script; it only lets the page name it, and nothing can decode it. A `uid://` path is refused whatever the list says. The default is the project setting `html_ui/security/sandbox_file_types`. It has no effect while [`sandbox`](#property-sandbox) is off.

<a id="property-script-handlers-enabled"></a>
### script_handlers_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_script_handlers_enabled(value)`, `get_script_handlers_enabled()`

When `false`, `on:<type>="method"` attributes do nothing: no method is looked up and no warning is printed. The HTML UI editor turns this off in its preview, where clicking selects an element instead. Listeners added with `add_event_listener` still run.

<a id="property-scrollbar-style"></a>
### scrollbar_style: [ScrollbarStyle](HTML-CSS-UI-Class-HtmlView#enum-scrollbarstyle) = `0`

Accessors: `set_scrollbar_style(value)`, `get_scrollbar_style()`

**Experimental:** this property may be changed or removed in future versions.

Whether scrollbars take room beside the content ([`SCROLLBAR_STYLE_CLASSIC`](#constant-scrollbar-style-classic): a track and a thumb, 15 px wide, 10 px with `scrollbar-width: thin`) or float over it ([`SCROLLBAR_STYLE_OVERLAY`](#constant-scrollbar-style-overlay): a slim thumb, nothing else). [`SCROLLBAR_STYLE_AUTO`](#constant-scrollbar-style-auto) follows the project setting `html_ui/scrollbars/style`, overlay by default. A scrollbar styled with `::-webkit-scrollbar` takes room either way, and so does `scrollbar-gutter: stable` where bars are classic. Changing it lays the page out again.

<a id="property-sound-bus"></a>
### sound_bus: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) = `&""`

Accessors: `set_sound_bus(value)`, `get_sound_bus()`

**Experimental:** this property may be changed or removed in future versions.

The audio bus this view plays its UI sounds on, when the project has one of that name. Empty uses the theme's bus, then the project setting `html_ui/audio/bus` (default `"UI"`), then `Master`; see [`get_ui_sound_bus`](#method-get-ui-sound-bus).

<a id="property-sound-theme"></a>
### sound_theme: [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme)

Accessors: `set_sound_theme(value)`, `get_sound_theme()`

**Experimental:** this property may be changed or removed in future versions.

The [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme) that names the sounds `-godot-sound-*` asks for. Without one the project's default (the setting `html_ui/audio/sound_theme`) is used; a name found in neither plays nothing. A `url()` needs no theme.

<a id="property-sounds-enabled"></a>
### sounds_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_sounds_enabled(value)`, `get_sounds_enabled()`

**Experimental:** this property may be changed or removed in future versions.

When `false`, the `-godot-sound-*` properties play nothing in this view; [`ui_sound_requested`](#signal-ui-sound-requested) is still emitted, so a game can route the sounds to its own audio.

<a id="property-stick-scroll-enabled"></a>
### stick_scroll_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_stick_scroll_enabled(value)`, `get_stick_scroll_enabled()`

**Experimental:** this property may be changed or removed in future versions.

When `true`, the right stick (the `html_ui_scroll_*` actions) scrolls the scroll container the focused element is in, or the document: the speed grows with the square of how far the stick is pushed, past the actions' own dead zone.

<a id="property-stick-scroll-speed"></a>
### stick_scroll_speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `900.0`

Accessors: `set_stick_scroll_speed(value)`, `get_stick_scroll_speed()`

**Experimental:** this property may be changed or removed in future versions.

Pixels per second at full deflection for [`stick_scroll_enabled`](#property-stick-scroll-enabled).

<a id="property-stylesheets"></a>
### stylesheets: [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)[] = `[]`

Accessors: `set_stylesheets(value)`, `get_stylesheets()`

Extra [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)s, applied before the document's own.

<a id="property-text-rendering"></a>
### text_rendering: [TextRendering](HTML-CSS-UI-Class-HtmlView#enum-textrendering) = `0`

Accessors: `set_text_rendering(value)`, `get_text_rendering()`

**Experimental:** this property may be changed or removed in future versions.

Which glyphs draw the text. Bitmap glyphs come from the text server's atlas at the size they are drawn: hinted and sharp at 1x, but blurry when a `transform` scales them and a new atlas size for every size a `font-size` animation passes through. MSDF glyphs (multichannel signed distance field) stay sharp at any scale from one small atlas entry per glyph, but small text is not as crisp as hinted bitmap. Layout is the same in every mode. The CSS property `-godot-text-rendering` overrides this per element. The project setting `html_ui/text/rendering` gives the default. Needs a text server with MSDF support (the advanced one has it); without it the text is always bitmap.

**Texture filter.** The page samples every glyph, picture and gradient it draws with the view's effective `CanvasItem.texture_filter`: its own, else the one it inherits from the controls above it, else the project's default (`rendering/textures/canvas_textures/default_texture_filter`); only images with `image-rendering: pixelated` stay nearest. A pixel art project that defaults to Nearest therefore draws big (MSDF) text as a staircase: set `CanvasItem.texture_filter` to Linear on the view that has text. Text that a typewriter or glyph effect animates is drawn from bitmap glyphs, unless it is MSDF text. If a font shows stray marks around big letters, `-godot-text-rendering: bitmap` on that text draws it from bitmaps instead.

<a id="property-text-scale"></a>
### text_scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `1.0`

Accessors: `set_text_scale(value)`, `get_text_scale()`

**Experimental:** this property may be changed or removed in future versions.

Scales text page-wide, and the page reflows. Every font size the page sets in `px` (or any absolute unit), the keyword sizes such as `large` and the initial `medium` of the root are multiplied by it; sizes in `em`, `rem` and `%` follow their parents, and lengths in `em` elsewhere (padding, widths) grow with the text. It is multiplied with the project setting `html_ui/accessibility/text_scale`. Clamped to 0.25 to 4.

<a id="property-theme-variant"></a>
### theme_variant: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `set_theme_variant(value)`, `get_theme_variant()`

The theme variant this page is in. Empty takes the variant of the nearest [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html) up the tree that names one (`Theme.stylesheet_variant`, so a subtree of Controls and pages can be in another variant), and then the project's (`ThemeDB.theme_variant`). A name is the `data-theme` of the page's root element, so its `[data-theme="name"]` rules apply, and the words `dark`, `light`, `high-contrast` and `low-contrast` in it answer `prefers-color-scheme` and `prefers-contrast` unless [`color_scheme`](#property-color-scheme) or [`contrast`](#property-contrast) say otherwise.

<a id="property-title-tooltips"></a>
### title_tooltips: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_title_tooltips(value)`, `get_title_tooltips()`

Whether an element with a `title` attribute shows it as a tooltip when the pointer rests on it for [`tooltip_delay`](#property-tooltip-delay) seconds. The tooltip is an internal element of the root in the top layer, `::-godot-tooltip` in a style sheet, anchored to the element (above it, flipping below or to the side when it does not fit) with a tail that points at it. Its default look reads the custom properties `--godot-tooltip-fill`, `--godot-tooltip-line`, `--godot-tooltip-ink` and `--godot-tooltip-radius` (set them on `:root`), and a page can restyle the box and its `::after` tail outright; `data-side` on it is `top`, `bottom`, `left` or `right`, the side of the element it ended up on. The nearest ancestor with a `title` decides, and an empty one cancels it. A press, a key or the wheel dismisses the tooltip until the pointer moves to another element. The title is translated like any attribute.

<a id="property-tooltip-delay"></a>
### tooltip_delay: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.5`

Accessors: `set_tooltip_delay(value)`, `get_tooltip_delay()`

Seconds the pointer rests on an element with a `title` before its tooltip shows. See [`title_tooltips`](#property-title-tooltips).

<a id="property-touch-text-selection"></a>
### touch_text_selection: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_touch_text_selection(value)`, `get_touch_text_selection()`

If `true`, a long press on page text selects the word under the finger, as a phone browser does. Two handles at the ends of the selection drag it (by character inside the first word, then word by word), the view scrolls when a handle is held near the edge of the container the text is in, and a small bar near the selection offers **Copy** (to the clipboard) and **Select All**. A tap elsewhere clears the selection. The finger that made the selection goes on extending it until it lifts.

The page sees the long press as `-godot-long-press` first and may cancel it, which leaves it its long press and selects nothing. When the text is selected there is no `contextmenu` and no click, the pointer is cancelled (`pointercancel`), and the touches on the handles and the bar never reach the page at all. Text in fields (which select their own), buttons, links, draggable elements and `user-select: none` is not selected by a long press, and keeps its long press. Selected text is painted with the `::selection` background of its element, or a translucent blue.

The default is the project setting `ProjectSettings.html_ui/gestures/touch_text_selection`.

<a id="property-typewriter-accept"></a>
### typewriter_accept: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_typewriter_accept(value)`, `get_typewriter_accept()`

**Experimental:** this property may be changed or removed in future versions.

When `true`, the accept action answers a typewriter that is still typing: `ui_accept` (Enter, Space, a pad's bottom face button), or `ui_html_typewriter_accept` when the project defines that action, does what [`advance_typewriters`](#method-advance-typewriters) does, and nothing else gets the press (the focused button is not also pressed). Once nothing is typing, accept is the page's again. A page that handles the `action` event itself and stops or cancels it keeps the press. Set `false` to call [`advance_typewriters`](#method-advance-typewriters) from your own input handling instead.

<a id="property-update-budget-ms"></a>
### update_budget_ms: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `1000`

Accessors: `set_update_budget_ms(value)`, `get_update_budget_ms()`

**Experimental:** this property may be changed or removed in future versions.

How long one update (style, layout, display list) may take, in milliseconds. When it runs over, the update stops, one warning is printed, the page stays on screen as it was last drawn (it is not interactive) and nothing runs again until the document, a stylesheet or the size changes. `0` is no limit.

<a id="property-user-agent-stylesheet"></a>
### user_agent_stylesheet: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_user_agent_stylesheet(value)`, `get_user_agent_stylesheet()`

Whether the browser-like default style sheet is used.

<a id="property-virtual-cursor-enabled"></a>
### virtual_cursor_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_virtual_cursor_enabled(value)`, `get_virtual_cursor_enabled()`

**Experimental:** this property may be changed or removed in future versions.

When `true`, the left stick (the `html_ui_cursor_*` actions) moves a cursor over the page while a gamepad is the device in use. The bottom face button and `ui_accept` press where it is; it moves slower over elements that take focus and settles on their center when the stick rests. The cursor is an element, `<godot-virtual-cursor>`, that the view adds to the document element: style it with `::-godot-virtual-cursor` (the pseudo-element alone, as the whole selector's subject, for example `::-godot-virtual-cursor { width: 24px; background-color: orange }`). The view moves it with an inline `transform`, so leave that property alone.

<a id="property-virtual-cursor-speed"></a>
### virtual_cursor_speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `700.0`

Accessors: `set_virtual_cursor_speed(value)`, `get_virtual_cursor_speed()`

**Experimental:** this property may be changed or removed in future versions.

Pixels per second at full deflection for [`virtual_cursor_enabled`](#property-virtual-cursor-enabled).

## Method Descriptions

<a id="method-add-stylesheet-string"></a>
### void add_stylesheet_string(css: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Adds the style sheet `css`, given as text, to the page. It applies after the sheets of the page itself, in the order the strings were added. The text is parsed with the limits of this view. Remove all sheets added this way with [`clear_stylesheet_strings`](#method-clear-stylesheet-strings).

<a id="method-advance-typewriters"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) advance_typewriters()

**Experimental:** this method may be changed or removed in future versions.

Answers the player's accept for every typewriter in the view, as [`HtmlElement.typewriter_advance`](HTML-CSS-UI-Class-HtmlElement#method-typewriter-advance) does for one: goes on at a wait, otherwise shows the rest of the text. The view calls it itself for the accept action (see [`typewriter_accept`](#property-typewriter-accept)). A typewriter nested in another one is answered through it: while the nested one is typing it is the one that takes the press, and the outer one goes on afterwards. Returns `true` when one of them did, so a game can use the same press for "next line" when none did.

<a id="method-announce"></a>
### void announce(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), assertive: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Has a screen reader say `text` (a score change, "Checkpoint reached"), whatever has focus. It is also emitted as [`accessibility_announced`](#signal-accessibility-announced) so a game can show it as a caption. It is made a live element of its own under the view's, which the screen reader hears when it appears (and which is removed again a moment later), so the same text twice is said twice; on AT-SPI the politeness reaches the screen reader as the event's detail. The flag is also passed on to the signal.

<a id="method-audit-accessibility"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) audit_accessibility()

**Experimental:** this method may be changed or removed in future versions.

Looks for accessibility problems that a tool can find and returns them as an array of dictionaries, each with `type`, `severity` (`"error"` or `"warning"`), `message`, `selector` (such as `button#apply.secondary`), `element` (an [HtmlElement](HTML-CSS-UI-Class-HtmlElement)), `rect` and, for measured findings, `measured` and `required`. The types are:

- `target-size`: an interactive target under 24 x 24 px (WCAG 2.2 success criterion 2.5.8), unless it passes the spacing exception: a 24 px circle centered on its box meets no other target and no other undersized target's circle. Links inside a sentence are exempt, and a control that its `label` also activates counts as big as the two together, and the target is what a pointer hits, so an `::after` or a child that reaches past the box adds to it (unless something clips it, it ignores the pointer or it is hidden).
- `target-size-comfortable` (a warning): a target under 44 x 44 px, the size consoles and touch guidelines ask for.
- `contrast`: text under the WCAG AA contrast ratio (4.5:1, or 3:1 for text of 24 px, or 18.66 px and bold) against its computed background. The background is the nearest opaque `background-color` behind it (white when the page sets none); text on a background image or gradient cannot be measured and is skipped; disabled controls are exempt.
- `image-alt`: an `img` without `alt` (use `alt=""` for a decorative one), or a `role="img"` without a name.
- `button-name` and `control-name`: a button, link, menu item or tab, or a form control, whose accessible name is empty.
- `gamepad-unreachable`: an element that has a click handler or a role that implies one but cannot take focus, and a focusable element that no other focusable element reaches with a direction press, or that has no size.

The page is brought up to date first. The editor's UI main screen lists the same findings under its Accessibility tab.

<a id="method-cancel-drag"></a>
### void cancel_drag()

**Experimental:** this method may be changed or removed in future versions.

Gives up the drag in progress: `dragleave` on the target, `dragend` with a [`HtmlDataTransfer.drop_effect`](HTML-CSS-UI-Class-HtmlDataTransfer#property-drop-effect) of `none`. The Escape key (`ui_cancel`) does the same.

<a id="method-clear-fallback-fonts"></a>
### void clear_fallback_fonts() static

**Experimental:** this method may be changed or removed in future versions.

Forgets every list set by [`set_fallback_fonts`](#method-set-fallback-fonts) and by the project settings, and the face set by [`set_emoji_font`](#method-set-emoji-font) (the face built in with `html_ui_emoji_font=yes`, when the engine has one, comes back).

<a id="method-clear-find"></a>
### void clear_find()

**Experimental:** this method may be changed or removed in future versions.

Ends the search: the highlights go away and [`find_changed`](#signal-find-changed) says there is no match.

<a id="method-clear-highlight"></a>
### void clear_highlight()

**Experimental:** this method may be changed or removed in future versions.

Takes the highlight (and the lighter hover highlight) away.

<a id="method-clear-hyphenation-dictionaries"></a>
### void clear_hyphenation_dictionaries() static

**Experimental:** this method may be changed or removed in future versions.

Forgets every dictionary registered with [`set_hyphenation_dictionary`](#method-set-hyphenation-dictionary) and read from the project setting; the built-in English ones stay.

<a id="method-clear-selection"></a>
### void clear_selection()

Ends a text selection made by touch (see [`touch_text_selection`](#property-touch-text-selection)): the highlight, the handles and the copy bar go. Does nothing when no text is selected.

<a id="method-clear-stylesheet-strings"></a>
### void clear_stylesheet_strings()

Removes every style sheet added with [`add_stylesheet_string`](#method-add-stylesheet-string).

<a id="method-compute-hdr-multiplier"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) compute_hdr_multiplier(paper_white_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), reference_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), hdr_output: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static

**Experimental:** this method may be changed or removed in future versions.

The factor a page is scaled by for a paper white and a window reference luminance: `paper_white_nits` over `reference_nits` while `hdr_output` is `true`, and exactly `1.0` otherwise (an SDR window, no reference, or no paper white asked for by the view or by the project setting `html_ui/hdr/paper_white_nits`). Clamped to 32.

<a id="method-create-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) create_element(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Creates a detached element with the tag `tag` (for example `"div"`, or a component's hyphenated tag), which has no parent and is not in the page until [`HtmlElement.append_child`](HTML-CSS-UI-Class-HtmlElement#method-append-child) or [`HtmlElement.insert_before`](HTML-CSS-UI-Class-HtmlElement#method-insert-before) puts it there. An empty `tag` prints the error "An element needs a tag name." and returns `null`. A component's template is expanded when the element joins the page, so set its attributes first.

<a id="method-dump-layout"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) dump_layout()

**Experimental:** this method may be changed or removed in future versions.

The laid-out boxes as `{viewport, boxes}`, for tests and tools.

<a id="method-edit-sheet-source"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) edit_sheet_source(sheet_index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Replaces the whole text of the style sheet at `sheet_index` (an index into the sheets in cascade order, see [`get_sheet_list`](#method-get-sheet-list)) with `text` and applies it to the page. For a `<style>` element, the text of the element is replaced. For a style sheet loaded from a file, the new text is kept while the view rebuilds its sheets, and the file itself is not written. Returns an empty string on success, or a message saying why nothing was changed, for example if the index is out of range or the sheet is not one this view owns.

<a id="method-ensure-input-actions"></a>
### void ensure_input_actions() static

**Experimental:** this method may be changed or removed in future versions.

Adds the `html_ui_scroll_left/right/up/down` (right stick) and `html_ui_cursor_left/right/up/down` (left stick) actions to the [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) when it lacks them. A view does it when it enters the tree. They are ordinary actions: rebind them, or change their dead zone, in the project's Input Map.

<a id="method-find-next"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) find_next()

**Experimental:** this method may be changed or removed in future versions.

Makes the next match of the last [`find_text`](#method-find-text) the current one, wrapping from the last to the first, and returns its index. Returns `-1` when there is no search or no match.

<a id="method-find-previous"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) find_previous()

**Experimental:** this method may be changed or removed in future versions.

Makes the previous match of the last [`find_text`](#method-find-text) the current one, wrapping from the first to the last, and returns its index. Returns `-1` when there is no search or no match.

<a id="method-find-text"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) find_text(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), case_sensitive: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Finds `text` in what the page shows, as a browser's find in page does, highlights every match (yellow, the current one orange, the text stays black) and goes to the first. Returns the number of matches. A match can run across inline elements (`bo<b>ld</b>` has "bold" in it) but not past a block, a `<br>` or an inline-block. Matching ignores case unless `case_sensitive` is `true`. Text under `display: none`, `visibility: hidden` or `content-visibility: hidden`, scripts, styles and the values of form controls are not searched. Text that is hidden but findable is: it is inside a closed `<details>`, under `hidden="until-found"`, or skipped by `content-visibility: auto`. When such a match becomes the current one the page reveals it as for [`scroll_to_fragment`](#method-scroll-to-fragment): every `hidden="until-found"` element around it gets a `beforematch` event and loses the attribute, the closed `<details>` around it open. The view then scrolls so the match is in the middle of it, unless it is in view already. The matches are looked for again after every layout. An empty `text` is [`clear_find`](#method-clear-find).

<a id="method-find-text-overflows"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) find_text_overflows() const

**Experimental:** this method may be changed or removed in future versions.

Returns the boxes whose text does not fit: each entry is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with `element` ([HtmlElement](HTML-CSS-UI-Class-HtmlElement)), `rect` ([Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), its border box in the view), `overflow` ([Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), how far the text goes past the right and bottom edges of the padding box) and `ellipsis` ([bool], the text is cut by `text-overflow: ellipsis`). A box is the limit of its text when it clips (`overflow` other than `visible`) or has a `width` or `height` of its own. Use it with pseudolocalization (project settings `internationalization/pseudolocalization`, with an expansion ratio) to find the layouts a longer translation breaks.

<a id="method-focus-next-element"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) focus_next_element(backward: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Moves focus along the tab order. Returns `false` past either end.

<a id="method-format-currency"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_currency(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), currency: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "symbol", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

**Experimental:** this method may be changed or removed in future versions.

Writes an amount of money the way `Intl.NumberFormat` does with `style: "currency"`. `currency` is an ISO 4217 code (`"USD"`, `"EUR"`, `"JPY"` ...). `style` is `"symbol"` (`$1,234.50`, `1.234,50 €`, `R$ 1.234,50`; the local symbol where the locale's own currency is meant, so `$` for Canadian dollars in `en_CA` and `CA$` elsewhere), `"narrow"` (`$` for every dollar), `"code"` (`USD 1,234.50`), `"name"` (`1,234.50 US dollars`; English names in every locale) or `"accounting"` (negative amounts in parentheses in English, Japanese, Chinese, Korean, Hindi and Thai). The number of decimals is the currency's (none for yen and won, three for the Kuwaiti dinar), the digits and separators are the locale's, and the symbol goes where the locale puts it. A currency this build has no data for is written as its code. Binding expressions can call it, as `format_currency(price, "EUR")`.

<a id="method-format-date"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_date(unix_time: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "medium", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

**Experimental:** this method may be changed or removed in future versions.

Writes a time stamp in the local time zone. `style` is `"short"` (`12/12/2026`, `12.12.2026`, `2026/12/12`), `"medium"` (`12 Dec 2026`), `"long"`, `"iso"`, `"time"` or `"datetime"`. Month names, `AM` and `PM` are looked up in the translation catalog (message contexts `month` and `time`), so a project translates them like any other text. In a binding, call it as `format_date(stamp, "long")`.

<a id="method-format-number"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_number(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

**Experimental:** this method may be changed or removed in future versions.

Writes `value` with the group and decimal separators and the digits of `locale` (the project's locale when empty): `1,234.5`, `1.234,5`, `12,34,567` in India, Arabic-Indic digits for `ar`. `decimals` `-1` keeps the value's own decimals. Binding expressions can call it, as `format_number(score)`, and are evaluated again when the locale changes.

<a id="method-format-percent"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_percent(fraction: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

**Experimental:** this method may be changed or removed in future versions.

Writes `fraction * 100` and a percent sign the way `locale` does (`26%`, `26 %` in German and French).

<a id="method-format-relative-time"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_relative_time(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), unit: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "long", numeric: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "always", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

**Experimental:** this method may be changed or removed in future versions.

Writes a distance in time the way `Intl.RelativeTimeFormat` does: `format_relative_time(-3, "day")` is `3 days ago`, `format_relative_time(2, "hour")` is `in 2 hours`. A negative `value` is in the past. `unit` is `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter` or `year` (plural spellings too). `style` is `"long"`, `"short"` (`in 3 hr.`) or `"narrow"` (`in 3h`); a language with no short or narrow names writes its long ones. `numeric` `"auto"` writes `yesterday`, `tomorrow`, `next year`, `now` ... where the language has a word for it. English, German, French, Spanish, Italian, Portuguese, Dutch, Russian, Japanese, Chinese and Korean have their own words; any other locale writes English with its own digits. Binding expressions can call it.

<a id="method-get-accessibility-tree"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_accessibility_tree()

**Experimental:** this method may be changed or removed in future versions.

The accessibility tree as nested dictionaries, for tests and tools: `role` (the ARIA role name, `"document"` at the root, `"text"` for static text), `name`, `description`, `value`, `level`, `checked`, `expanded`, `selected`, `focusable`, `disabled`, `live`, `bounds` and `children`. It is built on demand, so it works with no screen reader running.

<a id="method-get-accessibility-tree-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_accessibility_tree_text()

**Experimental:** this method may be changed or removed in future versions.

The accessibility tree as indented text, one node per line (`heading "Settings" [level=1]`), for logs and reports.

<a id="method-get-animations"></a>
### [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation)[] get_animations()

Every animation that is running or filling in the document, CSS animations and transitions included (Web Animations `document.getAnimations()`), in document order.

<a id="method-get-binding-stats"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_binding_stats() const

**Experimental:** this method may be changed or removed in future versions.

Counters of the data bindings, for tests and profiling: `bindings` (alive now), `evaluations`, `key_evaluations`, `dom_writes` (results that differed from the last one), `rows_created`, `rows_removed`, `rows_moved`, `write_backs` (form values written into the model), `errors` and `flushes`. Four count what a change costs: `candidates` (bindings a notification looked at), `dep_tests` (dependencies compared against a changed path), `parses` (expressions parsed: bindings that read the same text share one) and `reconcile_hashes` (list keys hashed while a list was matched with its rows). They only count up.

<a id="method-get-body"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_body()

Returns the `<body>` element of the page, or `null` if the page has none.

<a id="method-get-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_computed_style(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns the computed value of the CSS property `property` for `element` as text, such as `"16px"` or `"rgb(255, 0, 0)"`. Applies pending changes to the page first. Width, height, margins, paddings, and the offsets of a positioned element are returned as the values used by the layout when the element has a box. Prints an error and returns an empty string if `element` is not valid.

<a id="method-get-computed-styles"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_computed_styles(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Returns the computed values of every supported CSS property of `element`, as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) from property name to value text. Properties that have no value text are left out. Applies pending changes to the page first. Prints an error and returns an empty dictionary if `element` is not valid.

<a id="method-get-css-warnings"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_css_warnings()

**Experimental:** this method may be changed or removed in future versions.

Everything in the page's stylesheets and `style` attributes that the engine ignores, one dictionary each: `file` (the .css file, or the document for a `<style>` element or a style attribute), `line` and `column` (1-based), `kind` (`"unknown_property"`, `"invalid_value"`, `"invalid_selector"`, `"unsupported_at_rule"`, `"unknown_media_feature"` (a `@media` condition the engine cannot evaluate, so it is never true) or `"syntax"`), `message`, `property`, `value`, `selector` and `severity`. The cascade drops exactly these declarations, so a property that is not listed has an effect.

<a id="method-get-debug-draw"></a>
### [DebugDraw](HTML-CSS-UI-Class-HtmlView#enum-debugdraw) get_debug_draw() const

**Experimental:** this method may be changed or removed in future versions.

Returns the current debug drawing mode. See [`set_debug_draw`](#method-set-debug-draw).

<a id="method-get-default-computed-properties"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_default_computed_properties(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Returns the names of the CSS properties of `element` whose computed value is the initial value, which a tool such as the Computed pane can hide. Applies pending changes to the page first. Prints an error and returns an empty array if `element` is not valid.

<a id="method-get-document-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_document_element()

Returns the root element of the page, normally `<html>`, or `null` if the page has none.

<a id="method-get-element-at"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element_at(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

The element a click at `point` (in the view's own coordinates) would reach, or `null`.

<a id="method-get-element-at-point"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element_at_point(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

**Experimental:** this method may be changed or removed in future versions.

The element under `point` (in the view's own coordinates, scroll applied), as `document.elementFromPoint()` answers, or `null` over nothing.

<a id="method-get-element-by-id"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element_by_id(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns the first element with the `id` attribute `id`, or `null` if there is none.

<a id="method-get-env-variable"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_env_variable(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns what [`set_env_variable`](#method-set-env-variable) set for `name`, or an empty string.

<a id="method-get-find-current-index"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_find_current_index() const

**Experimental:** this method may be changed or removed in future versions.

The index of the current match, or `-1` when there is none.

<a id="method-get-find-match-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_find_match_count() const

**Experimental:** this method may be changed or removed in future versions.

The number of matches of the current search.

<a id="method-get-find-match-rects"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html)[] get_find_match_rects(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

**Experimental:** this method may be changed or removed in future versions.

The rectangles of a match in the view's coordinates as drawn, one for each line it is on. Empty for an index out of range and for a match whose text has no layout yet (a match is laid out when it becomes the current one).

<a id="method-get-focused-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_focused_element()

Returns the element that has focus in the page, or `null` if none has.

<a id="method-get-forced-state"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_forced_state() const

**Experimental:** this method may be changed or removed in future versions.

What [`set_forced_state`](#method-set-forced-state) holds, as `{hover, active, focus, node}` (`node` is -1 when nothing is held).

<a id="method-get-gamepad-family"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_gamepad_family() static

**Experimental:** this method may be changed or removed in future versions.

The family of the gamepad used last: `"xbox"`, `"playstation"`, `"switch"` or `"generic"`, from the pad's name and SDL GUID.

<a id="method-get-hdr-multiplier"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_hdr_multiplier() const

**Experimental:** this method may be changed or removed in future versions.

The factor the page is scaled by now. It is [`paper_white`](#property-paper-white) over the window's reference luminance while the window's HDR output is on and this view is drawn in a HDR 2D viewport (`Viewport.use_hdr_2d`), and exactly `1.0` otherwise, so an SDR display, an SDR viewport and a view inside the [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) of an [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) are drawn as they always were.

<a id="method-get-inherited-declarations"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_inherited_declarations(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Returns the declarations `element` inherits from its ancestors, nearest ancestor first, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of dictionaries, one for each ancestor that has any. Each has the keys `tag`, `id`, `classes`, `entries` (the declarations in the format of [`get_matched_declarations`](#method-get-matched-declarations); only properties that inherit are listed, and the declarations of the user agent are left out), `source` (where the ancestor is in its file), and `inline_value` (the text of its `style` attribute). Prints an error and returns an empty array if `element` is not valid.

<a id="method-get-input-device"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_input_device() static

**Experimental:** this method may be changed or removed in future versions.

The device the player used last: `"keyboard"` (keyboard and mouse), `"gamepad"` or `"touch"`. It follows the input events the views see: a key, mouse button, pad button or touch switches at once, a mouse after it has moved a dozen pixels in one burst, a stick or trigger when it is pushed past its threshold from rest (project settings `html_ui/input/device_switch/*`), so a nudge or a drifting stick does not flip it. CSS reads it with `:-godot-device(gamepad)` (also `keyboard`, `mouse`, `touch` and, for the pad in use, `xbox`, `playstation`, `switch` and `generic`), [`input_device_changed`](#signal-input-device-changed) tells scripts, and `<godot-input>` prompts follow it.

<a id="method-get-malloc-memory-usage"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_malloc_memory_usage() static

**Experimental:** this method may be changed or removed in future versions.

Live bytes allocated through the process C heap (`uordblks + hblkhd` from glibc `mallinfo2()`), covering both Godot's allocator and plain `malloc` allocations inside third-party libraries (HarfBuzz, ICU, FreeType, lexbor). Returns `-1` on platforms where `mallinfo2()` is unavailable (including web exports).

<a id="method-get-matched-declarations"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_matched_declarations(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

**Experimental:** this method may be changed or removed in future versions.

The declarations that matched `element`, as dictionaries with `kind` ("link", "style", "inline" or "ua"), `selector`, `sheet_path`, `style_index`, `rule_index`, `property`, `value`, `important`, `overridden`, and where the declaration is: `file`, `line` and `column` (1-based; the document for a `<style>` element or a style attribute), plus `sheet_index` (into the sheets in cascade order, -1 for a style attribute or the user agent) and `declaration_index`, which with `rule_index` name the declaration to edit. A rule that matches but has no declaration (all removed, or all commented out) has one entry of its own with `rule_only` true, an empty `property` and a `declaration_index` of -1; so does a style attribute that holds none.

A declaration the cascade drops (an unknown property, a value that does not parse for it) is listed too, after the working ones, with `invalid` `true` and `invalid_reason` ("Unknown property name." or "Invalid property value."), so a tool can show it struck out with a warning.

<a id="method-get-paint-stats"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_paint_stats() const

**Experimental:** this method may be changed or removed in future versions.

What the canvas painter holds, for profiling: `items` (canvas items alive under the view's own), `created`, `kept` and `freed` (of the last replay: items recorded, matched and left alone, and released), `rows` (rows of the shared data texture in use), `viewports` (the [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html)s of the offscreen viewports that layers drawn into one use: a blend mode, isolation, a 3D transform; `RenderingServer.viewport_set_measure_render_time` on them gives their GPU time), `full` (the last replay recorded everything) and `updates` (how many updates did work so far, so a caller can tell whether [`get_update_timings`](#method-get-update-timings) is from a new one).

<a id="method-get-part-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_part_computed_style(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), part: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

The computed value of `property` for a scrollbar part of a scroll container. `part` is `::-webkit-scrollbar`, `::-webkit-scrollbar-thumb`, `-track`, `-button` or `-corner`, optionally followed by the states `:hover`, `:active`, `:vertical`, `:horizontal`, `:start` and `:end`. An empty string when no rule styles that part.

<a id="method-get-raster-scale"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_raster_scale() const

**Experimental:** this method may be changed or removed in future versions.

Returns the scale set by [`set_raster_scale`](#method-set-raster-scale); 0 when it follows the display.

<a id="method-get-registered-components"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_registered_components() static

The tags of every registered component.

<a id="method-get-scroll-offset"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_scroll_offset() const

Returns how far the page is scrolled, in pixels, as the offset of its top-left corner.

<a id="method-get-selected-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_selected_text()

Returns the page text selected by touch (see [`touch_text_selection`](#property-touch-text-selection)), as the copy action puts it on the clipboard: the text of each block on its own line. Returns an empty string when nothing is selected. The text of fields, buttons and elements with `user-select: none` is never part of it.

<a id="method-get-sheet-list"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_sheet_list() const

Returns the author style sheets of the page in cascade order, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of dictionaries with the keys `sheet_index` (the index [`edit_sheet_source`](#method-edit-sheet-source) takes), `kind` (`"style"` for a `<style>` element, `"link"` for a file), `file`, `style_index` (the number of the `<style>` element, or `-1` for a file), and `text` (the current text of the sheet; left out for a sheet over 256 KiB).

<a id="method-get-theme-variants"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_theme_variants() const

Returns the names of the variants the page's own style sheets have rules for, sorted: the values of `[data-theme="name"]` selectors, and `dark`, `light`, `high-contrast` and `low-contrast` for `@media (prefers-color-scheme)` and `@media (prefers-contrast)`. `ThemeDB.get_theme_variants` lists them for every page on screen and every theme.

<a id="method-get-timeline-time"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_timeline_time() const

The time of the document timeline in milliseconds (the clock of [`HtmlAnimation.start_time`](HTML-CSS-UI-Class-HtmlAnimation#property-start-time)): the seconds the view has animated for, times 1000.

<a id="method-get-ui-sound-bus"></a>
### [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) get_ui_sound_bus() const

**Experimental:** this method may be changed or removed in future versions.

The audio bus the UI sounds play on: [`sound_bus`](#property-sound-bus) if the project has a bus of that name, else the theme's [`HtmlSoundTheme.bus`](HTML-CSS-UI-Class-HtmlSoundTheme#property-bus), else the project setting `html_ui/audio/bus` (default `"UI"`), else `"Master"`. Give the project a bus called UI and its volume is the players' UI volume.

<a id="method-get-ui-sound-stream"></a>
### [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) get_ui_sound_stream(sound: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

The stream a sound name or path plays in this view, or `null` when the theme has no such name, the path is not an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html), or it is outside [`allowed_roots`](#property-allowed-roots) (or refused by [`sandbox`](#property-sandbox)). It is what a `-godot-sound-*` value or [`play_ui_sound`](#method-play-ui-sound) would play.

<a id="method-get-update-stats"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_update_stats() const

**Experimental:** this method may be changed or removed in future versions.

What the last update did, for profiling and the editor's HTML UI debugger tab. The timings of [`get_update_timings`](#method-get-update-timings) (microseconds: `sheets`, `style`, `layout`, `display_list`, `paint`) and `total`, and:

`elements` and `boxes` in the DOM and the layout tree; `canvas_items` the view's painter has made and `recorded_items`, `kept_items` of the last paint (what was recorded again, what was kept); `display_ops` in the display list; `restyled_elements` the style engine computed (or shared) in that update; `laid_out`, `full_layout` and `relaid_boxes` (the block, flex and grid boxes laid out again, all of them after a full layout); `painted`; `incremental_layouts` and `full_layouts` since the view was made; `restyled_elements_total` (the elements the style engine computed, all updates) and `sheet_rebuilds` (how often the page's style sheets were collected again, each of which restyles every element) since the view was made; `soft_region_layouts` and `soft_region_climbs` since the view was made (edits that a box sized by its content held, laid out alone with its size, baselines and widths unchanged; and ones that came out another size and went on to the box above); `chunks_patched` (elements whose transform alone changed, which the last display list build moved in place instead of recording again), `shift_calls_total` and `shift_boxes_total` (the moves layout made to place boxes, and the boxes they visited, since the view was made), `update_serial` (counts updates, so a graph can tell a new one from none) and `frame_draw_calls` (the whole frame's draw calls, all viewports: the rendering server does not count them per view). The computed styles the view holds, counted: `styled_elements` (elements that have one), `style_unique` (distinct style objects the elements point at), `style_instances` (every `ComputedStyle` held: `style_slots` in the style table, `style_table_copies` the style sharing table keeps and `style_animation_bases` animated elements keep) and `style_bytes` (their size). With [`set_debug_draw`](#method-set-debug-draw) set to [`DEBUG_DRAW_OVERDRAW`](#constant-debug-draw-overdraw) it also has `overdraw_max_layers`, `overdraw_average_layers`, `covered_area` and `overdrawn_area` (px squared, at 4 px cell resolution).

<a id="method-get-update-timings"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_update_timings() const

**Experimental:** this method may be changed or removed in future versions.

Where the last update spent its time, in microseconds, as `{sheets, style, layout, display_list, paint}` (stylesheet collection, style, layout, display list, canvas items). A stage that did not run reads 0. For profiling.

<a id="method-get-view-transition"></a>
### [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) get_view_transition() const

The view transition that is running, or `null`.

<a id="method-get-virtual-cursor-position"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_virtual_cursor_position() const

**Experimental:** this method may be changed or removed in future versions.

Where the virtual cursor is, in the view's coordinates.

<a id="method-haptic"></a>
### void haptic(preset: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), device: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1)

**Experimental:** this method may be changed or removed in future versions.

Vibrates the gamepad `device` (the one used last when `-1`) with one of the presets `"tick"`, `"light"`, `"medium"`, `"heavy"` or `"rumble"`, and emits [`haptic_requested`](#signal-haptic-requested). Activating an element whose `-godot-haptic` names a preset calls this when the player is on a gamepad.

<a id="method-highlight-element"></a>
### void highlight_element(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), layer: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1)

**Experimental:** this method may be changed or removed in future versions.

Draws the element's margin, border, padding and content boxes over the page, with a label, as a browser's inspector does. The editor's debugger tab uses it to show the element selected there. `layer` picks one box to draw at full strength and the others nearly gone (`0` margin, `1` border, `2` padding, `3` content), as the debugger tab's box model diagram does while the pointer is on a layer; `-1` draws all four evenly.

<a id="method-is-dragging"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_dragging() const

**Experimental:** this method may be changed or removed in future versions.

Returns `true` while a drag started in or handed to this page is going on.

<a id="method-is-input-device-locked"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_input_device_locked() static

**Experimental:** this method may be changed or removed in future versions.

Returns `true` while the device in use is held by [`set_input_device_locked`](#method-set-input-device-locked).

<a id="method-is-manual-clock"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_manual_clock() const

**Experimental:** this method may be changed or removed in future versions.

Whether [`set_manual_clock`](#method-set-manual-clock) is on.

<a id="method-is-sound-reduced"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_sound_reduced() const

**Experimental:** this method may be changed or removed in future versions.

Whether the reduced-sound preference is on for this view: [`reduced_sound`](#property-reduced-sound), and for [`SOUNDS_AUTO`](#constant-sounds-auto) the project setting `html_ui/accessibility/reduced_sound`.

<a id="method-is-system-fonts-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_system_fonts_enabled() static

**Experimental:** this method may be changed or removed in future versions.

Whether pages use the platform's fonts: the setting is on and the platform has any (always false in a web export).

<a id="method-is-update-suspended"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_update_suspended() const

**Experimental:** this method may be changed or removed in future versions.

`true` while an update that ran over [`update_budget_ms`](#property-update-budget-ms) keeps the page as it was last drawn.

<a id="method-load-html-string"></a>
### void load_html_string(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Loads HTML text. Relative `<link href>` and `url()` values resolve against `base_path` (a `res://` path). A `#fragment` on the end of `base_path` is not part of the path: the view navigates to it (see [`scroll_to_fragment`](#method-scroll-to-fragment)) once the document is laid out.

When the page being left and the page coming both have `@view-transition { navigation: auto }`, the change is a view transition: the old page stays on screen until the new one is laid out, then they animate as with [`start_view_transition`](#method-start-view-transition). [`view_transition_started`](#signal-view-transition-started) gives the transition. Loading the same source again (a reload), and a page change made by hot reload, are not navigations.

A page change dispatches `pageswap` on the document element of the page being left, before it goes (the old state is captured after it, so a handler can give the element that leaves a `view-transition-name`), and `pagereveal` on the page that comes, after its first update. Both are [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent)s that do not bubble; [`HtmlEvent.view_transition`](HTML-CSS-UI-Class-HtmlEvent#property-view-transition) is the transition, or `null` when a page did not opt in. Add listeners on [`get_document_element`](#method-get-document-element) (for `pagereveal`, after this call and before the first update), or connect to [`html_event`](#signal-html-event). The transition's types are those of `@view-transition { navigation: auto; types: slide forwards }` on the page the event is for, and handlers can change them with [`HtmlViewTransition.types`](HTML-CSS-UI-Class-HtmlViewTransition#property-types). The first page loaded gets a `pagereveal` too, without a transition.

<a id="method-move-focus"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) move_focus(direction: [Direction](HTML-CSS-UI-Class-HtmlView#enum-direction))

**Experimental:** this method may be changed or removed in future versions.

Moves focus to the nearest focusable element in a [`Direction`](#enum-direction).

<a id="method-notify-changed"></a>
### void notify_changed(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Tells the data bindings that something in [`model`](#property-model) changed, so they re-read it before the next style pass. `path` names what changed, like `"player.health"` or `"inventory[3].name"`: every binding whose expression reads that path, something under it or something above it (for a list, `"inventory"` alone means its entries were added, removed or reordered) is re-evaluated, and no other. An empty path re-evaluates every binding, including those of component models. A binding whose result did not change writes nothing to the document. Expressions that call a method on the model, or use `self`, are re-evaluated on every call, as they could read anything.

Several calls in one frame cost one pass. Objects that emit `changed` (every [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)) or `property_changed` are watched without any call, and [`bind_poll`](#property-bind-poll) makes the call unnecessary.

<a id="method-notify-list-changed"></a>
### void notify_list_changed(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Like [`notify_changed`](#method-notify-changed), for a list in [`model`](#property-model) whose entries were added, removed or moved and none of them changed in place. The list is matched with its rows again, and what reads the list as a whole (for example `rows.size()` or `rows[0].name`) is re-evaluated, but the bindings inside the rows are left alone. A list of 2,000 rows with one more row costs about one row, where `notify_changed("rows")` asks every binding in every row, because an entry might have changed in place. If an entry did change, call [`notify_changed`](#method-notify-changed) for it (or for the list) as well.

<a id="method-pick-up"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) pick_up(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

**Experimental:** this method may be changed or removed in future versions.

Starts a drag of `element` (or the draggable it is inside, or the first draggable inside it) without a pointer, the way the keyboard and gamepad do it: `dragstart` fires, and then the focus navigation actions (`ui_up`, `ui_down`, `ui_left`, `ui_right`) move between the elements that accept the drag (only those whose `dragover` is canceled can be reached), [`put_down`](#method-put-down) or `ui_accept` drops it, `ui_cancel` gives it up. A focused draggable is picked up by the `ui_html_pick_up` action when the project defines it, otherwise by `ui_accept` or the bottom face button of a gamepad. Returns `false` if nothing could be picked up or `dragstart` was canceled.

<a id="method-play-ui-sound"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) play_ui_sound(sound: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), volume_db: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, pitch_scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0)

**Experimental:** this method may be changed or removed in future versions.

Plays a UI sound on the UI bus: `sound` is a name in [`sound_theme`](#property-sound-theme) (or the project's default theme) or a `res://`, `uid://` or `user://` path to an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html). It is announced by [`ui_sound_requested`](#signal-ui-sound-requested) whether or not a sound is found. A call from a script ignores the theme's [`HtmlSoundTheme.min_interval`](HTML-CSS-UI-Class-HtmlSoundTheme#property-min-interval), but not its [`HtmlSoundTheme.max_polyphony`](HTML-CSS-UI-Class-HtmlSoundTheme#property-max-polyphony). Returns `true` when it was requested. Nothing plays while [`sounds_enabled`](#property-sounds-enabled) is `false` or the view is outside the scene tree. A path is checked against [`allowed_roots`](#property-allowed-roots) and [`sandbox`](#property-sandbox) like every other file the view reads, and is refused (one warning) outside them; a theme name is not a path and is never refused. The preference [`reduced_sound`](#property-reduced-sound) does not apply to a call from a script.

<a id="method-process-frame-for-test"></a>
### void process_frame_for_test(delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

**Experimental:** this method may be changed or removed in future versions.

Runs one frame of `delta` seconds: animations, transitions, held presses, drags and the update. Meant for tests, with [`set_manual_clock`](#method-set-manual-clock).

<a id="method-put-down"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) put_down()

**Experimental:** this method may be changed or removed in future versions.

Drops the element carried by [`pick_up`](#method-pick-up) on the current target. A target that does not accept the drag gets `dragleave` instead. Returns `false` when nothing is being carried.

<a id="method-query-selector"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) query_selector(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns the first element of the page, in document order, that matches the CSS selector `selectors`, or `null` if none does. Prints an error and returns `null` if `selectors` is not a valid selector.

<a id="method-query-selector-all"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] query_selector_all(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns every element of the page that matches the CSS selector `selectors`, in document order, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [HtmlElement](HTML-CSS-UI-Class-HtmlElement). The array is empty if none match. Prints an error and returns an empty array if `selectors` is not a valid selector.

<a id="method-register-component"></a>
### void register_component(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Registers the `.html` file at `html_path` as the component `tag` (lower case, with a hyphen). Every element with that tag, in every [HtmlView](HTML-CSS-UI-Class-HtmlView), gets the file's template instantiated inside it. The script is `script_path`, or a `.gd` or `.gdb` with the same base name beside the `.html`. Files in the project setting `html_ui/components/folder` register themselves.

<a id="method-register-component-source"></a>
### void register_component_source(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script: [Script](https://docs.godotengine.org/en/stable/classes/class_script.html) = null) static

Like [`register_component`](#method-register-component), with the template as text and the script as a resource.

<a id="method-register-property"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) register_property(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), syntax: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), inherits: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), initial_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Registers a custom property from script, as `CSS.registerProperty()` does in a browser: the same effect as an `@property` rule with this `syntax`, `inherits` and `initial_value` (typed, animatable, inheriting as given). Leave `initial_value` `null` for none; the universal syntax `"*"` is the only one that may go without. A registration made here lasts as long as the view, survives a change of stylesheets, and wins over an `@property` rule of the same name.

Returns an empty string on success. On failure nothing is registered and the result is the error Chrome would throw, as `"Name: message"`: a `SyntaxError` (a name that does not start with `--`, a syntax that is not valid, a missing or unparsable initial value, an initial value that depends on its context such as `1em` or `var()`), or an `InvalidModificationError` when the name was already registered this way.

<a id="method-register-text-effect"></a>
### void register_text_effect(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), effect: [HtmlTextEffect](HTML-CSS-UI-Class-HtmlTextEffect))

**Experimental:** this method may be changed or removed in future versions.

Makes `-godot-text-effect: ``name``(1, 2)` run `effect` on every glyph of the element's text, every frame. The numbers are given to the effect as [`HtmlGlyphFx.args`](HTML-CSS-UI-Class-HtmlGlyphFx#property-args). A null `effect` removes it. Effects are per view.

<a id="method-reload-image"></a>
### void reload_image(url: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Drops the cached picture of `url` (as an `<img src>` or `url()` names it, relative to the page) so that every view that uses it lays it out and paints it again, reading the file afresh. A picture file that changes on disk is picked up by itself, within about a second, when its modified time or its length changes; call this for one rewritten at the same length within the same second, or one that is not a file the engine can look at.

The pictures are cached across pages: one that no view draws any more is dropped once the cached pictures are over the project setting `html_ui/images/cache_megabytes` (64 by default; `0` keeps nothing a view is not drawing), least recently used first. A picture a view draws is never dropped.

<a id="method-request-cancel"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) request_cancel()

**Experimental:** this method may be changed or removed in future versions.

What Escape, `ui_cancel` and the Android back button do. With a modal `<dialog>` open it gets a cancelable `cancel` event and closes unless that is prevented. With none, the document element gets `cancel`. Returns `true` when a dialog took it or a listener prevented it.

<a id="method-rescan-components"></a>
### void rescan_components() static

Reads the components folder again (after adding a file while the game runs).

<a id="method-retranslate"></a>
### void retranslate()

Asks the translation catalog again for everything the page shows, sets `lang` and `dir` on the root element from the locale and evaluates the bindings again, in one update. This happens by itself when the locale, the translations or `Node.auto_translate_mode` change; call it after adding a translation at run time.

<a id="method-route-action"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) route_action(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, strength: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, echo: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Routes an [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) action as if the player pressed or released it: an `action` (or `actionup`) event is dispatched at the focused element, else the top modal dialog, else the body, and bubbles. Handlers can be listeners or `on:action.ui_accept="_method"` attributes; [`HtmlEvent.stop_propagation`](HTML-CSS-UI-Class-HtmlEvent#method-stop-propagation) or [`HtmlEvent.prevent_default`](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default) marks it handled. What nothing handled runs the built-in behavior: starting a hold for an element with `hold-action`, closing a modal dialog for `ui_cancel`, clicking for the virtual cursor. Returns `true` when something handled it. Views route the actions of input events they receive on their own; call this to drive one from script.

<a id="method-scroll-by"></a>
### void scroll_by(delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0)

**Experimental:** this method may be changed or removed in future versions.

Scrolls the document by `delta` from where it is going (the end of the animation in progress, when there is one), so two calls add up.

<a id="method-scroll-to"></a>
### void scroll_to(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0)

**Experimental:** this method may be changed or removed in future versions.

Scrolls the document to `position`. With [`SCROLL_BEHAVIOR_AUTO`](#constant-scroll-behavior-auto) the root element's `scroll-behavior` decides between jumping and an animation. When the document snaps (`scroll-snap-type` on `html` or `body`) the scroll ends on a snap position; `scrollend` fires when it is over.

<a id="method-scroll-to-fragment"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) scroll_to_fragment(fragment: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Navigates to a fragment of the document, as a browser does for `#fragment` in a URL or a click on `<a href="#fragment">`: the element whose `id` (or `<a name>`) is `fragment` becomes the `:target`, is revealed and scrolled to the top of the view. Revealing opens every closed `<details>` around it and removes `hidden="until-found"` from the elements around it (each gets a `beforematch` event first); content hidden by `content-visibility: auto` is laid out as it comes into view. An empty fragment, or `top` when nothing has that id, scrolls to the top of the document. Returns `false` when nothing matches. A `#fragment` at the end of the `base_path` given to [`load_html_string`](#method-load-html-string) is navigated to once the document is laid out.

<a id="method-select-all-text"></a>
### void select_all_text()

Selects all the page's selectable text, as the **Select All** action of the copy bar does. Works whether or not [`touch_text_selection`](#property-touch-text-selection) is on, so a script can offer its own copy button; the handles and the bar are drawn only while the option is on.

<a id="method-set-debug-draw"></a>
### void set_debug_draw(mode: [DebugDraw](HTML-CSS-UI-Class-HtmlView#enum-debugdraw))

**Experimental:** this method may be changed or removed in future versions.

Tints what the view paints: [`DEBUG_DRAW_OVERDRAW`](#constant-debug-draw-overdraw) colors every painted area by how many layers cover it, [`DEBUG_DRAW_PAINT_FLASH`](#constant-debug-draw-paint-flash) flashes the regions an update recorded again.

<a id="method-set-emoji-font"></a>
### void set_emoji_font(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)) static

**Experimental:** this method may be changed or removed in future versions.

Sets the color emoji face (the project setting `html_ui/text/emoji_font` is its path); `null` forgets it. Emoji presentation text (an emoji character that is emoji by default, one followed by U+FE0F, a keycap, a flag, a skin tone or a ZWJ sequence) is drawn by a color font only, never by a text font that happens to have the character: the face given here, or on a desktop the platform's own emoji font (Noto Color Emoji, Apple Color Emoji, Segoe UI Emoji). A web export has no system fonts, so without this face emoji text falls back to monochrome glyphs from the page's fonts where they have the character and to a box with its code point where they do not. A bitmap or COLR color font such as Noto Color Emoji works; it is tried after every other fallback face, so characters the page's fonts have stay in the page's font. An engine built with the scons option `html_ui_emoji_font=yes` (off by default, about 10 MB) carries Noto Color Emoji as this face until the project setting or this method names another; `null` then leaves emoji with no face.

<a id="method-set-env-variable"></a>
### void set_env_variable(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets the variable `env(name)` reads, with CSS text such as `"24px"`; an empty `value` takes it away. `env()` works wherever `var()` does and takes a fallback: `env(safe-area-inset-top, 8px)`. The view fills in `safe-area-inset-top/right/bottom/left` from the display's safe area (cut-outs, rounded corners, a TV's overscan, as far as it overlaps this view; 0 on a desktop window), `titlebar-area-x/y/width/height` while the window extends into its title bar, and `keyboard-inset-top/right/bottom/left/width/height` while the on-screen keyboard is up. A variable set here wins over those, so a console's title-safe margin can be set by the game.

<a id="method-set-fallback-fonts"></a>
### void set_fallback_fonts(fonts: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)[], language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

**Experimental:** this method may be changed or removed in future versions.

Sets the fonts that draw the glyphs the page's own fonts lack, such as CJK, Arabic, Hebrew, Thai and the Indic scripts. With an empty `language` it is the list for all text; with `"ja"`, `"zh-Hans"`, `"zh-Hant"`, `"ko"` and so on, the fonts to try first for text in that language (from `lang` on the element or an ancestor), which is how the same Han character gets the Japanese or the Chinese form. The project settings `html_ui/text/fallback_fonts` and `html_ui/text/fallback_fonts_by_language` give the same lists as font paths. A web export has no system fonts, so list the faces your languages need. Editor builds add the engine's own Noto faces last.

<a id="method-set-forced-state"></a>
### void set_forced_state(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), hover: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), active: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), focus: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

**Experimental:** this method may be changed or removed in future versions.

Holds `:hover`, `:active` and `:focus` on `element`, as the browsers' dev tools do with their forced element state: `:hover` and `:active` on its ancestors too, and `:focus-within` for `:focus`. The pointer and the keyboard go on working. Only one element is held at a time, so calling this again, with a null element or with all three `false`, lets go of the last one (an element the pointer is really on stays hovered).

<a id="method-set-hyphenation-dictionary"></a>
### void set_hyphenation_dictionary(language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), patterns: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

**Experimental:** this method may be changed or removed in future versions.

Gives `hyphens: auto` a dictionary for text in `language` (the `lang` of the element or an ancestor; `"de"` also serves `de-AT`). `patterns` is a TeX hyphenation pattern file as the hyph-utf8 project ships them (`hyph-de-1996.pat.txt` and so on), one pattern a line, such as `.ach4` or `a1b`; lines starting with `%` are comments. American and British English (`en`, `en-US`, `en-GB`) are built in; every other language is not hyphenated until its patterns are registered here or named in the project setting `html_ui/text/hyphenation_dictionaries` (language to the path of a pattern file). A word of a language without a dictionary is never hyphenated, as in a browser without that language's dictionary. The rules are the browser's: a word of at least five letters, two letters kept before the hyphen and three after it (`hyphenate-limit-chars` can ask for more), and in English a capitalized word is left alone.

<a id="method-set-input-device"></a>
### void set_input_device(device: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), gamepad_family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "generic") static

**Experimental:** this method may be changed or removed in future versions.

Sets the device in use by hand, for a game that knows better than the events do (a controller that never reports a button until pressed) and for tests. The next input event can change it again; to keep it, see [`set_input_device_locked`](#method-set-input-device-locked).

<a id="method-set-input-device-locked"></a>
### void set_input_device_locked(locked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static

**Experimental:** this method may be changed or removed in future versions.

While `true`, what the player presses and moves no longer changes the device in use, so `<godot-input>` prompts and `:-godot-device()` stay as [`set_input_device`](#method-set-input-device) left them: a console build that only ever shows its pad's glyphs, a tutorial that shows one family. [`set_input_device`](#method-set-input-device) itself still works.

<a id="method-set-manual-clock"></a>
### void set_manual_clock(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

**Experimental:** this method may be changed or removed in future versions.

With `enabled`, the view stops running its own frames (animations, transitions, the caret, long presses, drags): it moves only when [`process_frame_for_test`](#method-process-frame-for-test) says so, which makes a run repeatable. [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) turns this on.

<a id="method-set-raster-scale"></a>
### void set_raster_scale(scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

**Experimental:** this method may be changed or removed in future versions.

Sets the device pixels per CSS pixel that SVG is rasterized at, and that `image-set()`, `(resolution)` and `devicePixelRatio`-style queries see. `0` (the default) follows the display's scale and the scale the canvas has (content scale, stretch, a scaled parent). An SVG is drawn again, at the new size, when this changes.

<a id="method-set-scroll-offset"></a>
### void set_scroll_offset(offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Scrolls the page so that `offset` is the position of its top-left corner, in pixels. The offset is limited to the range the page can scroll.

<a id="method-set-system-fonts-enabled"></a>
### void set_system_fonts_enabled(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static

**Experimental:** this method may be changed or removed in future versions.

Turns the platform's fonts on or off for pages (the project setting `html_ui/text/system_fonts`, on by default). Off, generic and installed families resolve to the theme's default font and no glyph comes from the system, so text looks the same on every platform and the same as a web export (which never has system fonts). Fonts the page loads with `@font-face` and the fallback lists are switched off from the system fallback too, so call this before the first page is laid out.

<a id="method-set-virtual-cursor-position"></a>
### void set_virtual_cursor_position(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

**Experimental:** this method may be changed or removed in future versions.

Puts the virtual cursor at `position` in the view's coordinates.

<a id="method-start-view-transition"></a>
### [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) start_view_transition(update: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), types: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = PackedStringArray())

Changes the page with a transition between the old state and the new one. The page and each element with a `view-transition-name` are captured, `update` is called (it changes the document: classes, styles, elements added and removed), the new state is captured and the page animates from the first to the second: a cross-fade by default, with named elements moving from their old position and size to their new ones. The pseudo-elements `::view-transition-group(name)`, `::view-transition-old(name)` and `::view-transition-new(name)` style the animation. See [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition).

As with `document.startViewTransition()` nothing happens in the call: the transition is current at once (and `:active-view-transition` matches the document element), and at the next frame the old state is captured, `update` is called and the new state captured. A change you make right after the call is therefore in the old state. A transition skipped before that frame still has its `update` called then. `types` are the transition's [`HtmlViewTransition.types`](HTML-CSS-UI-Class-HtmlViewTransition#property-types).

A transition already running is skipped. When the transition cannot run (two elements have the same name, there is no document) the update still happens and the returned transition is already finished and skipped.

`update` may wait: a callable that returns a [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html), or a coroutine (a function that `await`s), keeps the page on its old state until the signal is emitted or the coroutine returns, and the new state is captured then. It gives up after four seconds. [`HtmlViewTransition.ready`](HTML-CSS-UI-Class-HtmlViewTransition#signal-ready) and [`HtmlViewTransition.finished`](HTML-CSS-UI-Class-HtmlViewTransition#signal-finished) can be `await`ed through [`HtmlViewTransition.wait_ready`](HTML-CSS-UI-Class-HtmlViewTransition#method-wait-ready) and [`HtmlViewTransition.wait_finished`](HTML-CSS-UI-Class-HtmlViewTransition#method-wait-finished), which work however late they are asked for.

```
func open_detail(card: HtmlElement):
    view.start_view_transition(func():
        card.set_attribute("class", "detail")
    )
```

<a id="method-unregister-component"></a>
### void unregister_component(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

Forgets a component. Elements already expanded keep what they have.

<a id="method-unregister-text-effect"></a>
### void unregister_text_effect(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html))

**Experimental:** this method may be changed or removed in future versions.

Removes the effect registered under `name`.

<a id="method-update-now"></a>
### void update_now()

Runs style and layout now instead of at the end of the frame. A view that is in the tree but not visible (`CanvasItem.visible` false on it or an ancestor) does no update on its own: model changes only mark its bindings, and nothing is flushed, styled or laid out until the view is shown again or a script calls this, which brings the page up to date whether it is hidden or not. Its animation clocks keep running. When nothing is pending (no change to the page, its size, its pictures, its fonts or its animations since the last update) the call returns at once and does no work, so reading a rectangle or a computed style every frame costs only the read.

---
*Generated from `modules/html_ui/doc_classes/HtmlView.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
