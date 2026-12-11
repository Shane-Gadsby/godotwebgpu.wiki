**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A `.html` file loaded as text.

## Description

An HTML document stored as a text resource. Assign it to [`HtmlView.document`](HTML-CSS-UI-Class-HtmlView#property-document); the view parses it and re-applies it whenever this resource changes, so editing or reloading the file updates open views.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [source](#property-source) | `""` |

## Property Descriptions

<a id="property-source"></a>
### source: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `set_source(value)`, `get_source()`

The HTML text. Setting it emits `Resource.changed`.

---
*Generated from `modules/html_ui/doc_classes/HtmlDocument.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
