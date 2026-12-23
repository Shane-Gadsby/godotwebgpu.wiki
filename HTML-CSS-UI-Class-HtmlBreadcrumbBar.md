**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

The bar under an `.html` or `.css` text that shows where the caret is, as a trail of elements or rules. Editor only, internal.

## Description

Draws one clickable crumb for each element or rule that contains the caret, for example `html > body > div.card > p`. It is created and filled by [HtmlBreadcrumbs](HTML-CSS-UI-Class-HtmlBreadcrumbs) and is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_crumb_count](#method-get-crumb-count)() const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_crumb_rect](#method-get-crumb-rect)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_crumb_text](#method-get-crumb-text)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |

## Method Descriptions

<a id="method-get-crumb-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_crumb_count() const

Returns the number of crumbs the bar shows.

<a id="method-get-crumb-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_crumb_rect(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the rectangle of the crumb at `index`, in the coordinates of the bar. Returns an empty [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) if `index` is out of range.

<a id="method-get-crumb-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_crumb_text(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the text of the crumb at `index`. Returns an empty string if `index` is out of range.

---
*Generated from `modules/html_ui/doc_classes/HtmlBreadcrumbBar.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
