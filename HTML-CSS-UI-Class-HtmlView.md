**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

Shows an HTML document laid out and painted with CSS.

## Description

Loads an [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) (or a string), applies CSS, lays it out with the CSS box model, flexbox and grid, and draws it with the engine's canvas. Input becomes DOM events; `on:click="method"` attributes call `method(event)` (or `method()`, or `method(3, "text")` with the event last when the method takes one more) on the script of the component whose template the element is in, else the view's script, else its scene owner, else the nearest [`HtmlElement.model`](HTML-CSS-UI-Class-HtmlElement#property-model) set on an element around it, else [`model`](#property-model). An argument that is not a literal is an expression read when the event fires: inside a `bind:for` row, `on:click="select(item.id)"` and `on:click="remove_at($index)"` pass the row's values, a name outside a row is read from [`model`](#property-model), and `$event` is the event itself (`on:keydown="key($event.key)"`). A handler argument is an action, so it may call methods that change things (`on:click="take(queue.pop_front())"`); a `bind:*` expression and a `{{ }}` may only read. `bind:*` attributes tie text, attributes, classes, inline styles, visibility, lists, form values and sanitized markup (`bind:html`) to [`model`](#property-model) without script touching the document, and `{{ expression }}` in a text node or an attribute value of the page is replaced by its result as text. Child [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)s named like a `<godot-slot name="...">` are placed in that element; other child Controls are hidden. Gamepad actions `ui_up/down/left/right` move focus spatially and `ui_accept` clicks.

The page's text and its `placeholder`, `title`, `alt`, `aria-label`, button `value` and option `label` are translated with the [TranslationServer](https://docs.godotengine.org/en/stable/classes/class_translationserver.html), as a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) does with `Node.auto_translate_mode`: each text node is a message (white space collapsed), `data-tr-context` gives the message context, `data-tr="KEY"` makes the key the message (the page's text is the default), `data-tr-plural` with `data-tr-n` makes it a plural, and `translate="no"` leaves a subtree alone. What a `bind:text` writes is the data's and is not translated unless `translate="yes"` is on the element. The DOM keeps the source text; layout shows the translation.

