In this tutorial you will write your own tag, `<inventory-slot>`, with attributes that work like properties, a place for content to go, styles that stay inside it, and a script of its own.

You will learn:

- how a component file becomes a tag;
- how attributes work as the component's properties;
- how slots decide where the content you write inside the tag goes;
- how scoped styles and `:host` work;
- how to make a component from script.

![Four inventory slots, two more added from script](images/html-ui/components.png)

## 1. The template

A component is an `.html` file whose name has a hyphen. Put it in `res://components/` and every `HtmlView` in the project knows the tag. The hyphen keeps your tags from ever clashing with a standard element.

`components/inventory-slot.html`:

```html
<style>
	:host {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		width: 6rem;
		padding: 0.5rem;
		color: #eaf0ff;
		background: #1a2036;
		border: 2px solid #36426e;
		border-radius: 0.5rem;
	}
	:host(:hover) { border-color: #8d9ac4; }
	:host(.selected) { border-color: #ffb02e; }

	.icon { height: 3rem; border-radius: 0.35rem; background: #0b1024; }
	.name { font-size: 0.85rem; font-weight: bold; }
	.count { font-size: 0.75rem; color: #8d9ac4; }
	.tip { font-size: 0.7rem; color: #8d9ac4; }
</style>
<div class="icon" on:click="_on_pick"></div>
<div class="name"><slot>Empty</slot></div>
<div class="count"></div>
<div class="tip"><slot name="tip"></slot></div>
```

- The `<style>` block is **scoped**: its rules only apply inside instances of this component, so `.icon` here does not touch an `.icon` anywhere else on the page.
- `:host` is the component element itself. `:host(.selected)` is the element when it has the class `selected`, `:host(:hover)` when the mouse is over it. A custom tag is `display: inline` by default, so most components start with `:host { display: flex }` or `block`.
- `<slot>` is where the content written between the tags goes. A plain `<slot>` takes everything without a `slot` attribute. Text inside it (here "Empty") is the fallback, shown when nothing was assigned.
- `<slot name="tip">` takes the children marked `slot="tip"`.
- `on:click="_on_pick"` in the template calls the component's script first.

## 2. The script

One instance of the script is made for each element. `components/inventory-slot.gd`, next to the template:

```gdscript
extends HtmlComponent


func _ready(el: HtmlElement) -> void:
	# The element's attributes are the component's properties. Read them once the template is in place.
	_show_count(el.get_attribute("count"))
	_show_colour(el.get_attribute("colour"))


func _attribute_changed(name: String, _old_value: String, new_value: String) -> void:
	match name:
		"count":
			_show_count(new_value)
		"colour":
			_show_colour(new_value)


func _on_pick(_event: HtmlEvent) -> void:
	host.toggle_class("selected")


func _show_count(value: String) -> void:
	host.query_selector(".count").text_content = "" if value == "" else "x" + value


func _show_colour(value: String) -> void:
	if value != "":
		host.query_selector(".icon").set_style("background", value)
```

The script can extend `RefCounted` or `HtmlComponent`. `HtmlComponent` adds `host`, the element the instance belongs to. All of these methods are optional:

| Method | Called |
| --- | --- |
| `_ready(el)` | Once, when the template and the slotted children are in place. Nested components are ready first |
| `_attribute_changed(name, old_value, new_value)` | After `set_attribute()` or `remove_attribute()` on the element. The old value is `""` if there was none |
| `_removed()` | When the element is removed or the page replaced |
| any `_on_something(event)` | When the template has `on:click="_on_something"` |

> **Note:** A sandboxed view (see [Mods that ship scripts](HTML-CSS-UI-Manual-Mods)) refuses a method whose name starts with `_`. Name a handler `on_something` there.

> **Note:** Only `set_attribute()` and `remove_attribute()` report changes to `_attribute_changed`. Changing `class` through `add_class()` does not.

## 3. Use it

