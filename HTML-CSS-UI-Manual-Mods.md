# Mods that ship scripts

A mod is a folder, usually under `user://mods`, with a `mod.json` manifest. It can hold pages, style sheets,
components, and the scripts of both. HtmlMods finds and loads mods, and **you**, not the mod,
decide what its scripts may do.

```json
{
  "id": "dark-shop",
  "api": 1,
  "scripts": "sandboxed",
  "pages": { "shop": { "html": "shop.html", "script": "shop.gd" } },
  "components": { "card": { "html": "card.html", "script": "card.gd" } }
}
```

```gdscript
HtmlMods.set_source_script_policy("user://mods/workshop", HtmlMods.SCRIPTS_SANDBOXED)
HtmlMods.set_source_script_policy("res://official_mods", HtmlMods.SCRIPTS_FULL)
var mod := HtmlMods.load_mod("user://mods/workshop/dark-shop")
mod.load_page($HtmlView, "shop")
```

## The three policies

| Policy | What the mod's scripts get |
| --- | --- |
| `SCRIPTS_NONE` (default) | Nothing. They are not even compiled. |
| `SCRIPTS_SANDBOXED` | They run in GDScript's safe mode, with limits. |
| `SCRIPTS_FULL` | Everything your own code can do. Only for mods you wrote or reviewed. |

A mod that asks for `"sandboxed"` is run sandboxed even where your policy is `FULL`. A mod that asks for more
than the policy gives runs no script.

## Confined mods

A mod that does not get `SCRIPTS_FULL` is confined, whether it ships scripts or not.

- Its components are shown only in views with `sandbox` on.
- On a page of your own, the markup of its components is inert: `bind:`, `{{ }}`, and `on:` do nothing, links are not
  reported, and `for`, `popovertarget`, and submit buttons act only on the component's own elements. So it cannot read
  or call your model. Its own pages, loaded with `load_page()`, work as usual.
- Pass it what it should show in a `<slot>` or in attributes. What you write in a slot is still your markup.
- A sandboxed page, a mod's own included, cannot call a method whose name starts with `_`, so name the handlers in
  component templates `on_buy`, not `_on_buy`. Earlier builds of this fork allowed it.
- A sandboxed script shows values with `text_content` and listens with `add_event_listener()`. It may not set `on:`,
  `bind:`, `for`, `form`, `popovertarget`, or `href` on your elements.

A confined mod's markup places only its own components. To let it use one of yours, grant it before showing the mod's
page:

```gdscript
mod.grant_component("game-button")
```

The component then does what you wrote it to do, with the attributes the mod gives it.

Events from a confined mod's markup reach your handlers only when they are the player's input (pointer, mouse, touch,
key, wheel, focus, and gesture events), with the mod's component element as `target`. `change`, `input`,
`submit`, and the rest stop there. Give the mod an API to tell your game what was chosen. A confined mod's fields are
not part of your forms.

`mod.add_style_sheets(view)` adds the mod's `sheets` to a view of yours. For a confined mod the view needs
`sandbox` on.

What you pass to a sandboxed mod's component with `bind:attr.` arrives as copies of arrays and dictionaries;
objects, `Callable`, and `Signal` values arrive as `null`.

On your page a confined mod's component stays inside its own box. Its component element gets
`contain: layout style paint`, so nothing in it paints or is clicked outside it, `position: fixed` is fixed to the
component, and `z-index` counts inside it. An inline component is laid out as `inline-block`. The component's style
sheets apply inside it only, and on the component element they set size, padding, border, background, font, flex, grid,
and text properties, but nothing that moves it, stacks it, or paints outside it. They cannot set `min-*`,
`max-*`, or `vertical-align` there, and a table component element is laid out as a block. Position the component from your own
CSS. Its markup opens no popover over your page.

Your queries (`get_element_by_id()`, `query_selector()`) do not find the
elements of a confined mod, so a mod cannot take one of your ids. To read one, query from the mod's component element:

```gdscript
view.get_element_by_id("shop-card").query_selector("#price")
```

A sandboxed mod's script sets no `id`, `name`, `class`, or style on an element you wrote, and does not animate
one.

For a mod without `SCRIPTS_FULL`, the sheets that `add_style_sheets()` adds style only what the mod wrote inside its
own components, as its component sheets do: not your elements, and not the picker of a `<select>` the mod wrote. Their
`@keyframes` and `@font-face` rules lose to yours of the same name, they register no `@property`, and their `@layer`
names are their own. Nothing is confined while the view shows the mod's own page. Earlier builds of this fork let
these sheets style the whole view: if a mod themed your elements this way, link that sheet from your page yourself, if
you trust it.

The sheets of a `SCRIPTS_FULL` mod style the whole view and can restyle, cover, or hide anything, so add them only
where the mod may change how your page looks. Never read a mod's `.css` file and pass it to
`add_stylesheet_string()`: the view takes that text as your own.

To cap a confined component's size, give its element a `max-width` and `max-height` in your CSS, in pixels or
viewport units:

```css
shop-card {
    max-width: 320px;
    max-height: 40vh;
}
```

They limit the whole border box: the mod cannot override them, and its padding and borders are cut to fit. Without them
the component is as large as it asks.

