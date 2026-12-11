**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

Shows an HTML document laid out and painted with CSS.

## Description

Loads an [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) (or a string), applies CSS, lays it out with the CSS box model, flexbox and grid, and draws it with the engine's canvas. Input becomes DOM events; `on:click="method"` attributes call `method(event)` (or `method()`, or `method(3, "text")` with the event last when the method takes one more) on the view's script, else on its scene owner. Child [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)s named like a `<godot-slot name="...">` are placed in that element; other child Controls are hidden. Gamepad actions `ui_up/down/left/right` move focus spatially and `ui_accept` clicks.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [content_minimum_size](#property-content-minimum-size) | `true` |
| [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) | [document](#property-document) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [focus_on_click](#property-focus-on-click) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [mouse_passthrough_empty](#property-mouse-passthrough-empty) | `true` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [script_handlers_enabled](#property-script-handlers-enabled) | `true` |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [stylesheets](#property-stylesheets) | `[]` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [user_agent_stylesheet](#property-user-agent-stylesheet) | `true` |

## Methods

| Returns | Method |
| --- | --- |
| void | [register_component](#method-register-component)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| void | [register_component_source](#method-register-component-source)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script: [Script](https://docs.godotengine.org/en/stable/classes/class_script.html) = null) static |
| void | [unregister_component](#method-unregister-component)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| void | [rescan_components](#method-rescan-components)() static |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_registered_components](#method-get-registered-components)() static |
| void | [load_html_string](#method-load-html-string)(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| void | [add_stylesheet_string](#method-add-stylesheet-string)(css: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [clear_stylesheet_strings](#method-clear-stylesheet-strings)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_document_element](#method-get-document-element)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_body](#method-get-body)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element_by_id](#method-get-element-by-id)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [query_selector](#method-query-selector)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [query_selector_all](#method-query-selector-all)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [create_element](#method-create-element)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_computed_style](#method-get-computed-style)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_matched_declarations](#method-get-matched-declarations)(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [dump_layout](#method-dump-layout)() |
| void | [update_now](#method-update-now)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_focused_element](#method-get-focused-element)() |
| void | [set_scroll_offset](#method-set-scroll-offset)(offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_scroll_offset](#method-get-scroll-offset)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [focus_next_element](#method-focus-next-element)(backward: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [move_focus](#method-move-focus)(direction: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |

## Signals

<a id="signal-html-event"></a>
### html_event(event: [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent))

Emitted for every dispatched event after DOM dispatch, unless a listener stopped its propagation.

## Enumerations

<a id="enum-direction"></a>
### enum Direction

- **DIR_UP** = `0`  
- **DIR_DOWN** = `1`  
- **DIR_LEFT** = `2`  
- **DIR_RIGHT** = `3`  

## Property Descriptions

<a id="property-content-minimum-size"></a>
### content_minimum_size: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_content_minimum_size(value)`, `get_content_minimum_size()`

When `true`, the view's minimum size follows its content: the narrowest width the page can take and the height it needs at that width, so a container grows the view to fit. When `false` the view keeps the size it is given and the page overflows (scrolls) like a browser window, which is what the parity harness needs.

<a id="property-document"></a>
### document: [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument)

Accessors: `set_document(value)`, `get_document()`

The document to show. Parsed synchronously when set.

<a id="property-focus-on-click"></a>
### focus_on_click: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_focus_on_click(value)`, `get_focus_on_click()`

Whether clicking an element takes Godot focus for the view.

<a id="property-mouse-passthrough-empty"></a>
### mouse_passthrough_empty: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_mouse_passthrough_empty(value)`, `get_mouse_passthrough_empty()`

When `true`, points over nothing but a transparent root or body let the mouse through to what is under the view (for HUDs).

<a id="property-script-handlers-enabled"></a>
### script_handlers_enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_script_handlers_enabled(value)`, `get_script_handlers_enabled()`

When `false`, `on:<type>="method"` attributes do nothing: no method is looked up and no warning is printed. The HTML UI editor turns this off in its preview, where clicking selects an element instead. Listeners added with `add_event_listener` still run.

<a id="property-stylesheets"></a>
### stylesheets: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) = `[]`

Accessors: `set_stylesheets(value)`, `get_stylesheets()`

Extra [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet)s, applied before the document's own.

<a id="property-user-agent-stylesheet"></a>
### user_agent_stylesheet: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_user_agent_stylesheet(value)`, `get_user_agent_stylesheet()`

Whether the browser-like default style sheet is used.

## Method Descriptions

<a id="method-register-component"></a>
### void register_component(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Registers the `.html` file at `html_path` as the component `tag` (lower case, with a hyphen). Every element with that tag, in every [HtmlView](HTML-CSS-UI-Class-HtmlView), gets the file's template instantiated inside it. The script is `script_path`, or a `.gd` or `.gdb` with the same base name beside the `.html`. Files in the project setting `html_ui/components/folder` register themselves.

<a id="method-register-component-source"></a>
### void register_component_source(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), script: [Script](https://docs.godotengine.org/en/stable/classes/class_script.html) = null) static

Like [`register_component`](#method-register-component), with the template as text and the script as a resource.

<a id="method-unregister-component"></a>
### void unregister_component(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

Forgets a component. Elements already expanded keep what they have.

<a id="method-rescan-components"></a>
### void rescan_components() static

Reads the components folder again (after adding a file while the game runs).

<a id="method-get-registered-components"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_registered_components() static

The tags of every registered component.

<a id="method-load-html-string"></a>
### void load_html_string(html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), base_path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Loads HTML text. Relative `<link href>` and `url()` values resolve against `base_path` (a `res://` path).

<a id="method-add-stylesheet-string"></a>
### void add_stylesheet_string(css: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-clear-stylesheet-strings"></a>
### void clear_stylesheet_strings()

*No description.*

<a id="method-get-document-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_document_element()

*No description.*

<a id="method-get-body"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_body()

*No description.*

<a id="method-get-element-by-id"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element_by_id(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-query-selector"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) query_selector(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-query-selector-all"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) query_selector_all(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-create-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) create_element(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Creates a detached element; add it with [`HtmlElement.append_child`](HTML-CSS-UI-Class-HtmlElement#method-append-child).

<a id="method-get-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_computed_style(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-get-matched-declarations"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_matched_declarations(element: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

The declarations that matched `element`, as dictionaries with `kind` ("link", "style", "inline" or "ua"), `selector`, `sheet_path`, `style_index`, `rule_index`, `property`, `value`, `important` and `overridden`.

<a id="method-dump-layout"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) dump_layout()

The laid-out boxes as `{viewport, boxes}`, for tests and tools.

<a id="method-update-now"></a>
### void update_now()

Runs style and layout now instead of at the end of the frame.

<a id="method-get-focused-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_focused_element()

*No description.*

<a id="method-set-scroll-offset"></a>
### void set_scroll_offset(offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

*No description.*

<a id="method-get-scroll-offset"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_scroll_offset()

*No description.*

<a id="method-focus-next-element"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) focus_next_element(backward: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Moves focus along the tab order. Returns `false` past either end.

<a id="method-move-focus"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) move_focus(direction: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Moves focus to the nearest focusable element in a [`Direction`](#enum-direction).

---
*Generated from `modules/html_ui/doc_classes/HtmlView.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
