**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A `.css` file loaded as text.

## Description

A CSS style sheet stored as a text resource. The source is parsed whenever it changes, and `Resource.changed` is emitted so every [HtmlView](HTML-CSS-UI-Class-HtmlView) using it re-applies it. Add sheets to [`HtmlView.stylesheets`](HTML-CSS-UI-Class-HtmlView#property-stylesheets) or reference them from the document with `<link rel="stylesheet" href="...">`.

The same sheet can style the native Controls: set it as `Theme.stylesheet` of a [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html) (the project theme, `gui/theme/custom`, for the whole project) and its type selectors, classes and states become theme items, so a page and the Controls around it share one source of style. In the other direction a page reads the theme's items as `var(--theme-Button-font_color)` (`--theme-<Type>-<item>`). In the editor a sheet opens as text in the script editor, and saving it updates every Theme and HtmlView that uses it, in the editor and in a running game.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [source](#property-source) | `""` |

## Methods

| Returns | Method |
| --- | --- |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_errors](#method-get-errors)() const |

## Property Descriptions

<a id="property-source"></a>
### source: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `set_source(value)`, `get_source()`

The CSS text.

## Method Descriptions

<a id="method-get-errors"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_errors() const

Returns the parse errors of the current source as `"line:col: message"` strings.

---
*Generated from `modules/html_ui/doc_classes/CssStyleSheet.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
