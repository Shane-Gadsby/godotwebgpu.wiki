**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A `.html` file loaded as text.

## Description

An HTML document stored as a text resource. Every `.html` file of the project loads as one (the resource's `Resource.resource_path` is the file), and so does one made in code. Assign it to [`HtmlView.document`](HTML-CSS-UI-Class-HtmlView#property-document); the view parses it and re-applies it whenever this resource changes, so editing the file in an editor, reimporting it, or setting [`source`](#property-source) from script updates every open view that shows it. Saving writes the text back as it is.

The document's path is the base of the page's relative addresses: `<link href>`, `<img src>` and `url()` resolve against the folder of the file, and a `res://` path always works. A document made in code has no path, so name its files with `res://` paths or load the text with [`HtmlView.load_html_string`](HTML-CSS-UI-Class-HtmlView#method-load-html-string), which takes a base path as its second argument. The document holds text only: it is not parsed until a view shows it, so a page with a mistake still loads and the mistake shows in [`HtmlView.get_css_warnings`](HTML-CSS-UI-Class-HtmlView#method-get-css-warnings) and the console; an empty source is an empty page.

```
var view := HtmlView.new()
view.document = preload("res://ui/menu.html")  # a file of the project
add_child(view)

var doc := HtmlDocument.new()
doc.source = "<h1 id='title'>Hello</h1>"  # a page made in code
view.document = doc
doc.source = "<h1 id='title'>Goodbye</h1>"  # every view that shows it updates
```

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [source](#property-source) | `""` |

## Property Descriptions

<a id="property-source"></a>
### source: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `set_source(value)`, `get_source()`

The HTML text, as read from the file (UTF-8). Setting it to the text it already holds does nothing; any other value emits `Resource.changed`, which makes every [HtmlView](HTML-CSS-UI-Class-HtmlView) that shows this document load the new text again. The page is made anew, so look elements up again after a change ([`HtmlElement.is_valid`](HTML-CSS-UI-Class-HtmlElement#method-is-valid) tells whether a handle you kept survived).

---
*Generated from `modules/html_ui/doc_classes/HtmlDocument.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
