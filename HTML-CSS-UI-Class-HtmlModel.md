**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

**Experimental:** this class may be changed or removed in future versions.

A model that tells the [HtmlView](HTML-CSS-UI-Class-HtmlView) pages that read it when one of its properties changes.

## Description

Extend it, mark the variables a page shows with [annotation @GDScript.@observable] (or put [annotation @GDScript.@observable] before `extends` to mark them all), and writing one updates the bindings that read it: no [`HtmlView.notify_changed`](HTML-CSS-UI-Class-HtmlView#method-notify-changed) call.

```
@observable
extends HtmlModel

var gold := 0
var items: Array = []

func earn(amount: int):
    gold += amount # {{ gold }} on the page updates

func pick_up(item):
    items.append(item)
    notify_property(&"items") # a change made in place is announced by hand
```

The setter the compiler makes for an [annotation @GDScript.@observable] variable stores the value and calls [`notify_property`](#method-notify-property) with the variable's name. Only the bindings that read that property are evaluated again, as with a narrow [`HtmlView.notify_changed`](HTML-CSS-UI-Class-HtmlView#method-notify-changed). A binding that reads a derived value (a property with a getter) or calls a method on the model is evaluated again on every announcement from that model, because it may read anything.

Rows are models too: when the items of a `bind:for` list extend [HtmlModel](HTML-CSS-UI-Class-HtmlModel), `items[3].count += 1` updates row 3 only.

An [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) changed in place cannot announce itself: assign a new one, or call [`notify_property`](#method-notify-property) with the variable's name after the change.

Any [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) with a `property_changed(name)` signal that is emitted with the property's name as its first argument works the same way, with or without this class. An object whose signal passes something else there is evaluated against every binding that reads it, as a `changed` signal is.

**Note:** In a debug build, [HtmlView](HTML-CSS-UI-Class-HtmlView) also evaluates a few bindings each frame and warns once, naming the page's line, when a value changed with nothing announced (the project setting `ProjectSettings.html_ui/debug/warn_unnotified_changes`).

## Methods

| Returns | Method |
| --- | --- |
| void | [notify_changed](#method-notify-changed)(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)) |
| void | [notify_property](#method-notify-property)(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)) |

## Signals

<a id="signal-property-changed"></a>
### property_changed(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html))

Emitted by [`notify_property`](#method-notify-property). An [HtmlView](HTML-CSS-UI-Class-HtmlView) that has a binding reading this model connects to it.

## Method Descriptions

<a id="method-notify-changed"></a>
### void notify_changed(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html))

Tells every page that reads this model that the property `name` changed: the bindings that read it are evaluated again. It emits [`property_changed`](#signal-property-changed). The setters made by [annotation @GDScript.@observable] call it.

<a id="method-notify-property"></a>
### void notify_property(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html))

Old name of [`notify_changed`](#method-notify-changed).

---
*Generated from `modules/html_ui/doc_classes/HtmlModel.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
