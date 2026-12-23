**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Optional base class for the script of an HTML component.

## Description

A component is a piece of UI written once and used as its own tag. It is an `.html` template (with an optional `<style>` block) registered under a tag with a hyphen, `<inventory-slot>`, so it can never clash with a standard element. Every `.html` file in the folder named by the project setting `html_ui/components/folder` (`res://components/` by default) whose name has a hyphen is registered by its file name in every [HtmlView](HTML-CSS-UI-Class-HtmlView); [`HtmlView.register_component`](HTML-CSS-UI-Class-HtmlView#method-register-component) registers one by hand. When the page holds the tag, the template is put inside the element (there is no shadow DOM, so [`HtmlElement.query_selector`](HTML-CSS-UI-Class-HtmlElement#method-query-selector) and the page's selectors see it), the element's own children move into the template's `<slot>`, and `:host` in the template's style names the element.

The script, `name.gd` (or `.gdb`) beside `name.html`, is optional and gets one instance per element. It may extend [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) instead of this class: the engine calls [`_ready`](#method--ready), [`_attribute_changed`](#method--attribute-changed) and [`_removed`](#method--removed) on whatever the script defines, and all three are optional. Extending this class adds [`host`](#property-host). Do not declare `var host` yourself in a script that extends this class: that is a parse error, and the component loses its script (the view prints a warning). Inside the template, `on:click="method"` and `bind:` expressions use the component's script first.

```
# res://components/hp-bar.html:
#     <style> :host { display: block; height: 6px; } .fill { height: 100%; background: #62d26f; } </style>
#     <div class="fill" bind:style.width.%="percent()"></div>
# Used in a page as <hp-bar value="0.5"></hp-bar>.
extends HtmlComponent

var value := 0.0

func _ready(el: HtmlElement) -> void:
    value = float(el.get_attribute("value"))

func _attribute_changed(name: String, _old: String, new: String) -> void:
    if name == "value":
        value = float(new)
        host.notify_changed("")  # re-run the template's bindings

func percent() -> float:
    return value * 100.0
```

Attributes set from script before the element joins the page are seen by [`_ready`](#method--ready); [`_attribute_changed`](#method--attribute-changed) reports only [`HtmlElement.set_attribute`](HTML-CSS-UI-Class-HtmlElement#method-set-attribute) and [`HtmlElement.remove_attribute`](HTML-CSS-UI-Class-HtmlElement#method-remove-attribute), not a change of `class` made with [`HtmlElement.add_class`](HTML-CSS-UI-Class-HtmlElement#method-add-class). Component scripts run in a game, and in the editor only when they are `@tool`. An export must include the component's `.html`, script and `.css` files, because nothing references them by path.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [host](#property-host) |  |

## Methods

| Returns | Method |
| --- | --- |
| void | [_attribute_changed](#method--attribute-changed)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), old_value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), new_value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) virtual |
| void | [_ready](#method--ready)(host: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) virtual |
| void | [_removed](#method--removed)() virtual |

## Property Descriptions

<a id="property-host"></a>
### host: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)

Accessors: `set_host(value)`, `get_host()`

The element this instance belongs to, set before [`_ready`](#method--ready).

## Method Descriptions

<a id="method--attribute-changed"></a>
### void _attribute_changed(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), old_value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), new_value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) virtual

Called when [`HtmlElement.set_attribute`](HTML-CSS-UI-Class-HtmlElement#method-set-attribute) or [`HtmlElement.remove_attribute`](HTML-CSS-UI-Class-HtmlElement#method-remove-attribute) changes an attribute of the host. The value is `""` when the attribute was absent.

<a id="method--ready"></a>
### void _ready(host: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) virtual

Called once the template and the slotted children are in place. Nested components are ready first.

<a id="method--removed"></a>
### void _removed() virtual

Called when the host is removed from the page or the page is replaced.

---
*Generated from `modules/html_ui/doc_classes/HtmlComponent.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