The picker of a `<select>` the mod wrote opens over your page, so it and its options are styled by the built-in style
sheet and yours only, and inherit from where the component sits.

Your style sheets also style what is inside the component, so a mod that uses your class names looks like your game. A
sandboxed script cannot change the classes of the component element; it can set a `data-*` attribute and style it with
`:host([data-open])`.

## What a sandboxed script can do

It is ordinary GDScript (or braced GDScript) that knows nothing of the engine. A component script extends
`HtmlComponent` (or `RefCounted`), a page script `RefCounted`. It may use the built-in value types, math
functions, `print`, and the following of the three classes it is handed:

- `HtmlElement`: attributes, classes, text and inner HTML, styles, its own descendants (`query_selector()`,
  `get_children()`), form values, focus, event listeners, `animate()` and media `play()`/`pause()`.
- `HtmlEvent`: what the event carries (type, target, key, position and so on) and `stop_propagation()` and
  `prevent_default()`.
- `HtmlComponent`: `host`.

There is no `get_parent()`, `closest()` or sibling access, no `get_model()` or `get_component()`, no files,
resources, nodes, singletons, `load()` or `preload()`, and no method or property that is not listed.

```gdscript
extends HtmlComponent

var clicks := 0

func _ready(h: HtmlElement):
    h.add_event_listener("click", _on_click)

func _on_click(event: HtmlEvent):
    clicks += 1
    host.query_selector(".count").text_content = str(clicks)
```

Sandboxed scripts run only in views with sandbox on. The pages of a mod
always are.

## Giving a sandboxed mod an API

A sandboxed mod can use only what you hand it. Write a script with the methods and signals a mod may use, and grant an
instance of it:

```gdscript
# mod_api.gd, the game's.
extends RefCounted
signal gold_changed(amount)

func buy(id: String) -> bool:
    return Shop.buy(id) # Check `id`: treat every argument as hostile.
```

```gdscript
var mod := HtmlMods.load_mod("user://mods/dark-shop")
mod.grant("api", preload("res://mod_api.gd").new())
mod.load_page(view, "shop")
```

The mod's page or component script declares a variable of the same name:

```gdscript
var api

func buy(id):
    api.buy(id)
```

The mod gets a stand-in, not your object. It has the methods and signals your script declares, except those starting
with `_`, and no properties or engine methods. Arrays and dictionaries are copied both ways. An object your API
returns or emits arrives as `null` unless you have granted it to that mod too. A `Callable`, `Signal`, or `RID`
of yours arrives as `null`. `revoke("api")` takes the grant back at once, as `unload()` does. A method that uses
`await` returns `null` to the mod, so report its result with a signal.

Markup your method writes while the mod calls it is trusted as your own, so never put a string from the mod into it:
use `text_content`, not `inner_html`.

## What it stops and what it only limits

The sandbox is meant to **stop** a mod script from reaching outside: the engine, your scripts, files, the
network. It is built from allow lists, so what the engine gains later is refused until it is listed.

It only **limits** a mod that tries to hog the game. A mod that passes a limit has its scripts switched off, with one
error that says why (HtmlMod.is_disabled()); loading it again turns them
back on.

| Setting (**Html Ui > Mods > Sandbox**) | Limits |
| --- | --- |
| `max_script_size_kb` (128) | The size of a script file. |
| `instruction_budget` (4,000,000) | Loop turns and function calls in one call into a script. An endless loop ends here. |
| `frame_budget_msec` (8) | Time in a frame. 30 frames over it within 120 switch the mod off. |
| `frame_spike_msec` (100) | Time in one frame that switches the mod off at once. |
| `memory_limit_mb` (64) | What its variables hold, and what one call builds up. |
| `log_lines_per_second` (50) | Lines printed (also capped at 64 KiB a second). |

A call that would make a String over 4 Mi characters or a container over 1 Mi elements (`repeat`, `lpad`,
`format`, `resize`, `range`, `+`, and the like), or decompress more than 16 MiB, ends the function. Twenty
refused operations also switch the mod off. Each mod is timed on its own, also when another mod's call reaches it. A
sandboxed function ends at its first error in every build, release exports included, and `/ 0` on integers is an
error.

Containers that hold each other many times over cannot be compared, hashed, printed, or copied past 4 Mi elements in
one go: the operation gives up, which counts as a refused operation, and the function ends. A sandboxed script is
loaded from source only, never from a compiled `.gdc`. It does not compile when brackets and blocks nest more than
128 deep, an expression is more than 512 deep (one long `a + b + ...`), it has more than 256 inner classes, or the
initializers of its constants and variables add up to a depth of 4096. There are no RIDs in a sandboxed script: it
cannot name the `RID` type or turn an object into one.

These limits are not a guarantee. The memory figures are estimates of what the scripts hold, not what the process
uses. Compiling a script is not timed, only capped as above. A script error in a mod is printed each time it happens.
Run mods you do not trust at all, and want no risk from, with `SCRIPTS_NONE`.

On the web, `SCRIPTS_FULL` is refused unless `html_ui/mods/allow_full_on_web` is on. `SANDBOXED` works
there as everywhere.
