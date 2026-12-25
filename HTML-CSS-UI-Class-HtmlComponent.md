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

**Exported variables are the component's properties.** A variable the script exports (`@export var max_hp := 3`, or a C# member with `[Export]`) is set from the host's attribute of the same name, in kebab-case (`max-hp="5"`; a C# `MaxHp` is `max-hp` too), converted to the variable's type: [int], [float], [bool] (`"true"`, `"false"`, or the attribute with no value), [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) (any CSS colour), an enum by name, a vector as numbers separated by spaces (`offset="3 4.5"`), an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) as JSON, a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) as its `res://` path (not in a view with [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox) on, where the game passes the object with `bind:attr`). The variables are set before [`_ready`](#method--ready), and again when the attribute is set, changed or removed with [`HtmlElement.set_attribute`](HTML-CSS-UI-Class-HtmlElement#method-set-attribute) or [`HtmlElement.remove_attribute`](HTML-CSS-UI-Class-HtmlElement#method-remove-attribute); removing it puts back the value the variable had. A value that does not fit the type is one console problem at the attribute (file, line and column, what is wrong and what to write), and the variable keeps its value. A variable that is not exported cannot be set from a page. [`_attribute_changed`](#method--attribute-changed) still runs for every attribute and runs *after* the exported variable is updated, so a script written the old way, reading [`HtmlElement.get_attribute`](HTML-CSS-UI-Class-HtmlElement#method-get-attribute) itself, keeps working.

`bind:attr.max-hp="expr"` on the host gives the exported variable the *value* of the expression, not its text: an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) or any other object arrives as it is. The binding's first value arrives after [`_ready`](#method--ready). Such a value is not written to the attribute, and [`_attribute_changed`](#method--attribute-changed) is called with the attribute's name and two empty strings.

The designer's Inspector lists the selected component's exported variables as it lists a node's exports and writes them back as attributes; the language server completes them as attributes, with their types.

The UI screen's **Extract Component** command (the Element menu, and the right-click menus of the page and the element tree) makes a component of the selected element: it writes `<tag>.html` (the element's markup as written, after a `<link>` to the sheet), `<tag>.css` (the rules only that element uses) and a `<tag>.gd` stub with a method for each `on:` handler into the component folder (project setting `html_ui/components/folder`), and puts `<tag></tag>` in the page, as one undo step.

```
# Used in a page as <hp-bar value="0.5" tint="tomato"></hp-bar>, or <hp-bar bind:attr.value="player.hp"></hp-bar>.
extends HtmlComponent

@export var value := 0.0
@export var tint := Color.WHITE

func _attribute_changed(_name: String, _old: String, _new: String) -> void:
    host.notify_changed("")  # the variables hold the new values already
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

Called when [`HtmlElement.set_attribute`](HTML-CSS-UI-Class-HtmlElement#method-set-attribute) or [`HtmlElement.remove_attribute`](HTML-CSS-UI-Class-HtmlElement#method-remove-attribute) changes an attribute of the host, also when the attribute only appears or disappears (`<ui-x disabled>`: the old and new values are both `""`). The value is `""` when the attribute was absent. If the script exports a variable of that name, the variable already holds the new value.

<a id="method--ready"></a>
### void _ready(host: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) virtual

Called once the template and the slotted children are in place. Nested components are ready first.

<a id="method--removed"></a>
### void _removed() virtual

Called when the host is removed from the page or the page is replaced.

---
*Generated from `modules/html_ui/doc_classes/HtmlComponent.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
