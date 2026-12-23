**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Keeps the breadcrumb trail of a code editor and places its [HtmlBreadcrumbBar](HTML-CSS-UI-Class-HtmlBreadcrumbBar). Editor only, internal.

## Description

Follows the caret of an `.html` or `.css` text and builds the trail of elements or rules that contain it from the outline of the analyzed document. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| [HtmlBreadcrumbBar](HTML-CSS-UI-Class-HtmlBreadcrumbBar) | [get_bar](#method-get-bar)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_trail_size](#method-get-trail-size)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_trail_text](#method-get-trail-text)() const |
| void | [select_crumb](#method-select-crumb)(trail_index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |

## Method Descriptions

<a id="method-get-bar"></a>
### [HtmlBreadcrumbBar](HTML-CSS-UI-Class-HtmlBreadcrumbBar) get_bar() const

Returns the [HtmlBreadcrumbBar](HTML-CSS-UI-Class-HtmlBreadcrumbBar) this node keeps, or `null` if the bar no longer exists.

<a id="method-get-trail-size"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_trail_size() const

Returns the number of items in the current trail.

<a id="method-get-trail-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_trail_text() const

Returns the trail as one string, with the items joined by `>` with a space on each side. Each item is shortened to at most 28 characters. Returns an empty string if there is no trail.

<a id="method-select-crumb"></a>
### void select_crumb(trail_index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Selects the element or rule of the trail item at `trail_index` in the code editor, with the caret at its start. Does nothing if `trail_index` is out of range, or if the document is out of date.

---
*Generated from `modules/html_ui/doc_classes/HtmlBreadcrumbs.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
