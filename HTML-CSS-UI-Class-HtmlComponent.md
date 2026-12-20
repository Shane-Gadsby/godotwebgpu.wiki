**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Optional base class for the script of an HTML component.

## Description

A component is an `.html` template registered under a tag with a hyphen (see [`HtmlView.register_component`](HTML-CSS-UI-Class-HtmlView#method-register-component)). Its script, `name.gd` beside `name.html`, gets one instance per element. It may extend [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) instead: the engine calls [`_ready`](#method--ready), [`_attribute_changed`](#method--attribute-changed) and [`_removed`](#method--removed) on whatever the script defines. Extending this class adds [`host`](#property-host).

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
