**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

A script handle to one element of an [HtmlView](HTML-CSS-UI-Class-HtmlView).

## Description

The same element always gives the same handle object while it is alive. Methods on a removed element print an error; the mutating ones ([`set_attribute`](#method-set-attribute), [`add_class`](#method-add-class), [`set_style`](#method-set-style) and similar) do nothing silently, so a timer that fires after its element was removed is harmless. [`get_children`](#method-get-children) and the sibling methods list elements only.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [value](#property-value) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [checked](#property-checked) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [text_content](#property-text-content) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [inner_html](#property-inner-html) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [outer_html](#property-outer-html) |  |

## Methods

| Returns | Method |
| --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_valid](#method-is-valid)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_same](#method-is-same)(other: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_tag_name](#method-get-tag-name)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_id](#method-get-id)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_attribute](#method-get-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_attribute](#method-set-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [remove_attribute](#method-remove-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_attribute](#method-has-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [add_class](#method-add-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [remove_class](#method-remove-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [toggle_class](#method-toggle-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), force: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_class](#method-has-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_style](#method-set-style)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_style](#method-get-style)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_computed_style](#method-get-computed-style)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_parent](#method-get-parent)() |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_children](#method-get-children)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_child_count](#method-get-child-count)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_first_child](#method-get-first-child)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_last_child](#method-get-last-child)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_next_sibling](#method-get-next-sibling)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_previous_sibling](#method-get-previous-sibling)() |
| void | [append_child](#method-append-child)(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| void | [insert_before](#method-insert-before)(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), reference: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| void | [remove](#method-remove)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [query_selector](#method-query-selector)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [query_selector_all](#method-query-selector-all)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [matches](#method-matches)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) | [get_component](#method-get-component)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [closest](#method-closest)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [add_event_listener](#method-add-event-listener)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [remove_event_listener](#method-remove-event-listener)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [dispatch_event](#method-dispatch-event)(event: [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent)) |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_bounding_rect](#method-get-bounding-rect)() |
| void | [focus](#method-focus)() |
| void | [blur](#method-blur)() |
| void | [click](#method-click)() |
| void | [scroll_into_view](#method-scroll-into-view)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_selected_text](#method-get-selected-text)() |
| [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | [get_selection_range](#method-get-selection-range)() |
| void | [set_selection_range](#method-set-selection-range)(start: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), end: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |

## Property Descriptions

<a id="property-value"></a>
### value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_value(value)`, `get_value()`

The live value of a form control. For `input` and `textarea` it is the text (and is also what the [code skip-lint]value[/code] attribute or the textarea's text content holds); for a range it is the sanitised number; for a `select` it is the value of the selected option. Setting it does not fire `input` or `change`.

<a id="property-checked"></a>
### checked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `set_checked(value)`, `is_checked()`

Whether a checkbox or radio button is checked. Checking a radio button unchecks the others of its group (same `name`, same form). Setting it does not fire events.

<a id="property-text-content"></a>
### text_content: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_text_content(value)`, `get_text_content()`

*No description.*

<a id="property-inner-html"></a>
### inner_html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_inner_html(value)`, `get_inner_html()`

*No description.*

<a id="property-outer-html"></a>
### outer_html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `get_outer_html()`

*No description.*

## Method Descriptions

<a id="method-is-valid"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_valid()

Returns `true` while the element is still in its view's document.

<a id="method-is-same"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_same(other: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Returns `true` if `other` is the same element.

<a id="method-get-tag-name"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_tag_name()

The lower-case tag name.

<a id="method-get-id"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_id()

The `id` attribute.

<a id="method-get-attribute"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-set-attribute"></a>
### void set_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-remove-attribute"></a>
### void remove_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-has-attribute"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-add-class"></a>
### void add_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-remove-class"></a>
### void remove_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-toggle-class"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) toggle_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), force: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Toggles a class, or forces it on or off. Returns whether the class is now present.

<a id="method-has-class"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-set-style"></a>
### void set_style(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets an inline style property; an empty value removes it.

<a id="method-get-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_style(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns an inline style property.

<a id="method-get-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_computed_style(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns the computed value serialised like `getComputedStyle()`. Runs a pending update first.

<a id="method-get-parent"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_parent()

*No description.*

<a id="method-get-children"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_children()

Child elements, as an `Array[HtmlElement](HTML-CSS-UI-Class-HtmlElement)`.

<a id="method-get-child-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_child_count()

*No description.*

<a id="method-get-first-child"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_first_child()

*No description.*

<a id="method-get-last-child"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_last_child()

*No description.*

<a id="method-get-next-sibling"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_next_sibling()

*No description.*

<a id="method-get-previous-sibling"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_previous_sibling()

*No description.*

<a id="method-append-child"></a>
### void append_child(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Moves `child` to the end of this element.

<a id="method-insert-before"></a>
### void insert_before(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), reference: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

*No description.*

<a id="method-remove"></a>
### void remove()

Removes the element and its descendants from the document. Handles to them become invalid.

<a id="method-query-selector"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) query_selector(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

The first descendant matching the selector, or `null`.

<a id="method-query-selector-all"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) query_selector_all(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-matches"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) matches(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-get-component"></a>
### [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) get_component()

The script instance of a component element, or `null` when the element is not a component or its component has no script.

<a id="method-closest"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) closest(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

*No description.*

<a id="method-add-event-listener"></a>
### void add_event_listener(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Adds a listener; the callable receives an [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) unless it takes no arguments.

<a id="method-remove-event-listener"></a>
### void remove_event_listener(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

*No description.*

<a id="method-dispatch-event"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) dispatch_event(event: [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent))

Dispatches an event; returns `false` if a listener called [`HtmlEvent.prevent_default`](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default).

<a id="method-get-bounding-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_bounding_rect()

The border box in the view, with scrolling applied. Runs a pending update first.

<a id="method-focus"></a>
### void focus()

Focuses the element if it can take focus.

<a id="method-blur"></a>
### void blur()

*No description.*

<a id="method-click"></a>
### void click()

Dispatches a click as the mouse would, including the default action.

<a id="method-scroll-into-view"></a>
### void scroll_into_view()

Scrolls the containers around the element until it is visible.

<a id="method-get-selected-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_selected_text()

The text selected in a text field (`input` or `textarea`), or an empty string.

<a id="method-get-selection-range"></a>
### [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) get_selection_range()

The selection of a text field as (start, end) character indices, like `selectionStart` and `selectionEnd`. Both are the caret position when nothing is selected.

<a id="method-set-selection-range"></a>
### void set_selection_range(start: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), end: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Selects the characters from `start` to `end` of a text field and puts the caret at `end`.

---
*Generated from `modules/html_ui/doc_classes/HtmlElement.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