`comp/comp.html` has four slots written out. The attributes `count` and `colour` are the component's properties, the text between the tags is the default slot, and the `<span slot="tip">` goes into the named one.

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<style>
		html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
		.screen { padding: 1.5rem; }
		h1 { margin: 0 0 1rem; font-size: 1.4rem; }
		.row { display: flex; gap: 0.75rem; align-items: flex-start; }
		button { margin-top: 1rem; padding: 0.5rem 1rem; color: #eaf0ff; background: #232b47; border: 2px solid #36426e; border-radius: 0.4rem; }
		button:hover { border-color: #ffb02e; }
	</style>
</head>
<body>
	<main class="screen">
		<h1>Backpack</h1>
		<div id="grid" class="row">
			<inventory-slot count="3" colour="#e11d48">Potion<span slot="tip">Restores 40 HP</span></inventory-slot>
			<inventory-slot count="1" colour="#3b82f6">Map</inventory-slot>
			<inventory-slot count="12" colour="#22c55e" class="selected">Herb<span slot="tip">Common</span></inventory-slot>
			<inventory-slot></inventory-slot>
		</div>
		<button on:click="_on_add">Add an item</button>
	</main>
</body>
</html>
```

The Potion shows both slots: its text ends up in the name line and its tip under the count. The Map has no tip, so that area stays empty. The last slot has no content at all, so the fallback "Empty" shows. The Herb starts with the class `selected`, which `:host(.selected)` draws as an orange border.

> **Tip:** The page's own rules win ties against the component's, which lets a screen restyle a component without editing it: `.sidebar inventory-slot { width: 4rem; }`.

## 4. Make one from script

Components expand when the element joins the page, so creating one works the way you would hope. `comp/comp.gd`:

```gdscript
extends HtmlView

var _items := [["Key", "#ffb02e", 1], ["Gem", "#a855f7", 5], ["Water", "#38bdf8", 2]]
var _next := 0


func _on_add() -> void:
	var item: Array = _items[_next % _items.size()]
	_next += 1

	var slot := create_element("inventory-slot")
	slot.set_attribute("count", str(item[2]))  # set the attributes first: the component's _ready sees them
	slot.set_attribute("colour", item[1])
	slot.text_content = item[0]
	get_element_by_id("grid").append_child(slot)  # the template is built, and _ready runs, here
```

The order matters. `set_attribute()` before `append_child()` means the component's `_ready()` sees the attributes. In the screenshot, **Add an item** was pressed twice, which added Key and Gem, and the Map's picture was clicked, which toggled `selected` through the component's own `_on_pick`.

If you change an attribute afterwards, `_attribute_changed` runs and the component updates itself.

## How it works

- There is no shadow DOM. The template's elements are ordinary children of the tag, so `query_selector()` and the page's CSS selectors see them. Scoping only affects the component's own `<style>`.
- The element's own children move into the template's `<slot>`. They are the same elements as before, so ids, handles and listeners stay valid. A child that no slot wants is removed.
- Children you slot in come from the page, so their `on:` handlers go to the screen's script. Handlers in the template go to the component's script first.
- `element.get_component()` returns the script instance of an element, or `null`.
- `@keyframes` names are global.

> **Warning:** In an export, nothing references the component files by path, so a project that exports only the scenes it uses leaves them out. Export all resources, or add `components/*` to the preset's include filters. See [Exporting to the web](HTML-CSS-UI-Manual-Exporting-to-the-Web).

Components run in a game, and in the editor only when the script is a `@tool`. Change the folder with the project setting `html_ui/components/folder`, or register a tag by hand with `HtmlView.register_component("inventory-slot", "res://ui/slot.html")`.

## What you learned

- A hyphenated `.html` file in `res://components/` is a tag, with a scoped `<style>` and `:host`.
- Attributes are the inputs, `<slot>` is where content goes, and a script beside it adds behaviour.
- Create one from script by setting the attributes, then appending.

## Component properties

The exported variables of a component script (`@export var max_hp := 3`, C# `[Export]`) are its properties. The
attribute of the same name in kebab-case (`max-hp`) sets one, converted to the variable's type, before `_ready()` and
again whenever the attribute changes. A plain `var` cannot be reached from the page.

- `int`, `float`, `String`, `StringName`, `NodePath`: the value. `bool`: `true`/`false`, `1`/`0`, `yes`/`no`,
  `on`/`off`, or the attribute with no value. `Color`: any CSS colour. An enum: its name or number.
- Vectors and `Rect2`: numbers separated by spaces or commas. `Array`, `Dictionary` and packed arrays: JSON. A
  `Resource`: its `res://` path (not in a sandboxed view).
- Removing the attribute puts the default back. A value that does not fit is one console problem.
- `bind:attr.name="expr"` passes the real value (an Array or a Resource, not its text). It arrives after `_ready()`, so
  react in the variable's `set` block or in `_attribute_changed()`, which runs after the variable is updated.
- The Inspector and the code completion list them.

## See also

- [Scripting](HTML-CSS-UI-Scripting#components)
- Class reference: [HtmlComponent](HTML-CSS-UI-Class-HtmlComponent), [HtmlView.register_component()](HTML-CSS-UI-Class-HtmlView#method-register-component), [HtmlElement.get_component()](HTML-CSS-UI-Class-HtmlElement#method-get-component)
- [Manual index](HTML-CSS-UI-Manual)