**Screens and input.** The `inert` attribute removes a subtree from focus, hit testing and events, and `:-godot-inert` matches it. A `<dialog>` opens with [`HtmlElement.show`](HTML-CSS-UI-Class-HtmlElement#method-show) or [`HtmlElement.show_modal`](HTML-CSS-UI-Class-HtmlElement#method-show-modal); a modal one makes the rest of the page inert, keeps Tab and the D-pad inside it, closes on Escape or `ui_cancel` (after a cancelable `cancel` event, then `close`) and gives focus back to what had it. `-godot-focus-wrap: wrap` makes a container's focus wrap at its edges; `-godot-focus-group: group [left] [right] [up] [down]` keeps the arrows inside a group (leaving by the listed directions only) and remembers its last focused child. Actions are routed as `action` events (`on:action.ui_accept="_method"`); `-godot-hold-duration` (or a `hold-duration` attribute) makes an element hold-to-confirm, with `holdstart`, `holdprogress`, `holdcomplete` and `holdcancel` events and a `--hold-progress` custom property from 0 to 1. `<godot-input action="ui_accept"></godot-input>` draws the button or key for the action on the device in use, from an [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs) set. A stack of screens is an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack). **Keys and focus.** `accesskey="k"` acts on Alt+K as Chrome's does on Linux and Windows (Ctrl+Alt+K on macOS): the element takes focus and is clicked, a text field, a select or a range slider only takes focus, and elements that share a key take turns. `data-shortcut="action"` on an element (the counterpart of `BaseButton.shortcut`) presses it when that [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) action is pressed while the view has focus or is the active screen of an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack); a disabled, hidden or inert element is not pressed, the first one in the page is, and a `action` listener that calls [`HtmlEvent.prevent_default`](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default) keeps it from acting. The view's own steering is not a shortcut (`ui_accept`, the four directions, `ui_focus_next` and `ui_focus_prev`, the page keys, the `ui_text_*` actions), and a focused text field keeps the keys it types with. `nav-up`, `nav-down`, `nav-left` and `nav-right` (`auto` or `#id`) say where a direction goes from an element, for the arrow keys, the D-pad and [`move_focus`](#method-move-focus); a target that is missing, hidden, disabled or inert leaves the direction to position. When focus comes to the view from a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) (Tab, or `Control.grab_focus`) the element that was focused last takes it, else the `autofocus` element, else the first one of the tab order; a click picks its own element. Tab past the last element (and Shift+Tab before the first) goes on to the next [Control](https://docs.godotengine.org/en/stable/classes/class_control.html).

**The theme as custom properties.** A page reads the items of the theme that styles the view as custom properties, `var(--theme-Button-font_color)`: `--theme-<Type>-<item>`, with the dashes of the item as underscores (`--theme-Button-font-color` works too). A color is a color, a constant or a font size is in px. Only the names a style sheet or the page spells out are made, below every author rule, and the page styles again when the theme changes. With a [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html) linked to the same style sheet (`Theme.stylesheet`) the page and the native Controls share one source of style.

**Stability.** The parts of the API marked experimental (limits and sandbox, tests, drag and drop, gestures, screens and input, text rendering modes, data binding polling and preview) can change in any release; the rest changes only after a release that warns about it. [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) tests a view from a game's own test suite. **Limits.** [`max_dom_nodes`](#property-max-dom-nodes) and the other `max_*` members, [`update_budget_ms`](#property-update-budget-ms) and [`sandbox`](#property-sandbox) keep pages the game did not write from crashing, hanging or reading what they should not.

**Tabs, splitters and menus are built in.** A page that writes the ARIA roles gets the behaviour with no script. `role="tablist"` with `role="tab"` children and `role="tabpanel"` panels (joined by `aria-controls` or `aria-labelledby`, or by position when the panels follow the list as siblings): Left and Right (Up and Down with `aria-orientation="vertical"`), Home and End move to a tab and select it (`data-activation="manual"` on the list only moves the focus, Enter and Space select); the shoulder buttons of a pad and Ctrl+Page Up and Page Down switch tab from anywhere in the list, its panels or (with one list on the page) the page; `aria-selected`, a roving `tabindex` and the panels' `hidden` are kept in step, and a `change` event on the list (cancelable, not bubbling, with [`HtmlEvent.related_target`](HTML-CSS-UI-Class-HtmlEvent#property-related-target) the tab, [`HtmlEvent.detail`](HTML-CSS-UI-Class-HtmlEvent#property-detail) its index) comes first. A focusable separator (`role="separator" tabindex="0"`, with `aria-orientation`, `aria-controls` naming the pane it sizes (else the element before it), `aria-valuenow`, `aria-valuemin`, `aria-valuemax` in percent of the container) is a splitter in a flex container: the mouse, a finger, the arrow keys along its axis, Home, End and Enter (collapse and restore) resize the pane, a pad grabs it with A and resizes it with the D-pad, `data-step` is the key step in percent and `data-persist="name"` keeps the size between runs; the panes' own CSS `min-width` and `max-width` hold; a cancelable `change` comes before each size. `role="menubar"`, `role="menu"` (a popover opened by a `popovertarget` item) and `menuitem`, `menuitemcheckbox` and `menuitemradio` items follow the ARIA menu keys: arrows (Right opens a submenu, Left closes it, Left and Right on a bar move between menus), Home, End, type-ahead, Enter and Space choose, Escape or pad B closes one level, Tab closes the menus, the pointer opens menus and submenus by hover while one is open, choosing closes them all, a check or radio item changes `aria-checked` and fires `change` on the item. See the HTML UI agent guide.

**Light mask, material and visibility layer.** The page is drawn into canvas items below the view's own, and the view's `CanvasItem.light_mask`, `CanvasItem.material` and `CanvasItem.visibility_layer` reach them as they reach a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)'s own drawing. The visibility layer hides the whole page when the viewport's `Viewport.canvas_cull_mask` does not have it. The light mask is given to every item of the page, so a 2D light with a matching `Light2D.range_item_cull_mask` lights it, and one without does not. The material, the view's own or its parent's with `CanvasItem.use_parent_material`, works as it does on a [CanvasGroup](https://docs.godotengine.org/en/stable/classes/class_canvasgroup.html): the page is drawn into a picture of its own, and the material's shader draws that picture, which it reads through a `hint_screen_texture` sampler (`COLOR` starts white and `TEXTURE` is not the page). A [CanvasItemMaterial](https://docs.godotengine.org/en/stable/classes/class_canvasitemmaterial.html) blends the page as a whole. A view with a material costs an offscreen picture the size of the view and one more pass, and what is drawn into that picture is not lit by 2D lights (the item that shows it is, with the view's light mask). A view with no material costs nothing for this. Pieces of a page that are drawn into a viewport of their own (`mix-blend-mode`, `isolation`, some filters) are in a canvas the scene's 2D lights do not reach, with any light mask.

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
| [ContrastPreference](HTML-CSS-UI-Class-HtmlView#enum-contrastpreference) | [contrast](#property-contrast) | `0` |
| [DebugDraw](HTML-CSS-UI-Class-HtmlView#enum-debugdraw) | [debug_draw](#property-debug-draw) |  |
| [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) | [document](#property-document) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_ghost_opacity](#property-drag-ghost-opacity) | `0.7` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_glide](#property-drag-glide) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_pull](#property-drag-pull) | `0.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [drag_weight](#property-drag-weight) | `0.0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [fit_content](#property-fit-content) | `true` |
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
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_selector_complexity](#property-max-selector-complexity) | `256` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_style_rules](#property-max-style-rules) | `50000` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_stylesheet_bytes](#property-max-stylesheet-bytes) | `4194304` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_svg_cache_bytes](#property-max-svg-cache-bytes) | `33554432` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [min_font_size](#property-min-font-size) | `0.0` |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [model](#property-model) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [model_history_cap](#property-model-history-cap) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [model_history_enabled](#property-model-history-enabled) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [mouse_passthrough_empty](#property-mouse-passthrough-empty) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [mouse_text_selection](#property-mouse-text-selection) | `false` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [msdf_min_size](#property-msdf-min-size) | `64.0` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [paper_white](#property-paper-white) | `0.0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [picture_in_picture_enabled](#property-picture-in-picture-enabled) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [popups_leave_view](#property-popups-leave-view) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [raster_scale](#property-raster-scale) |  |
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
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [tooltip_delay](#property-tooltip-delay) | `500.0` |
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
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [audit_accessibility](#method-audit-accessibility)() |
| void | [cancel_drag](#method-cancel-drag)() |
| void | [clear_fallback_fonts](#method-clear-fallback-fonts)() static |
| void | [clear_find](#method-clear-find)() |
| void | [clear_highlight](#method-clear-highlight)() |
| void | [clear_hyphenation_dictionaries](#method-clear-hyphenation-dictionaries)() static |
| void | [clear_model_history](#method-clear-model-history)() |
| void | [clear_players](#method-clear-players)() |
| void | [clear_pool](#method-clear-pool)() static |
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
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [find_text_overflows](#method-find-text-overflows)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [focus_next_element](#method-focus-next-element)(backward: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_currency](#method-format-currency)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), currency: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "symbol", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_date](#method-format-date)(unix_time: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "medium", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_number](#method-format-number)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_percent](#method-format-percent)(fraction: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_relative_time](#method-format-relative-time)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), unit: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "long", numeric: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "always", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [from_pool](#method-from-pool)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_accessibility_tree](#method-get-accessibility-tree)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_accessibility_tree_text](#method-get-accessibility-tree-text)() |
| [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation)[] | [get_animations](#method-get-animations)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_async_image_decode](#method-get-async-image-decode)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_auto_direction](#method-get-auto-direction)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_auto_lang](#method-get-auto-lang)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_bind_poll](#method-get-bind-poll)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_bind_preview](#method-get-bind-preview)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_binding_stats](#method-get-binding-stats)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_body](#method-get-body)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_color_vision_correction](#method-get-color-vision-correction)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_computed_style](#method-get-computed-style)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_computed_styles](#method-get-computed-styles)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_content_minimum_size](#method-get-content-minimum-size)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [get_css_warnings](#method-get-css-warnings)() |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_default_computed_properties](#method-get-default-computed-properties)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_device_player](#method-get-device-player)(device: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_document_element](#method-get-document-element)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element_at](#method-get-element-at)(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element_at_point](#method-get-element-at-point)(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element_by_id](#method-get-element-by-id)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_env_variable](#method-get-env-variable)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_find_current_index](#method-get-find-current-index)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_find_match_count](#method-get-find-match-count)() const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html)[] | [get_find_match_rects](#method-get-find-match-rects)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_focus_on_click](#method-get-focus-on-click)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_focused_element](#method-get-focused-element)(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_forced_state](#method-get-forced-state)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_gamepad_family](#method-get-gamepad-family)() static |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_haptics_enabled](#method-get-haptics-enabled)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_hdr_multiplier](#method-get-hdr-multiplier)() const |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_inherited_declarations](#method-get-inherited-declarations)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_input_device](#method-get-input-device)() static |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_malloc_memory_usage](#method-get-malloc-memory-usage)() static |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_matched_declarations](#method-get-matched-declarations)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [get_model_history](#method-get-model-history)(since: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_model_history_state](#method-get-model-history-state)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_mouse_passthrough_empty](#method-get-mouse-passthrough-empty)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_mouse_text_selection](#method-get-mouse-text-selection)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_paint_stats](#method-get-paint-stats)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_part_computed_style](#method-get-part-computed-style)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), part: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_player_device](#method-get-player-device)(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_player_focused_element](#method-get-player-focused-element)(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| [PackedInt32Array](https://docs.godotengine.org/en/stable/classes/class_packedint32array.html) | [get_players](#method-get-players)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_pool_idle_count](#method-get-pool-idle-count)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_pool_refusal](#method-get-pool-refusal)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_popups_leave_view](#method-get-popups-leave-view)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_registered_components](#method-get-registered-components)() static |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_report_text_overflow](#method-get-report-text-overflow)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_sandbox](#method-get-sandbox)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_script_handlers_enabled](#method-get-script-handlers-enabled)() const |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_scroll_offset](#method-get-scroll-offset)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_selected_text](#method-get-selected-text)() |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [get_sheet_list](#method-get-sheet-list)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_sounds_enabled](#method-get-sounds-enabled)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_stick_scroll_enabled](#method-get-stick-scroll-enabled)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_theme_variants](#method-get-theme-variants)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_timeline_time](#method-get-timeline-time)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_title_tooltips](#method-get-title-tooltips)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_touch_text_selection](#method-get-touch-text-selection)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_typewriter_accept](#method-get-typewriter-accept)() const |
| [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) | [get_ui_sound_bus](#method-get-ui-sound-bus)() const |
| [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) | [get_ui_sound_stream](#method-get-ui-sound-stream)(sound: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_update_stats](#method-get-update-stats)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_update_timings](#method-get-update-timings)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_user_agent_stylesheet](#method-get-user-agent-stylesheet)() const |
| [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) | [get_view_transition](#method-get-view-transition)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_virtual_cursor_enabled](#method-get-virtual-cursor-enabled)() const |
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
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [model_history_step](#method-model-history-step)(delta: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [model_history_step_to](#method-model-history-step-to)(seq: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [move_focus](#method-move-focus)(direction: [Direction](HTML-CSS-UI-Class-HtmlView#enum-direction), player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) |
| void | [notify_changed](#method-notify-changed)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| void | [notify_list_changed](#method-notify-list-changed)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [pick_up](#method-pick-up)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [play_ui_sound](#method-play-ui-sound)(sound: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), volume_db: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, pitch_scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0) |
| void | [process_frame_for_test](#method-process-frame-for-test)(msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [put_down](#method-put-down)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [query_selector](#method-query-selector)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] | [query_selector_all](#method-query-selector-all)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [register_component](#method-register-component)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| void | [register_component_source](#method-register-component-source)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script: [Script](https://docs.godotengine.org/en/stable/classes/class_script.html) = null) static |
| `Error` | [register_property](#method-register-property)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), syntax: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), inherits: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), initial_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| void | [register_text_effect](#method-register-text-effect)(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), effect: [HtmlTextEffect](HTML-CSS-UI-Class-HtmlTextEffect)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [release_to_pool](#method-release-to-pool)(max_idle: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 16) |
| void | [reload_image](#method-reload-image)(url: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [request_cancel](#method-request-cancel)() |
| void | [rescan_components](#method-rescan-components)() static |
| void | [retranslate](#method-retranslate)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [route_action](#method-route-action)(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, strength: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, echo: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) |
| void | [scroll_by](#method-scroll-by)(delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0) |
| void | [scroll_to](#method-scroll-to)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [scroll_to_fragment](#method-scroll-to-fragment)(fragment: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [select_all_text](#method-select-all-text)() |
| void | [set_content_minimum_size](#method-set-content-minimum-size)(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_emoji_font](#method-set-emoji-font)(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)) static |
| void | [set_env_variable](#method-set-env-variable)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_fallback_fonts](#method-set-fallback-fonts)(fonts: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)[], language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| void | [set_forced_state](#method-set-forced-state)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), hover: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), active: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), focus: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_hyphenation_dictionary](#method-set-hyphenation-dictionary)(language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), patterns: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| void | [set_input_device](#method-set-input-device)(device: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), gamepad_family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "generic") static |
| void | [set_input_device_locked](#method-set-input-device-locked)(locked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static |
| void | [set_manual_clock](#method-set-manual-clock)(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_player_device](#method-set-player-device)(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), device: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| void | [set_player_focus](#method-set-player-focus)(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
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

Emitted when the player activates an `input type="file"` (a click, Space or Enter) and something is connected to this signal: the view then shows no chooser of its own, and the page answers with [`HtmlElement.set_files`](HTML-CSS-UI-Class-HtmlElement#method-set-files). `accept` is the element's `accept` attribute and `multiple` whether it has `multiple`. The element's `file-mode` attribute says what is asked for: `open` (the default), `save` (a path to write to, which need not exist) or `folder` (also what `webkitdirectory` means); read it with [`HtmlElement.get_attribute`](HTML-CSS-UI-Class-HtmlElement#method-get-attribute) and answer with [`HtmlElement.set_files`](HTML-CSS-UI-Class-HtmlElement#method-set-files), the path of the file or folder. Without a connection the view uses the system's native file dialog in that mode, or the engine's [FileDialog](https://docs.godotengine.org/en/stable/classes/class_filedialog.html) where there is none; on the web the browser's own chooser answers an open request, and a save or folder request waits for a handler, since a browser has none to open.

If [`sandbox`](#property-sandbox) is `true`, a path outside [`allowed_roots`](#property-allowed-roots) is refused whoever names it (the dialog, a file dropped on the field, or [`HtmlElement.set_files`](HTML-CSS-UI-Class-HtmlElement#method-set-files)), with a console line, and the dialog starts in the first allowed root.

<a id="signal-find-changed"></a>
### find_changed(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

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

Old name of [`HtmlUI.input_device_changed`](HTML-CSS-UI-Class-HtmlUI#signal-input-device-changed).

<a id="signal-link-clicked"></a>
### link_clicked(href: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Emitted when the player activates (clicks, or presses accept on) an `<a href>` whose `href` is not a `#fragment` and not empty, and nothing prevented the click. `href` is the attribute as it was written, with no change made to it (a relative path stays relative, `mailto:` stays as it is), and `element` is the `<a>`. The engine opens nothing itself: not a page, not a file, not a program, whoever wrote the link, so the game decides what a link means (open the URL with `OS.shell_open` after checking it, show a tooltip, go to a screen). A link to `#fragment` scrolls to its target as it always did and does not emit this.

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

<a id="constant-sound-auto"></a>
- **SOUND_AUTO** = `0`  
  Ask the project setting.
<a id="constant-sound-normal"></a>
- **SOUND_NORMAL** = `1`  
  Every UI sound plays.
<a id="constant-sound-reduced"></a>
- **SOUND_REDUCED** = `2`  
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

## Constants

<a id="constant-sounds-auto"></a>
- **SOUNDS_AUTO** = `0`  
  Old name of [`SOUND_AUTO`](#constant-sound-auto).
<a id="constant-sounds-normal"></a>
- **SOUNDS_NORMAL** = `1`  
  Old name of [`SOUND_NORMAL`](#constant-sound-normal).
<a id="constant-sounds-reduced"></a>
- **SOUNDS_REDUCED** = `2`  
  Old name of [`SOUND_REDUCED`](#constant-sound-reduced).

## Property Descriptions

<a id="property-allowed-roots"></a>
### allowed_roots: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = `PackedStringArray("res://", "user://")`

Accessors: `set_allowed_roots(value)`, `get_allowed_roots()`

The folders `url()`, `<img src>`, `<link href>`, `@import` and `@font-face` may read from, as `res://` paths or `user://` ones (`"res://mods/frogs/"`). A path outside every root, one with a `..` that climbs out of it, and an absolute file system path are refused with one warning. The default is the project setting `html_ui/security/allowed_roots`; with [`sandbox`](#property-sandbox) on and no roots, nothing is read. With [`sandbox`](#property-sandbox) on, a symbolic link (or a Windows junction) inside a root is followed, and a path whose real target is outside every root is refused like one outside by name; a link that stays inside the roots, or leads into another allowed root, still loads. A game's own pages (sandbox off) read through links as before.

<a id="property-async-image-decode"></a>
### async_image_decode: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_async_image_decode(value)`, `is_async_image_decode()`

**Experimental:** this property may be changed or removed in future versions.

Whether the pictures of the page (`<img>`, `background-image`, `list-style-image`, `content: url()`, `border-image`, masks and the like) are decoded off the main thread. A picture that has not arrived is neither broken (no alt text, no broken image icon) nor sized: an `<img>` takes the size its `width` and `height` attributes or its CSS give it, else nothing, and only what uses the picture is laid out and painted again when it arrives. [`update_now`](#method-update-now) is the synchronous update: it decodes what the page needs in place, so a script that asks for the page now gets it as it will look. The default is the project setting `html_ui/images/async_decode` (on; off in the editor). The project setting `html_ui/debug/image_load_delay` holds every picture back for that many milliseconds, to see the pending state on a machine that loads files at once. Where there are no threads (a web export without thread support) the browser decodes the PNG, JPEG and WebP files on a worker (`html_ui/images/web_decode`), and the main thread decodes the pictures it cannot hand over (VRAM compressed imported textures, files the browser would not decode as the engine does) in small slices of a frame.

<a id="property-auto-direction"></a>
### auto_direction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_auto_direction(value)`, `is_auto_direction()`

When `true`, the root element gets `dir="rtl"` while the view's layout direction is right to left (its locale, as for a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html): see `Control.layout_direction`), so the whole page mirrors, and loses it again otherwise. A `dir` the page's own `<html>` carries is never touched.

<a id="property-auto-lang"></a>
### auto_lang: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_auto_lang(value)`, `is_auto_lang()`

When `true`, the root element's `lang` is the locale (`fr-CA` for `fr_CA`) and follows it, which is what `:lang()`, the choice of CJK glyph forms and the fallback fonts read. Turn it off to keep the `lang` the page was written with.

<a id="property-bind-poll"></a>
### bind_poll: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_bind_poll(value)`, `is_bind_poll()`

**Experimental:** this property may be changed or removed in future versions.

When `true`, every data binding is evaluated every frame and compared with its last result, so the model can change without [`notify_changed`](#method-notify-changed). Only differences are written, but the evaluations themselves cost a little per binding per frame; leave it off for large pages and announce changes instead.

<a id="property-bind-preview"></a>
### bind_preview: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_bind_preview(value)`, `is_bind_preview()`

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

Accessors: `set_color_vision_correction(value)`, `is_color_vision_correction()`

**Experimental:** this property may be changed or removed in future versions.

With a deficiency chosen in [`color_vision`](#property-color-vision), daltonizes instead of simulating: the part of each color the deficiency loses is moved into channels the viewer can tell apart.

<a id="property-contrast"></a>
### contrast: [ContrastPreference](HTML-CSS-UI-Class-HtmlView#enum-contrastpreference) = `0`

Accessors: `set_contrast(value)`, `get_contrast()`

What `prefers-contrast` answers. [`CONTRAST_AUTO`](#constant-contrast-auto) asks the project's theme variant first (`ThemeDB.theme_variant`: `high-contrast` or `low-contrast` in its name), then the project setting `html_ui/accessibility/contrast`, then the operating system's "increase contrast" setting (which answers `more`). Forced colors answer `custom`.

<a id="property-debug-draw"></a>
### debug_draw: [DebugDraw](HTML-CSS-UI-Class-HtmlView#enum-debugdraw)

Accessors: `set_debug_draw(value)`, `get_debug_draw()`

**Experimental:** this property may be changed or removed in future versions.

Tints what the view paints: [`DEBUG_DRAW_OVERDRAW`](#constant-debug-draw-overdraw) colors every painted area by how many layers cover it, [`DEBUG_DRAW_PAINT_FLASH`](#constant-debug-draw-paint-flash) flashes the regions an update recorded again.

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

How long the drag image takes, in milliseconds, to glide back when a drop is refused or canceled, or into the slot that took it. At `0.0` it is gone at once. [`HtmlDataTransfer.glide`](HTML-CSS-UI-Class-HtmlDataTransfer#property-glide) sets it for one drag. While it glides back, the element keeps `:-godot-dragging`.

<a id="property-drag-pull"></a>
### drag_pull: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_drag_pull(value)`, `get_drag_pull()`

How far the drag image leans from the pointer to the middle of a slot that would take it, from `0.0` to `1.0`. [`HtmlDataTransfer.pull`](HTML-CSS-UI-Class-HtmlDataTransfer#property-pull) sets it for one drag.

<a id="property-drag-weight"></a>
### drag_weight: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_drag_weight(value)`, `get_drag_weight()`

How much the drag image trails the pointer and leans with its speed, from `0.0` to `1.0`. [`HtmlDataTransfer.weight`](HTML-CSS-UI-Class-HtmlDataTransfer#property-weight) sets it for one drag. Like [`drag_glide`](#property-drag-glide) and [`drag_pull`](#property-drag-pull), it does nothing for users who prefer less motion.

<a id="property-fit-content"></a>
### fit_content: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_fit_content(value)`, `is_fit_content()`

If `true` (the default), the view grows to the size of its content, as other containers do. Turn it off for a full-screen page.

<a id="property-focus-mode"></a>
### focus_mode: [FocusMode](https://docs.godotengine.org/en/stable/classes/class_control.html#enum-control-focusmode) = `2`

Accessors: `set_focus_mode(value)`, `get_focus_mode()`

Overrides the property of [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) with the same name; only its default differs here.

<a id="property-focus-on-click"></a>
### focus_on_click: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_focus_on_click(value)`, `is_focus_on_click()`

Whether clicking an element takes Godot focus for the view. A view whose `Control.focus_mode` is `Control.FOCUS_NONE` never takes it: its elements still get the click, quietly, as with any other [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) (a HUD of buttons that must not take the keyboard).

<a id="property-font-load-delay"></a>
### font_load_delay: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_font_load_delay(value)`, `get_font_load_delay()`

**Experimental:** this property may be changed or removed in future versions.

Milliseconds every `@font-face` font is held back (a debug setting). Faces load off the main thread ([ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) threaded loads, else a worker task) and the text that uses one is measured and drawn again when it arrives, and no other text is; at `0` that is as soon as the file is read, which on a local disk is a frame or two, and [`update_now`](#method-update-now) waits for it. With a delay (a slow disk, or a test, or the project setting `html_ui/debug/font_load_delay`) the periods run as in Chrome: text set in a face that is not there is invisible for `font-display: block` (and `auto`) for 3 s and for `fallback` and `optional` for 100 ms, in the fallback font after that and with `swap` from the start; the font swaps in when it arrives, except for `fallback` after 3 s and `optional` after 100 ms.

<a id="property-forced-colors"></a>
### forced_colors: [ForcedColors](HTML-CSS-UI-Class-HtmlView#enum-forcedcolors) = `0`

Accessors: `set_forced_colors(value)`, `get_forced_colors()`

Forced colors mode (`forced-colors: active`): the page's colors are replaced by a small system palette, as Windows High Contrast does (CSS Color Adjust Module Level 1). Text becomes `CanvasText` (`LinkText` on links, `GrayText` when disabled, `ButtonText` and `FieldText` on controls), backgrounds become `Canvas` (`ButtonFace`, `Field`) keeping their alpha, borders and outlines take the text color, shadows and gradients are removed and `url()` images stay. An element with `forced-color-adjust: none` keeps its own colors; `preserve-parent-color` keeps only its text color. The palette is black on white in a light color scheme and white on black in a dark one. [`FORCED_COLORS_AUTO`](#constant-forced-colors-auto) asks the project setting `html_ui/accessibility/forced_colors` and means off when that is Auto. Native controls (the range track, the progress bar) keep their own look.

<a id="property-haptics-enabled"></a>
### haptics_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_haptics_enabled(value)`, `is_haptics_enabled()`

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

The deepest element nesting. Parsed nodes below it are left out and an insertion that would pass it fails. This also keeps a hostile page from running layout out of stack.

<a id="property-max-dom-nodes"></a>
### max_dom_nodes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `200000`

Accessors: `set_max_dom_nodes(value)`, `get_max_dom_nodes()`

The most live nodes (elements, text, comments) the page may hold. The parser stops at the cap, [`create_element`](#method-create-element) fails past it and bound lists and templates stop making rows; one warning says so. `0` is no limit. The default is the project setting `html_ui/limits/max_dom_nodes`, as for every limit below.

<a id="property-max-iframe-depth"></a>
### max_iframe_depth: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `3`

Accessors: `set_max_iframe_depth(value)`, `get_max_iframe_depth()`

How many `<iframe>`s may sit inside one another. A frame past it stays empty and one warning is printed.

<a id="property-max-image-dimension"></a>
### max_image_dimension: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `8192`

Accessors: `set_max_image_dimension(value)`, `get_max_image_dimension()`

The longest side, in pixels, of an image the page may use. A bigger one is treated as missing.

<a id="property-max-image-pixels"></a>
### max_image_pixels: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `33554432`

Accessors: `set_max_image_pixels(value)`, `get_max_image_pixels()`

The most pixels (width times height) an image the page may use can have. The default, 32 million (8192 x 4096), is 128 MB as RGBA8, so a single image cannot take a large share of video memory, as Chrome also refuses what it cannot hold. A bigger one is treated as missing, with one warning, and a PNG, JPEG, WebP, BMP, DDS, TGA, HDR, EXR or KTX one is refused from its header before any pixel is decoded. `0` means no limit. [`max_image_dimension`](#property-max-image-dimension) still limits the longest side.

<a id="property-max-images"></a>
### max_images: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `1024`

Accessors: `set_max_images(value)`, `get_max_images()`

How many different images the page may use. The same image used again costs nothing.

<a id="property-max-import-depth"></a>
### max_import_depth: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `8`

Accessors: `set_max_import_depth(value)`, `get_max_import_depth()`

How many `@import` levels deep sheets are followed. `0` turns `@import` off. A sheet that imports itself, directly or through another, is loaded once.

<a id="property-max-selector-complexity"></a>
### max_selector_complexity: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `256`

Accessors: `set_max_selector_complexity(value)`, `get_max_selector_complexity()`

The most simple selectors in one selector, counting those inside `:is()`, `:not()` and the like, and the whole parent selector each time a nested rule writes `&` (so `&:not(&:active)` counts its parent twice). A rule with a more complex selector is dropped. Applies to the sheets the view makes (`<style>`, [`add_stylesheet_string`](#method-add-stylesheet-string)); a [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet) resource is parsed with the project setting.

<a id="property-max-style-rules"></a>
### max_style_rules: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `50000`

Accessors: `set_max_style_rules(value)`, `get_max_style_rules()`

The most rules in one stylesheet, rules inside `@media` and nested rules included. The rest are dropped and the sheet's errors say so.

<a id="property-max-stylesheet-bytes"></a>
### max_stylesheet_bytes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `4194304`

Accessors: `set_max_stylesheet_bytes(value)`, `get_max_stylesheet_bytes()`

The largest source text of one stylesheet (`<style>`, `<link>`, `@import`, [`stylesheets`](#property-stylesheets), [`add_stylesheet_string`](#method-add-stylesheet-string)). A bigger one is not parsed or used.

<a id="property-max-svg-cache-bytes"></a>
### max_svg_cache_bytes: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `33554432`

Accessors: `set_max_svg_cache_bytes(value)`, `get_max_svg_cache_bytes()`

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

<a id="property-model-history-cap"></a>
### model_history_cap: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)

Accessors: `set_model_history_cap(value)`, `get_model_history_cap()`

**Experimental:** this property may be changed or removed in future versions.

How many entries the model history keeps (500 by default); the oldest are dropped and the state before the oldest left becomes the start.

<a id="property-model-history-enabled"></a>
### model_history_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `set_model_history(value)`, `is_model_history()`

**Experimental:** this property may be changed or removed in future versions.

Turns the model history on or off. While it is on, each [`notify_changed`](#method-notify-changed), [`notify_list_changed`](#method-notify-list-changed) and `changed` or `property_changed(name)` of a model the page reads becomes an entry of [`get_model_history`](#method-get-model-history) with the bindings it ran, the members of the model before and after, and the page line of each binding, and [`model_history_step`](#method-model-history-step) can put the model back in an earlier state. Turning it on makes the model's present state its start; turning it off forgets the entries. Off by default, and a view with it off pays one test of a pointer on a change. The DevTools `ModelHistory` domain and the editor's DevTools for a running game use it. The model's members are those of its script variables whose name does not start with an underscore, or the keys of a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) model; a model set on an element of its own is not followed.

<a id="property-mouse-passthrough-empty"></a>
### mouse_passthrough_empty: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_mouse_passthrough_empty(value)`, `is_mouse_passthrough_empty()`

When `true`, points over nothing but a transparent root or body let the mouse through to what is under the view (for HUDs).

<a id="property-mouse-text-selection"></a>
### mouse_text_selection: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_mouse_text_selection(value)`, `is_mouse_text_selection()`

If `true`, the mouse selects page text. Pressing on text and dragging selects from there to the pointer by character; a double click selects the word and dragging after it goes by word; a triple click selects the block (the text of one paragraph or list item), and dragging after it goes by block; Shift+click extends the selection from its fixed end; a click elsewhere ends it; and Ctrl+C (Cmd+C) copies it to the clipboard ([`get_selected_text`](#method-get-selected-text) returns the same text). The selection is drawn as a touch selection is, with the `::selection` background of its element or a translucent blue, and has no handles and no bar. The view scrolls when the pointer is held near the edge of the container the text is in.

`user-select` is honoured: `none` text is not selected (a child of it with `text` is), and a click on `all` text selects the whole element. Text in fields (which select their own), buttons, links and draggable elements is not selected by a press on it.

The page keeps every pointer and mouse event: they are raised as if the option were off, and a `mousedown` or `pointerdown` listener that calls `prevent_default()` keeps the press from selecting anything, as in a browser.

This is off by default because a game's interface is mostly not text to be selected: a press and a drag on a label, a panel or a heads-up display would start a selection and highlight what the page meant as a button or a handle for dragging. Turn it on for views that are documents, logs and chats. Touch screens have [`touch_text_selection`](#property-touch-text-selection) for the same job.

The default is the project setting `ProjectSettings.html_ui/gestures/mouse_text_selection`.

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

<a id="property-popups-leave-view"></a>
### popups_leave_view: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_popups_leave_view(value)`, `is_popups_leave_view()`

If `true`, a popup of the page's top layer may be drawn past the edge of the view: it is laid out against the viewport the view is in (the window, or the [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html); never less than the view itself) instead of against the view, so it flips and clamps at the edge of the screen and a small view does not cut it off. The popups are the lists of a `<select>` and a `<datalist>`, the date, time and colour pickers, the validation bubble, the context menu of a text field, the menus of a `<video>`'s controls, the tooltip of a `title`, and a `popover` (a menu, say) that is placed against an anchor with `position-anchor` or `position-area`. A `<dialog>`, a popover that is not placed against an anchor, and a fullscreen element stay in the view. `-godot-layer` in a style sheet decides it for one element: `viewport` or `view`; `auto` is the default described here.

While such a popup is open the view's own `Control.clip_contents` is off and the page is clipped to the view by its own paint. The pointer is sent to the view where a popup is, in the view's own coordinates (so `Control._has_point` is true over it), and a press on the game outside the view and the popup closes the popups, as a press on empty page does. A press on another [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) that takes the mouse reaches that control as usual. The popup is drawn inside whatever [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) clips its children above the view, such as a [ScrollContainer](https://docs.godotengine.org/en/stable/classes/class_scrollcontainer.html), and a view that is turned or skewed keeps its popups in the view. A view inside a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) (which is where an [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) draws) has that [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) for its viewport: its popups stay in the picture it makes. While a popup is open and the view moves or the viewport changes size, the popups are laid out again. Set it to `false` to keep every popup in the view.

<a id="property-raster-scale"></a>
### raster_scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_raster_scale(value)`, `get_raster_scale()`

The scale the page is drawn at, over the size of its layout.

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

Accessors: `set_report_text_overflow(value)`, `is_report_text_overflow()`

**Experimental:** this property may be changed or removed in future versions.

When `true`, every box whose text does not fit (see [`find_text_overflows`](#method-find-text-overflows)) gets a red outline, and a warning lists them when the set changes. For checking a layout against pseudolocalized or long translations.

<a id="property-sandbox"></a>
### sandbox: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_sandbox(value)`, `is_sandbox()`

For pages the game did not write (mods, downloads). Set [`allowed_roots`](#property-allowed-roots) to the mod's own folder.

**Files.** The page may read only inside [`allowed_roots`](#property-allowed-roots): a relative path with no document to be relative to is refused, and `-godot-stylebox`, `-godot-material` and `shader()`, which load any resource of the class (shader code included), are off. A file it names (`<img>`, `url()`, `<link>`, `@import`, `<iframe>`, `<video>`, sounds, `@font-face`) is read as plain bytes and decoded, never loaded as a Godot resource (a `.tres` or `.tscn` can carry a script that runs when it loads), and only of the types in [`sandbox_file_types`](#property-sandbox-file-types) (by default images `png jpg jpeg webp bmp svg`, fonts `ttf otf woff woff2`, sounds `wav ogg mp3`, video `ogv`, style sheets `css`, documents `html htm`). A `uid://` path, and a file that is only an import (`.import`, `.remap`, imported `.ctex` or `.fontdata`), is not followed: ship the source files of a mod, in `user://` or a folder next to the game.

**Calls.** A handler (`on:click="..."`) or binding (`{{ }}`, `bind:*`) of a sandboxed page cannot name an autoload or an engine singleton (`OS`, `Input`, `Engine`), cannot reach the game's scene with `%Name`, and may call only methods that its own view, component or model *script* defines (the engine's own methods of those objects, such as `call()`, `set()`, `queue_free()` or `get_tree()`, are not the page's), the methods of its own [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) and [HtmlElement](HTML-CSS-UI-Class-HtmlElement) objects, and the methods of plain values (`name.to_upper()`, `items.size()`). A method whose name starts with `_` is private: the page cannot call one, on its view, component or model, even though their script defines it (give it a name without the underscore). The engine still calls `_ready()` and the like, and scripts still call their own. It cannot call a method of any other object (give the page a method on its model that does what it needs, or list an autoload's method in [`sandbox_allowed_calls`](#property-sandbox-allowed-calls)), and it cannot pass a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) or [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) to a call. The page can still read properties and the members of its model.

It cannot find or make objects with the global functions an expression can call: `instance_from_id()`, `str_to_var()`, `bytes_to_var_with_objects()` and `var_to_bytes_with_objects()` are refused, and so are `seed()` and `randomize()`, which change what the game draws at random. The other functions (`max()`, `str()`, `typeof()`, `bytes_to_var()` without objects) work. An [HtmlElement](HTML-CSS-UI-Class-HtmlElement) or [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) method it calls (`set_model()`, `call()`, `set()`) takes only elements and events, objects that have a script (the game's own), plain values, and the singletons listed in [`sandbox_allowed_calls`](#property-sandbox-allowed-calls), never an engine singleton or a bare engine object. A [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) export of a component is not loaded from an attribute's text (a path), neither written in the page nor given as a String with `bind:attr`: pass the object with `bind:attr.name` from the model.

A call or file that is refused is reported once in the view's console (the Console panel of the DevTools) naming what was blocked and why, and the page carries on without it.

<a id="property-sandbox-allowed-calls"></a>
### sandbox_allowed_calls: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = `PackedStringArray()`

Accessors: `set_sandbox_allowed_calls(value)`, `get_sandbox_allowed_calls()`

The extra calls a [`sandbox`](#property-sandbox)ed page may make, empty by default. Each entry names an autoload or an engine singleton, as the page would write it: `"GameState"` lets the page call every method of that object, and `"GameState.add_coins"` lets it call that one method. A handler or binding such as `on:click="GameState.add_coins(5)"` then runs; any other call stays refused, with the console message. A name that is not an autoload or singleton at that moment (an autoload outside the running game, a node of the same name elsewhere) lists nothing.

Listing an object also lets the page name it and read its properties. Only the listed object is trusted: an object one of its methods returns is not, a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) or [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) is still never accepted as an argument, and `%Name` still reaches nothing. Prefer a method that does exactly one thing (`"GameState.add_coins"`) over a whole object, and never list `OS`, `Engine` or `Input` for a page you did not write. The default is the project setting `html_ui/security/sandbox_allowed_calls`. It has no effect while [`sandbox`](#property-sandbox) is off. A frame made by an `<iframe sandbox>` in a page that is not itself sandboxed does not inherit it.

<a id="property-sandbox-file-types"></a>
### sandbox_file_types: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = `PackedStringArray("png", "jpg", "jpeg", "webp", "bmp", "svg", "ttf", "otf", "woff", "woff2", "wav", "ogg", "mp3", "ogv", "css", "html", "htm")`

Accessors: `set_sandbox_file_types(value)`, `get_sandbox_file_types()`

The file extensions a [`sandbox`](#property-sandbox)ed page may load, in lower case without the dot (a `"*.png"` or `".PNG"` is read as `"png"`). The default is the plain file types: images, fonts, sounds, video, style sheets and documents. Remove an entry to narrow it (without `"css"` a mod cannot bring its own style sheet) or add one to widen it (add `"tga"` and the page can load a Targa image). A file of a listed type is still only read as bytes and decoded, never loaded as a Godot resource, so listing `"tres"` does not make a `.tres` run its script; it only lets the page name it, and nothing can decode it. A `uid://` path is refused whatever the list says. The default is the project setting `html_ui/security/sandbox_file_types`. It has no effect while [`sandbox`](#property-sandbox) is off.

<a id="property-script-handlers-enabled"></a>
### script_handlers_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_script_handlers_enabled(value)`, `is_script_handlers_enabled()`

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

Accessors: `set_sounds_enabled(value)`, `is_sounds_enabled()`

**Experimental:** this property may be changed or removed in future versions.

When `false`, the `-godot-sound-*` properties play nothing in this view; [`ui_sound_requested`](#signal-ui-sound-requested) is still emitted, so a game can route the sounds to its own audio.

<a id="property-stick-scroll-enabled"></a>
### stick_scroll_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_stick_scroll_enabled(value)`, `is_stick_scroll_enabled()`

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

Accessors: `set_title_tooltips(value)`, `is_title_tooltips()`

Whether an element with a `title` attribute shows it as a tooltip when the pointer rests on it for [`tooltip_delay`](#property-tooltip-delay) milliseconds. The tooltip is an internal element of the root in the top layer, `::-godot-tooltip` in a style sheet, anchored to the element (above it, flipping below or to the side when it does not fit) with a tail that points at it. Its default look reads the custom properties `--godot-tooltip-fill`, `--godot-tooltip-line`, `--godot-tooltip-ink` and `--godot-tooltip-radius` (set them on `:root`), and a page can restyle the box and its `::after` tail outright; `data-side` on it is `top`, `bottom`, `left` or `right`, the side of the element it ended up on. The nearest ancestor with a `title` decides, and an empty one cancels it. A press, a key or the wheel dismisses the tooltip until the pointer moves to another element. The title is translated like any attribute.

<a id="property-tooltip-delay"></a>
### tooltip_delay: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `500.0`

Accessors: `set_tooltip_delay(value)`, `get_tooltip_delay()`

Milliseconds the pointer rests on an element with a `title` before its tooltip shows. See [`title_tooltips`](#property-title-tooltips).

<a id="property-touch-text-selection"></a>
### touch_text_selection: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_touch_text_selection(value)`, `is_touch_text_selection()`

If `true`, a long press on page text selects the word under the finger, as a phone browser does. Two handles at the ends of the selection drag it (by character inside the first word, then word by word), the view scrolls when a handle is held near the edge of the container the text is in, and a small bar near the selection offers **Copy** (to the clipboard) and **Select All**. A tap elsewhere clears the selection. The finger that made the selection goes on extending it until it lifts.

The page sees the long press as `-godot-long-press` first and may cancel it, which leaves it its long press and selects nothing. When the text is selected there is no `contextmenu` and no click, the pointer is cancelled (`pointercancel`), and the touches on the handles and the bar never reach the page at all. Text in fields (which select their own), buttons, links, draggable elements and `user-select: none` is not selected by a long press, and keeps its long press. Selected text is painted with the `::selection` background of its element, or a translucent blue.

The default is the project setting `ProjectSettings.html_ui/gestures/touch_text_selection`.

<a id="property-typewriter-accept"></a>
### typewriter_accept: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_typewriter_accept(value)`, `is_typewriter_accept()`

When `true`, the accept action answers a typewriter that is still typing: `ui_accept` (Enter, Space, a pad's bottom face button), or `ui_html_typewriter_accept` when the project defines that action, does what [`advance_typewriters`](#method-advance-typewriters) does, and nothing else gets the press (the focused button is not also pressed). Once nothing is typing, accept is the page's again. A page that handles the `action` event itself and stops or cancels it keeps the press. Set `false` to call [`advance_typewriters`](#method-advance-typewriters) from your own input handling instead.

<a id="property-update-budget-ms"></a>
### update_budget_ms: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `1000`

Accessors: `set_update_budget_ms(value)`, `get_update_budget_ms()`

**Experimental:** this property may be changed or removed in future versions.

How long one update (style, layout, display list) may take, in milliseconds. When it runs over, the update stops, one warning is printed, the page stays on screen as it was last drawn (it is not interactive) and nothing runs again until the document, a stylesheet or the size changes. `0` is no limit.

<a id="property-user-agent-stylesheet"></a>
### user_agent_stylesheet: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_user_agent_stylesheet(value)`, `is_user_agent_stylesheet()`

Whether the browser-like default style sheet is used.

<a id="property-virtual-cursor-enabled"></a>
### virtual_cursor_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_virtual_cursor_enabled(value)`, `is_virtual_cursor_enabled()`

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

The view takes this text as the game's own, wherever it was read from, and a sheet can restyle, cover or hide anything in the page. Do not read a mod's `.css` file and pass it here: use [`HtmlMod.add_style_sheets`](HTML-CSS-UI-Class-HtmlMod#method-add-style-sheets).

<a id="method-advance-typewriters"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) advance_typewriters()

Answers the player's accept for every typewriter in the view, as [`HtmlElement.typewriter_advance`](HTML-CSS-UI-Class-HtmlElement#method-typewriter-advance) does for one: goes on at a wait, otherwise shows the rest of the text. The view calls it itself for the accept action (see [`typewriter_accept`](#property-typewriter-accept)). A typewriter nested in another one is answered through it: while the nested one is typing it is the one that takes the press, and the outer one goes on afterwards. Returns `true` when one of them did, so a game can use the same press for "next line" when none did.

<a id="method-announce"></a>
### void announce(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), assertive: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Has a screen reader say `text` (a score change, "Checkpoint reached"), whatever has focus. It is also emitted as [`accessibility_announced`](#signal-accessibility-announced) so a game can show it as a caption. It is made a live element of its own under the view's, which the screen reader hears when it appears (and which is removed again a moment later), so the same text twice is said twice; on AT-SPI the politeness reaches the screen reader as the event's detail. The flag is also passed on to the signal.

<a id="method-audit-accessibility"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] audit_accessibility()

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

Old name of [`HtmlUI.clear_fallback_fonts`](HTML-CSS-UI-Class-HtmlUI#method-clear-fallback-fonts).

<a id="method-clear-find"></a>
### void clear_find()

Ends the search: the highlights go away and [`find_changed`](#signal-find-changed) says there is no match.

<a id="method-clear-highlight"></a>
### void clear_highlight()

**Experimental:** this method may be changed or removed in future versions.

Takes the highlight (and the lighter hover highlight) away.

<a id="method-clear-hyphenation-dictionaries"></a>
### void clear_hyphenation_dictionaries() static

Old name of [`HtmlUI.clear_hyphenation_dictionaries`](HTML-CSS-UI-Class-HtmlUI#method-clear-hyphenation-dictionaries).

<a id="method-clear-model-history"></a>
### void clear_model_history()

**Experimental:** this method may be changed or removed in future versions.

Forgets the entries of the model history and takes the model's present state as its start. See [`model_history_enabled`](#property-model-history-enabled).

<a id="method-clear-players"></a>
### void clear_players()

Takes every player but the first away: their focus is dropped (each element gets `blur` and `focusout`), their pads go back to the first player, and the page has one focus again. Not allowed from a handler of another player's input.

<a id="method-clear-pool"></a>
### void clear_pool() static

Frees every view that [`release_to_pool`](#method-release-to-pool) is holding, for every page. A game that unloads a level calls it so the kept views do not outlive the pages they were made for. The engine calls it by itself when it shuts down.

<a id="method-clear-selection"></a>
### void clear_selection()

Ends a text selection made by touch (see [`touch_text_selection`](#property-touch-text-selection)): the highlight, the handles and the copy bar go. Does nothing when no text is selected.

<a id="method-clear-stylesheet-strings"></a>
### void clear_stylesheet_strings()

Removes every style sheet added with [`add_stylesheet_string`](#method-add-stylesheet-string).

<a id="method-compute-hdr-multiplier"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) compute_hdr_multiplier(paper_white_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), reference_nits: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), hdr_output: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static

Old name, kept until 2.0.

<a id="method-create-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) create_element(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Creates a detached element with the tag `tag` (for example `"div"`, or a component's hyphenated tag), which has no parent and is not in the page until [`HtmlElement.append_child`](HTML-CSS-UI-Class-HtmlElement#method-append-child) or [`HtmlElement.insert_before`](HTML-CSS-UI-Class-HtmlElement#method-insert-before) puts it there. An empty `tag` prints the error "An element needs a tag name." and returns `null`. A component's template is expanded when the element joins the page, so set its attributes first. An element that is never put in the page is destroyed when its last handle is gone.

<a id="method-dump-layout"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) dump_layout()

Old name, kept until 2.0.

<a id="method-edit-sheet-source"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) edit_sheet_source(sheet_index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Replaces the whole text of the style sheet at `sheet_index` (an index into the sheets in cascade order, see [`get_sheet_list`](#method-get-sheet-list)) with `text` and applies it to the page. For a `<style>` element, the text of the element is replaced. For a style sheet loaded from a file, the new text is kept while the view rebuilds its sheets, and the file itself is not written. Returns an empty string on success, or a message saying why nothing was changed, for example if the index is out of range or the sheet is not one this view owns.

<a id="method-ensure-input-actions"></a>
### void ensure_input_actions() static

Old name of [`HtmlUI.ensure_input_actions`](HTML-CSS-UI-Class-HtmlUI#method-ensure-input-actions).

<a id="method-find-next"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) find_next()

Makes the next match of the last [`find_text`](#method-find-text) the current one, wrapping from the last to the first, and returns its index. Returns `-1` when there is no search or no match.

<a id="method-find-previous"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) find_previous()

Makes the previous match of the last [`find_text`](#method-find-text) the current one, wrapping from the first to the last, and returns its index. Returns `-1` when there is no search or no match.

<a id="method-find-text"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) find_text(text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), case_sensitive: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Finds `text` in what the page shows, as a browser's find in page does, highlights every match (yellow, the current one orange, the text stays black) and goes to the first. Returns the number of matches. A match can run across inline elements (`bo<b>ld</b>` has "bold" in it) but not past a block, a `<br>` or an inline-block. Matching ignores case unless `case_sensitive` is `true`. Text under `display: none`, `visibility: hidden` or `content-visibility: hidden`, scripts, styles and the values of form controls are not searched. Text that is hidden but findable is: it is inside a closed `<details>`, under `hidden="until-found"`, or skipped by `content-visibility: auto`. When such a match becomes the current one the page reveals it as for [`scroll_to_fragment`](#method-scroll-to-fragment): every `hidden="until-found"` element around it gets a `beforematch` event and loses the attribute, the closed `<details>` around it open. The view then scrolls so the match is in the middle of it, unless it is in view already. The matches are looked for again after every layout. An empty `text` is [`clear_find`](#method-clear-find).

<a id="method-find-text-overflows"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] find_text_overflows() const

**Experimental:** this method may be changed or removed in future versions.

Returns the boxes whose text does not fit: each entry is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with `element` ([HtmlElement](HTML-CSS-UI-Class-HtmlElement)), `rect` ([Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), its border box in the view), `overflow` ([Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), how far the text goes past the right and bottom edges of the padding box) and `ellipsis` ([bool], the text is cut by `text-overflow: ellipsis`). A box is the limit of its text when it clips (`overflow` other than `visible`) or has a `width` or `height` of its own. Use it with pseudolocalization (project settings `internationalization/pseudolocalization`, with an expansion ratio) to find the layouts a longer translation breaks.

<a id="method-focus-next-element"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) focus_next_element(backward: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0)

Moves focus along the tab order. Returns `false` past either end. `player` is the player whose focus moves (see [`set_player_device`](#method-set-player-device)); the default is the first player, the keyboard and mouse.

<a id="method-format-currency"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_currency(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), currency: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "symbol", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Old name of [`HtmlUI.format_currency`](HTML-CSS-UI-Class-HtmlUI#method-format-currency).

<a id="method-format-date"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_date(unix_time: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "medium", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Old name of [`HtmlUI.format_date`](HTML-CSS-UI-Class-HtmlUI#method-format-date).

<a id="method-format-number"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_number(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Old name of [`HtmlUI.format_number`](HTML-CSS-UI-Class-HtmlUI#method-format-number).

<a id="method-format-percent"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_percent(fraction: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Old name of [`HtmlUI.format_percent`](HTML-CSS-UI-Class-HtmlUI#method-format-percent).

<a id="method-format-relative-time"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_relative_time(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), unit: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "long", numeric: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "always", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Old name of [`HtmlUI.format_relative_time`](HTML-CSS-UI-Class-HtmlUI#method-format-relative-time).

<a id="method-from-pool"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) from_pool(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

Returns a view of the page at `path` (a `.html` file), taken from the views that [`release_to_pool`](#method-release-to-pool) kept for it, or a new one when none is waiting. The view is not in the scene tree: set its model and size and add it, as for any new view.

A view that comes from the pool **equals** one made new for the same page and given the same model: the page's own text, attributes and classes, every style, the layout, what is drawn, animations and transitions (they start again from the first frame), the typewriter, bindings, console, sound state and every property. What is kept is the work that does not depend on the model: the parsed page, its style sheets and the layout the pipeline can reuse, so the view is made for a quarter less than a new one. Use it for views that are driven by their model alone and are made again and again, such as damage numbers, name tags, ghosts and pickups. See [`release_to_pool`](#method-release-to-pool) for the views the pool does not take.

If the page cannot be loaded, prints an error and returns a new, empty view.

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

<a id="method-get-async-image-decode"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_async_image_decode() const

Old name of the getter of [`async_image_decode`](#property-async-image-decode).

<a id="method-get-auto-direction"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_auto_direction() const

Old name of the getter of [`auto_direction`](#property-auto-direction).

<a id="method-get-auto-lang"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_auto_lang() const

Old name of the getter of [`auto_lang`](#property-auto-lang).

<a id="method-get-bind-poll"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_bind_poll() const

Old name of the getter of [`bind_poll`](#property-bind-poll).

<a id="method-get-bind-preview"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_bind_preview() const

Old name of the getter of [`bind_preview`](#property-bind-preview).

<a id="method-get-binding-stats"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_binding_stats() const

**Experimental:** this method may be changed or removed in future versions.

Counters of the data bindings, for tests and profiling: `bindings` (alive now), `evaluations`, `key_evaluations`, `dom_writes` (results that differed from the last one), `rows_created`, `rows_removed`, `rows_moved`, `rows_recycled` (rows of a `bind:virtual` list rebound to another item), `write_backs` (form values written into the model), `errors` and `flushes`. Four count what a change costs: `candidates` (bindings a notification looked at), `dep_tests` (dependencies compared against a changed path), `parses` (expressions parsed: bindings that read the same text share one) and `reconcile_hashes` (list keys hashed while a list was matched with its rows). They only count up.

<a id="method-get-body"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_body()

Returns the `<body>` element of the page, or `null` if the page has none.

<a id="method-get-color-vision-correction"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_color_vision_correction() const

Old name of the getter of [`color_vision_correction`](#property-color-vision-correction).

<a id="method-get-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_computed_style(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Old name of [`HtmlElement.get_computed_style`](HTML-CSS-UI-Class-HtmlElement#method-get-computed-style), taking the element as its first argument.

<a id="method-get-computed-styles"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_computed_styles(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Old name of [`HtmlElement.get_computed_styles`](HTML-CSS-UI-Class-HtmlElement#method-get-computed-styles), taking the element as its first argument.

<a id="method-get-content-minimum-size"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_content_minimum_size() const

Old name of the getter of [`fit_content`](#property-fit-content).

<a id="method-get-css-warnings"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] get_css_warnings()

**Experimental:** this method may be changed or removed in future versions.

Everything in the page's stylesheets and `style` attributes that the engine ignores, one dictionary each: `file` (the .css file, or the document for a `<style>` element or a style attribute), `line` and `column` (1-based), `kind` (`"unknown_property"`, `"invalid_value"`, `"invalid_selector"`, `"unsupported_at_rule"`, `"unknown_media_feature"` (a `@media` condition the engine cannot evaluate, so it is never true), `"missing-file"` (a `<link rel="stylesheet">` to a file that does not exist: the page is drawn without it), `"remote-file"` (a web address, `http:`, `https:` or `//`, that a `<link>`, `@import`, `url()` (a background, border, mask, list, cursor or `@font-face` file) or an `<img>`, `<source>`, `<video>`, `<audio>` or `<input type="image">` attribute names: nothing is fetched. One entry per address, at the first place found; a `data:` URI is fine) or `"syntax"`), `message`, `property`, `value`, `selector` and `severity`. The cascade drops exactly these declarations, so a property that is not listed has an effect. The last entries are the writes of [`HtmlElement.set_style`](HTML-CSS-UI-Class-HtmlElement#method-set-style) that were refused (an unknown property or a value that does not parse), at most the last 64, each with `"source": "script"` and no line or column (both `0`), because no text of the page holds them.

<a id="method-get-default-computed-properties"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_default_computed_properties(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Old name of [`HtmlElement.get_default_computed_properties`](HTML-CSS-UI-Class-HtmlElement#method-get-default-computed-properties), taking the element as its first argument.

<a id="method-get-device-player"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_device_player(device: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the player the joypad `device` belongs to: the one given by [`set_player_device`](#method-set-player-device), else `0` (the first player, who has the keyboard, the mouse and every pad nobody else holds).

<a id="method-get-document-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_document_element()

Returns the root element of the page, normally `<html>`, or `null` if the page has none.

<a id="method-get-element-at"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element_at(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Old name, kept until 2.0.

<a id="method-get-element-at-point"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element_at_point(point: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

The element under `point` (in the view's own coordinates, scroll applied), as `document.elementFromPoint()` answers, or `null` over nothing. It is the element a click at `point` would reach. Applies pending changes to the page first.

<a id="method-get-element-by-id"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element_by_id(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns the first element with the `id` attribute `id`, or `null` if there is none.

Elements from the markup of a confined mod (see [HtmlMod](HTML-CSS-UI-Class-HtmlMod)) are not found. To reach one, call [`HtmlElement.query_selector`](HTML-CSS-UI-Class-HtmlElement#method-query-selector) on the mod's component element.

<a id="method-get-env-variable"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_env_variable(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns what [`set_env_variable`](#method-set-env-variable) set for `name`, or an empty string.

<a id="method-get-find-current-index"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_find_current_index() const

The index of the current match, or `-1` when there is none.

<a id="method-get-find-match-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_find_match_count() const

The number of matches of the current search.

<a id="method-get-find-match-rects"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html)[] get_find_match_rects(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

The rectangles of a match in the view's coordinates as drawn, one for each line it is on. Empty for an index out of range and for a match whose text has no layout yet (a match is laid out when it becomes the current one).

<a id="method-get-focus-on-click"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_focus_on_click() const

Old name of the getter of [`focus_on_click`](#property-focus-on-click).

<a id="method-get-focused-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_focused_element(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0)

Returns the element that has focus in the page, or `null` if none has.

<a id="method-get-forced-state"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_forced_state() const

**Experimental:** this method may be changed or removed in future versions.

What [`set_forced_state`](#method-set-forced-state) holds, as `{hover, active, focus, node}` (`node` is -1 when nothing is held).

<a id="method-get-gamepad-family"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_gamepad_family() static

Old name of [`HtmlUI.get_gamepad_family`](HTML-CSS-UI-Class-HtmlUI#method-get-gamepad-family).

<a id="method-get-haptics-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_haptics_enabled() const

Old name of the getter of [`haptics_enabled`](#property-haptics-enabled).

<a id="method-get-hdr-multiplier"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_hdr_multiplier() const

**Experimental:** this method may be changed or removed in future versions.

The factor the page is scaled by now. It is [`paper_white`](#property-paper-white) over the window's reference luminance while the window's HDR output is on and this view is drawn in a HDR 2D viewport (`Viewport.use_hdr_2d`), and exactly `1.0` otherwise, so an SDR display, an SDR viewport and a view inside the [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) of an [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) are drawn as they always were.

<a id="method-get-inherited-declarations"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_inherited_declarations(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Old name of [`HtmlElement.get_inherited_declarations`](HTML-CSS-UI-Class-HtmlElement#method-get-inherited-declarations), taking the element as its first argument.

<a id="method-get-input-device"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_input_device() static

Old name of [`HtmlUI.get_input_device`](HTML-CSS-UI-Class-HtmlUI#method-get-input-device).

<a id="method-get-malloc-memory-usage"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_malloc_memory_usage() static

Old name, kept until 2.0.

<a id="method-get-matched-declarations"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_matched_declarations(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Old name of [`HtmlElement.get_matched_declarations`](HTML-CSS-UI-Class-HtmlElement#method-get-matched-declarations), taking the element as its first argument.

<a id="method-get-model-history"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] get_model_history(since: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0) const

**Experimental:** this method may be changed or removed in future versions.

The entries of the model history with a `seq` above `since`, oldest first. Each is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html): `seq` (counts up for the life of the view), `kind` (the name of the call: `"notify_changed"`, `"notify_list_changed"`, `"changed"` or `"property_changed"`), `detail` (the path, or the property's name), `time_ms` since the history was turned on, `frame`, `current` (the model was last put in this entry's state by a step), `changes` (the members of the model that differ from before: `name`, `before`, `after` as text) and `bindings` (what the change ran: `kind`, `element` as `tag#id.class`, `expression`, `where` as `file:line`, `before`, `after`, and `wrote`, whether the page changed). Empty while the history is off. See [`model_history_enabled`](#property-model-history-enabled).

<a id="method-get-model-history-state"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_model_history_state() const

**Experimental:** this method may be changed or removed in future versions.

`enabled`, `count`, `cap`, `live` (the model is as the last change left it: no step back is in force), `cursor` (the `seq` of the entry whose state the model was last put in; 0 is the start) and `first` and `last` (`seq` of the oldest and the newest entry).

<a id="method-get-mouse-passthrough-empty"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_mouse_passthrough_empty() const

Old name of the getter of [`mouse_passthrough_empty`](#property-mouse-passthrough-empty).

<a id="method-get-mouse-text-selection"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_mouse_text_selection() const

Old name of the getter of [`mouse_text_selection`](#property-mouse-text-selection).

<a id="method-get-paint-stats"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_paint_stats() const

**Experimental:** this method may be changed or removed in future versions.

What the canvas painter holds, for profiling: `items` (canvas items alive under the view's own), `created`, `kept` and `freed` (of the last replay: items recorded, matched and left alone, and released), `rows` (rows of the shared data texture in use), `viewports` (the [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html)s of the offscreen viewports that layers drawn into one use: a blend mode, isolation, a 3D transform; `RenderingServer.viewport_set_measure_render_time` on them gives their GPU time), `full` (the last replay recorded everything) and `updates` (how many updates did work so far, so a caller can tell whether [`get_update_timings`](#method-get-update-timings) is from a new one). The offscreen work the page costs in every frame it is drawn: `clip_groups` (rounded clips drawn as canvas groups), `layer_groups` (layers with a filter, a mask or a material, each a canvas group), `opacity_groups` (faded layers that overlap, drawn as a group), `canvas_groups` (those three added) and `viewport_layers` (layers with a viewport of their own); `offscreen_passes` is `canvas_groups` plus `viewport_layers`. `shader_clips` and `folded_filters` count the rounded clips and the colour-only filters that need no group, because everything in them is drawn by one shader that applies them.

Why a change repainted more than it had to, counted since the view was made (take two reads and subtract). The display list is patched from the last one where it can be and built whole where it cannot: `incremental_builds` is the number of lists that were patched, `rebuild_reasons` a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with a count for each reason a list was built whole (every key is always there) and `last_rebuild_reason` the reason of the last list, an empty string when it was patched. The reasons: `no_list` (the first list, or one that was cleared), `cache_off`, `full_damage` (layout ran over the whole page, as a modal `<dialog>` makes it), `epoch_changed` (fonts, style sheets, the scale, the text rendering mode or something else the kept boxes cannot see changed), `font_size_animating` (a `font-size` transition or animation runs), `shader_pictures` (the list holds `shader()` pictures), `shader_picture_needed` (a change brought one), `root_changed`, `root_damaged` (layout rebuilt the root's whole subtree), `damage_too_large` (a laid out subtree of more than 2,048 boxes), `top_layer_changed`, `layer_active_changed`, `cull_changed` (culling of far boxes started or stopped), `env_unknown` (a chunk to be painted again was kept for another environment than the one above it holds), `context_3d_changed` and `context_3d_detached` (an element joined or left a 3D rendering context, or its context has no chunk), `fixed_changed`, `fixed_appeared` and `fixed_descendant` (an element became fixed or stopped being it, or a box to be painted again holds a fixed one), and `follow_up_unsettled` (changes kept moving what they reach up the tree past the last round).

`replay_reasons` and `last_replay_reason` say the same of the painter: how each list became canvas items. `untouched` changed no item, `fast_path` set only the buckets, clips and layers of the chunks that changed in place; any other key is why it went the long way (the specs of the whole list made again and matched with the canvas items): `no_chunks`, `not_ready`, `regroup`, `structure_changed`, `swap_failed`, `chunk_unmapped`, `container_unhashed`, `layer_not_patchable`, `clip_not_updatable`, `bucket_not_updatable`, or why every item was made again: `full_requested`, `full_new_canvas`, `full_out_of_rows`.

<a id="method-get-part-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_part_computed_style(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), part: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Old name of [`HtmlElement.get_part_computed_style`](HTML-CSS-UI-Class-HtmlElement#method-get-part-computed-style), taking the element as its first argument.

<a id="method-get-player-device"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_player_device(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the joypad device `player` was given by [`set_player_device`](#method-set-player-device), or `-1` for none.

<a id="method-get-player-focused-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_player_focused_element(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Old name, kept until 2.0.

<a id="method-get-players"></a>
### [PackedInt32Array](https://docs.godotengine.org/en/stable/classes/class_packedint32array.html) get_players() const

Returns the players from 1 up that this view has (see [`set_player_device`](#method-set-player-device)). Empty in a view for one player.

<a id="method-get-pool-idle-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_pool_idle_count(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

Returns how many views of the page at `path` [`release_to_pool`](#method-release-to-pool) is holding now, waiting for [`from_pool`](#method-from-pool).

<a id="method-get-pool-refusal"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_pool_refusal() const

Returns why [`release_to_pool`](#method-release-to-pool) would not take this view, in words, or an empty string when it would. A view is refused when it is not idle, so that nothing of its use can reach the next one: it was given input (a pointer, a key or a touch); a script changed the page, added an event listener or a style sheet, holds an element or set a value the page keeps; an element has focus or is pressed, or the page or an element in it is scrolled; a dialog, a popover, a drag, a find, a view transition or a script animation is open; the view has children, a script, groups, metadata or something connected to its signals; or an update is running or ran over its budget. The page itself can be one the pool does not take: it has a form control, a `<video>`, `<audio>`, `<canvas>`, `<iframe>`, a `<godot-slot>` or a component. A view that was not made by [`from_pool`](#method-from-pool) is refused.

<a id="method-get-popups-leave-view"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_popups_leave_view() const

Old name of the getter of [`popups_leave_view`](#property-popups-leave-view).

<a id="method-get-registered-components"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_registered_components() static

The tags of every registered component.

<a id="method-get-report-text-overflow"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_report_text_overflow() const

Old name of the getter of [`report_text_overflow`](#property-report-text-overflow).

<a id="method-get-sandbox"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_sandbox() const

Old name of the getter of [`sandbox`](#property-sandbox).

<a id="method-get-script-handlers-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_script_handlers_enabled() const

Old name of the getter of [`script_handlers_enabled`](#property-script-handlers-enabled).

<a id="method-get-scroll-offset"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_scroll_offset() const

Returns how far the page is scrolled, in pixels, as the offset of its top-left corner.

<a id="method-get-selected-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_selected_text()

Returns the page text selected by touch (see [`touch_text_selection`](#property-touch-text-selection)), as the copy action puts it on the clipboard: the text of each block on its own line. Returns an empty string when nothing is selected. The text of fields, buttons and elements with `user-select: none` is never part of it.

<a id="method-get-sheet-list"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] get_sheet_list() const

**Experimental:** this method may be changed or removed in future versions.

Returns the author style sheets of the page in cascade order, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of dictionaries with the keys `sheet_index` (the index [`edit_sheet_source`](#method-edit-sheet-source) takes), `kind` (`"style"` for a `<style>` element, `"link"` for a file), `file`, `style_index` (the number of the `<style>` element, or `-1` for a file), and `text` (the current text of the sheet; left out for a sheet over 256 KiB).

<a id="method-get-sounds-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_sounds_enabled() const

Old name of the getter of [`sounds_enabled`](#property-sounds-enabled).

<a id="method-get-stick-scroll-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_stick_scroll_enabled() const

Old name of the getter of [`stick_scroll_enabled`](#property-stick-scroll-enabled).

<a id="method-get-theme-variants"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_theme_variants() const

Returns the names of the variants the page's own style sheets have rules for, sorted: the values of `[data-theme="name"]` selectors, and `dark`, `light`, `high-contrast` and `low-contrast` for `@media (prefers-color-scheme)` and `@media (prefers-contrast)`. `ThemeDB.get_theme_variants` lists them for every page on screen and every theme.

<a id="method-get-timeline-time"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_timeline_time() const

The time of the document timeline in milliseconds (the clock of [`HtmlAnimation.start_time`](HTML-CSS-UI-Class-HtmlAnimation#property-start-time)): the seconds the view has animated for, times 1000.

<a id="method-get-title-tooltips"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_title_tooltips() const

Old name of the getter of [`title_tooltips`](#property-title-tooltips).

<a id="method-get-touch-text-selection"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_touch_text_selection() const

Old name of the getter of [`touch_text_selection`](#property-touch-text-selection).

<a id="method-get-typewriter-accept"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_typewriter_accept() const

Old name of the getter of [`typewriter_accept`](#property-typewriter-accept).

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

`elements` and `boxes` in the DOM and the layout tree; `canvas_items` the view's painter has made and `recorded_items`, `kept_items` of the last paint (what was recorded again, what was kept); `display_ops` in the display list; `restyled_elements` the style engine computed (or shared) in that update; `laid_out`, `full_layout` and `relaid_boxes` (the block, flex and grid boxes laid out again, all of them after a full layout); `painted`; `incremental_layouts` and `full_layouts` since the view was made; `incremental_bails` (the layouts that started as partial ones, gave up and ran over the whole page, since the view was made) and `incremental_bail_reasons`, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with a count for each reason (every key is always there): `not_retained` (incremental layout is off, there is no layout to patch (the first layout of a page counts here), or it is of other styles), `viewport_flows` (the view's size changed on a page with vertical flows, skipped contents or `content-visibility: auto`), `dead_boxes` (dropped boxes outnumber the live ones, and a full layout compacts them), `counters` (CSS counters the partial layout cannot follow), `top_layer` (the top layer changed, or the page is in a state its boxes cannot follow), `split_groups` (inline elements split around blocks reach across siblings), `collapsed_tables` (the page has a table with collapsed borders), `no_owner` (a change reaches no box that could be rebuilt alone (the root, or nothing a box stands for)), `placed_apart_unconfined` (top layer or anchored boxes, and the change is not confined to parts of the page), `top_layer_in_region` (a part to be laid out holds a box of the top layer), `anchored_in_region` (it holds an anchored box), `anchor_in_region` (it holds the implicit anchor of an anchored box), `anchor_index_in_region` (it holds a box an anchored box can be placed by), `counters_rebuild` (the rebuilt part brought counters in, or changed what the rest of the page reads of them), `new_anchor_positioning` (a new box uses anchor positioning), `new_collapsed_table` (a new box is a table with collapsed borders), `split_groups_rebuild` (the rebuild made inline elements split around blocks), `new_anchor_outside` (a new anchor may be the one an anchored box elsewhere looks for), `frame_changed` (a positioned box came or went, or the page's own writing mode changed), `positioned_in_frame` (a positioned box inside another positioned box of a vertical flow), `relative_in_frame` (a relative offset that applies inside a box of another writing flow), `flow_turned` (the page stopped having a vertical flow), `soft_abort` (a box sized by its content came out so that another has to be laid out again), `placed_apart_not_done` (the parts did not settle on a page with top layer or anchored boxes), `summary_guard` (a box answered from a summary was not laid out again (a safety check)); `restyled_elements_total` (the elements the style engine computed, all updates) and `sheet_rebuilds` (how often the page's style sheets were collected again, each of which restyles every element) since the view was made; `soft_region_layouts` and `soft_region_climbs` since the view was made (edits that a box sized by its content held, laid out alone with its size, baselines and widths unchanged; and ones that came out another size and went on to the box above); `chunks_patched` (elements whose transform alone changed, which the last display list build moved in place instead of recording again), `shift_calls_total` and `shift_boxes_total` (the moves layout made to place boxes, and the boxes they visited, since the view was made), `boxes_built_total` and `boxes_dropped_total` (the boxes the builder made, and the ones it made and then dropped, since the view was made), `white_space_skipped_total` (white space between tags that got no box at all), `geometry_keeps` (elements that kept their boxes when only a size, margin, padding, border width, gap or flex factor changed) and `child_batches` (parents whose several changed children were each handled alone), `box_slot_bytes` (the memory of the box slots) and `dropped_box_lists`, `update_serial` (counts updates, so a graph can tell a new one from none) and `frame_draw_calls` (the whole frame's draw calls, all viewports: the rendering server does not count them per view). The computed styles the view holds, counted: `styled_elements` (elements that have one), `style_unique` (distinct style objects the elements point at), `style_instances` (every `ComputedStyle` held: `style_slots` in the style table, `style_table_copies` the style sharing table keeps and `style_animation_bases` animated elements keep) and `style_bytes` (their size). With [`debug_draw`](#property-debug-draw) set to [`DEBUG_DRAW_OVERDRAW`](#constant-debug-draw-overdraw) it also has `overdraw_max_layers`, `overdraw_average_layers`, `covered_area` and `overdrawn_area` (px squared, at 4 px cell resolution).

<a id="method-get-update-timings"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_update_timings() const

Old name, kept until 2.0.

<a id="method-get-user-agent-stylesheet"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_user_agent_stylesheet() const

Old name of the getter of [`user_agent_stylesheet`](#property-user-agent-stylesheet).

<a id="method-get-view-transition"></a>
### [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) get_view_transition() const

The view transition that is running, or `null`.

<a id="method-get-virtual-cursor-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_virtual_cursor_enabled() const

Old name of the getter of [`virtual_cursor_enabled`](#property-virtual-cursor-enabled).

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

Old name of [`HtmlUI.is_input_device_locked`](HTML-CSS-UI-Class-HtmlUI#method-is-input-device-locked).

<a id="method-is-manual-clock"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_manual_clock() const

Old name, kept until 2.0.

<a id="method-is-sound-reduced"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_sound_reduced() const

**Experimental:** this method may be changed or removed in future versions.

Whether the reduced-sound preference is on for this view: [`reduced_sound`](#property-reduced-sound), and for [`SOUNDS_AUTO`](#constant-sounds-auto) the project setting `html_ui/accessibility/reduced_sound`.

<a id="method-is-system-fonts-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_system_fonts_enabled() static

Old name of [`HtmlUI.is_system_fonts_enabled`](HTML-CSS-UI-Class-HtmlUI#method-is-system-fonts-enabled).

<a id="method-is-update-suspended"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_update_suspended() const

**Experimental:** this method may be changed or removed in future versions.

`true` while an update that ran over [`update_budget_ms`](#property-update-budget-ms) keeps the page as it was last drawn.

<a id="method-load-html-string"></a>
### void load_html_string(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Loads HTML text. Relative `<link href>` and `url()` values resolve against `base_path` (a `res://` path). A `#fragment` on the end of `base_path` is not part of the path: the view navigates to it (see [`scroll_to_fragment`](#method-scroll-to-fragment)) once the document is laid out.

When the page being left and the page coming both have `@view-transition { navigation: auto }`, the change is a view transition: the old page stays on screen until the new one is laid out, then they animate as with [`start_view_transition`](#method-start-view-transition). [`view_transition_started`](#signal-view-transition-started) gives the transition. Loading the same source again (a reload), and a page change made by hot reload, are not navigations.

A page change dispatches `pageswap` on the document element of the page being left, before it goes (the old state is captured after it, so a handler can give the element that leaves a `view-transition-name`), and `pagereveal` on the page that comes, after its first update. Both are [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent)s that do not bubble; [`HtmlEvent.view_transition`](HTML-CSS-UI-Class-HtmlEvent#property-view-transition) is the transition, or `null` when a page did not opt in. Add listeners on [`get_document_element`](#method-get-document-element) (for `pagereveal`, after this call and before the first update), or connect to [`html_event`](#signal-html-event). The transition's types are those of `@view-transition { navigation: auto; types: slide forwards }` on the page the event is for, and handlers can change them with [`HtmlViewTransition.types`](HTML-CSS-UI-Class-HtmlViewTransition#property-types). The first page loaded gets a `pagereveal` too, without a transition.

<a id="method-model-history-step"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) model_history_step(delta: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

**Experimental:** this method may be changed or removed in future versions.

Puts the model in the state `delta` entries from where it was last put (from the newest entry when no step is in force), and makes the page show it. `-1` goes back one change, `1` forward. The writes this makes are not history. `false` at either end, or when the history is off. See [`model_history_step_to`](#method-model-history-step-to).

<a id="method-model-history-step-to"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) model_history_step_to(seq: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

**Experimental:** this method may be changed or removed in future versions.

Puts the model in the state it was in after the entry `seq` of [`get_model_history`](#method-get-model-history) (`0`: when the history was turned on), and makes the page show it, so a bug can be looked at as it was after a particular change. It writes the members that differ back into the model (a script variable by `Object.set`, so an `@observable` setter runs, a key of a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) model), none of it recorded. Only members the model has as plain data come back: an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) member is copied deeply, an [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) member is the same object, and a value computed by a getter is not written. `false` when there is no such entry.

<a id="method-move-focus"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) move_focus(direction: [Direction](HTML-CSS-UI-Class-HtmlView#enum-direction), player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0)

Moves focus to the nearest focusable element in a [`Direction`](#enum-direction), or to the element the focused one's `nav-up`, `nav-down`, `nav-left` or `nav-right` names for it. `player` is the player whose focus moves (see [`set_player_device`](#method-set-player-device)); the default is the first player, the keyboard and mouse.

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
### void process_frame_for_test(msec: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Old name, kept until 2.0.

<a id="method-put-down"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) put_down()

**Experimental:** this method may be changed or removed in future versions.

Drops the element carried by [`pick_up`](#method-pick-up) on the current target. A target that does not accept the drag gets `dragleave` instead. Returns `false` when nothing is being carried.

<a id="method-query-selector"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) query_selector(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns the first element of the page, in document order, that matches the CSS selector `selectors`, or `null` if none does. Prints an error and returns `null` if `selectors` is not a valid selector.

Elements from the markup of a confined mod (see [HtmlMod](HTML-CSS-UI-Class-HtmlMod)) are not found. To reach them, query from the mod's component element.

<a id="method-query-selector-all"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] query_selector_all(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns every element of the page that matches the CSS selector `selectors`, in document order, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [HtmlElement](HTML-CSS-UI-Class-HtmlElement). The array is empty if none match. Prints an error and returns an empty array if `selectors` is not a valid selector.

Elements from the markup of a confined mod (see [HtmlMod](HTML-CSS-UI-Class-HtmlMod)) are not found. To reach them, query from the mod's component element.

<a id="method-register-component"></a>
### void register_component(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Registers the `.html` file at `html_path` as the component `tag` (lower case, with a hyphen). Every element with that tag, in every [HtmlView](HTML-CSS-UI-Class-HtmlView), gets the file's template instantiated inside it. The script is `script_path`, or a `.gd` or `.gdb` with the same base name beside the `.html`. Files in the project setting `html_ui/components/folder` register themselves.

<a id="method-register-component-source"></a>
### void register_component_source(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script: [Script](https://docs.godotengine.org/en/stable/classes/class_script.html) = null) static

Like [`register_component`](#method-register-component), with the template as text and the script as a resource.

<a id="method-register-property"></a>
### `Error` register_property(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), syntax: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), inherits: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), initial_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Registers a custom property from script, as `CSS.registerProperty()` does in a browser: the same effect as an `@property` rule with this `syntax`, `inherits` and `initial_value` (typed, animatable, inheriting as given). Leave `initial_value` `null` for none; the universal syntax `"*"` is the only one that may go without. A registration made here lasts as long as the view, survives a change of stylesheets, and wins over an `@property` rule of the same name.

Returns an empty string on success. On failure nothing is registered and the result is the error Chrome would throw, as `"Name: message"`: a `SyntaxError` (a name that does not start with `--`, a syntax that is not valid, a missing or unparsable initial value, an initial value that depends on its context such as `1em` or `var()`), or an `InvalidModificationError` when the name was already registered this way.

<a id="method-register-text-effect"></a>
### void register_text_effect(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), effect: [HtmlTextEffect](HTML-CSS-UI-Class-HtmlTextEffect))

**Experimental:** this method may be changed or removed in future versions.

Makes `-godot-text-effect: ``name``(1, 2)` run `effect` on every glyph of the element's text, every frame. The numbers are given to the effect as [`HtmlGlyphFx.args`](HTML-CSS-UI-Class-HtmlGlyphFx#property-args). A null `effect` removes it. Effects are per view.

<a id="method-release-to-pool"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) release_to_pool(max_idle: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 16)

Takes this view back for [`from_pool`](#method-from-pool), and returns `true`, when it is idle (see [`get_pool_refusal`](#method-get-pool-refusal)) and fewer than `max_idle` views of its page are waiting. The view leaves its parent, and goes back to what a new view of the page is: its model goes, the bindings put the page back as it was (rows, hidden elements, written text, attributes, classes and styles), animations and transitions are cancelled, the typewriter starts again, and the console, the sound state and every property are what a new view has. The view belongs to the pool after this returns `true`: do not use it, and do not free it.

Returns `false`, and leaves the view exactly as it was, when it is not idle, when the pool for its page is full, or when it was not made by [`from_pool`](#method-from-pool). Free the view as usual then.

```
var tag := HtmlView.from_pool("res://ui/name_tag.html")
tag.model = {"name": "Ada", "level": 7}
tag.size = Vector2(160, 40)
add_child(tag)
# ... later, when the tag is no longer needed:
if not tag.release_to_pool():
	tag.queue_free()
```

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
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) route_action(action: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), pressed: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, strength: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, echo: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0)

**Experimental:** this method may be changed or removed in future versions.

Routes an [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) action as if the player pressed or released it (the player `player`, see [`set_player_device`](#method-set-player-device); the event reaches the element that player has focused): an `action` (or `actionup`) event is dispatched at the focused element, else the top modal dialog, else the body, and bubbles. Handlers can be listeners or `on:action.ui_accept="_method"` attributes; [`HtmlEvent.stop_propagation`](HTML-CSS-UI-Class-HtmlEvent#method-stop-propagation) or [`HtmlEvent.prevent_default`](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default) marks it handled. What nothing handled runs the built-in behavior: starting a hold for an element with `hold-action`, closing a modal dialog for `ui_cancel`, clicking for the virtual cursor. Returns `true` when something handled it. Views route the actions of input events they receive on their own; call this to drive one from script.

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

<a id="method-set-content-minimum-size"></a>
### void set_content_minimum_size(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Old name of the setter of [`fit_content`](#property-fit-content).

<a id="method-set-emoji-font"></a>
### void set_emoji_font(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)) static

Old name of [`HtmlUI.set_emoji_font`](HTML-CSS-UI-Class-HtmlUI#method-set-emoji-font).

<a id="method-set-env-variable"></a>
### void set_env_variable(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets the variable `env(name)` reads, with CSS text such as `"24px"`; an empty `value` takes it away. `env()` works wherever `var()` does and takes a fallback: `env(safe-area-inset-top, 8px)`. The view fills in `safe-area-inset-top/right/bottom/left` from the display's safe area (cut-outs, rounded corners, a TV's overscan, as far as it overlaps this view; 0 on a desktop window), `titlebar-area-x/y/width/height` while the window extends into its title bar, and `keyboard-inset-top/right/bottom/left/width/height` while the on-screen keyboard is up. A variable set here wins over those, so a console's title-safe margin can be set by the game.

<a id="method-set-fallback-fonts"></a>
### void set_fallback_fonts(fonts: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)[], language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Old name of [`HtmlUI.set_fallback_fonts`](HTML-CSS-UI-Class-HtmlUI#method-set-fallback-fonts).

<a id="method-set-forced-state"></a>
### void set_forced_state(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), hover: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), active: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html), focus: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

**Experimental:** this method may be changed or removed in future versions.

Holds `:hover`, `:active` and `:focus` on `element`, as the browsers' dev tools do with their forced element state: `:hover` and `:active` on its ancestors too, and `:focus-within` for `:focus`. The pointer and the keyboard go on working. Only one element is held at a time, so calling this again, with a null element or with all three `false`, lets go of the last one (an element the pointer is really on stays hovered).

<a id="method-set-hyphenation-dictionary"></a>
### void set_hyphenation_dictionary(language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), patterns: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

Old name of [`HtmlUI.set_hyphenation_dictionary`](HTML-CSS-UI-Class-HtmlUI#method-set-hyphenation-dictionary).

<a id="method-set-input-device"></a>
### void set_input_device(device: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), gamepad_family: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "generic") static

Old name of [`HtmlUI.set_input_device`](HTML-CSS-UI-Class-HtmlUI#method-set-input-device).

<a id="method-set-input-device-locked"></a>
### void set_input_device_locked(locked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static

Old name of [`HtmlUI.set_input_device_locked`](HTML-CSS-UI-Class-HtmlUI#method-set-input-device-locked).

<a id="method-set-manual-clock"></a>
### void set_manual_clock(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Old name, kept until 2.0.

<a id="method-set-player-device"></a>
### void set_player_device(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), device: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Gives the joypad `device` (the device number of its [InputEventJoypadButton](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadbutton.html) and [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html) events) to `player`, a number from 1 to 7, so that two people can each move their own focus in one page. The player gets a focused element of its own, with its own `:focus` and `:focus-visible`, `focus`, `blur` and `action` events (see [`HtmlEvent.player`](HTML-CSS-UI-Class-HtmlEvent#property-player)), held directions that repeat, `data-shortcut`, `hold-action` and accept. Its pad no longer moves the first player's focus, and it works whether or not the view has Godot's focus. The first player (player `0`) is the keyboard, the mouse, touch and every pad nobody else holds, and works exactly as in a view with one player. A device that another player held goes to this one. `-1` takes the pad away and keeps the player's focus (use it before giving the pad to someone else; [`clear_players`](#method-clear-players) removes everyone).

The page can tell the players apart: an element a player has focused gets `data-focus-player` with the numbers of its players (`"1"`, or `"0 2"` for two on one element), the user agent rings each player in a colour of its own, and a panel with `data-player="1 2"` can only be entered by the players it lists. `<godot-input player="1">` shows the glyphs of that player's pad. A player starts with nothing focused: the first push of its pad focuses the first element it may have, or call [`set_player_focus`](#method-set-player-focus).

Not shared: the open picker of a `<select>` or context menu, the virtual cursor, stick scrolling, a text field's keyboard and IME, and drag and drop belong to the first player.

<a id="method-set-player-focus"></a>
### void set_player_focus(player: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Gives `player` the focus on `element` (with its ring showing), or takes it away when `element` is `null`. Player `0` is the same as [`HtmlElement.focus`](HTML-CSS-UI-Class-HtmlElement#method-focus).

<a id="method-set-scroll-offset"></a>
### void set_scroll_offset(offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Scrolls the page so that `offset` is the position of its top-left corner, in pixels. The offset is limited to the range the page can scroll.

<a id="method-set-system-fonts-enabled"></a>
### void set_system_fonts_enabled(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) static

Old name of [`HtmlUI.set_system_fonts_enabled`](HTML-CSS-UI-Class-HtmlUI#method-set-system-fonts-enabled).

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
