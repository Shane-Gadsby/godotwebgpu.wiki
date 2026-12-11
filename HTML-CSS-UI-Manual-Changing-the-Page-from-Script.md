In this tutorial you will build a leaderboard from an array of dictionaries: create the rows in script, filter and sort them, and update them when the data changes.

You will learn:

- how to find, create, change and remove elements with the `HtmlElement` API;
- how to build a list from data, and rebuild it;
- why `text_content` is the safe way to show text;
- how to keep the page a view of your game state.

![A leaderboard sorted by score, with the All filter chosen](images/html-ui/script-all.png)

## The idea

Keep the state of the game in variables (or an autoload, or a resource) and **write it into the page when it changes**. Do not read the game's state back out of the page. The page is a view of the data, the same way a `Label` is.

## 1. The page and the style

The page has a header with three filter buttons, an empty list, and two lines of text. The rows will come from the script.

`script/script.html`:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="script.css">
</head>
<body>
	<main class="screen">
		<header>
			<h1>Leaderboard</h1>
			<div class="filters">
				<button class="chip active" data-filter="all" on:click="_on_filter">All</button>
				<button class="chip" data-filter="friends" on:click="_on_filter">Friends</button>
				<button class="chip" data-filter="mine" on:click="_on_filter">Me</button>
			</div>
		</header>

		<ol id="rows" class="rows"></ol>
		<p id="empty" class="empty" hidden>Nobody here yet.</p>
		<p id="count" class="count"></p>
	</main>
</body>
</html>
```

`script/script.css`:

```css
html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
.screen { width: 30rem; margin: 0 auto; padding-top: 1.5rem; }
header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1rem; }
h1 { margin: 0; font-size: 1.5rem; }

.filters { display: flex; gap: 0.4rem; }
.chip { padding: 0.3rem 0.8rem; color: #b8c3e6; background: transparent; border: 2px solid #36426e; border-radius: 999px; }
.chip.active { color: #261a00; background: #ffb02e; border-color: #ffb02e; }

.rows { list-style: none; margin: 0; padding: 0; }
.row { display: flex; align-items: center; gap: 1rem; margin-bottom: 0.4rem; padding: 0.6rem 1rem; background: #1a2036; border: 2px solid #2a3560; border-radius: 0.5rem; }
.row.me { border-color: #ffb02e; }
.row .rank { width: 1.5rem; color: #8d9ac4; font-weight: bold; }
.row .name { flex: 1; }
.row .score { font-weight: bold; font-variant-numeric: tabular-nums; }

.empty, .count { color: #8d9ac4; }
[hidden] { display: none; }
```

`[hidden] { display: none; }` is there because the sample uses the `hidden` attribute to show and hide the "Nobody here yet" line.

## 2. The script

`script/script.gd`:

```gdscript
extends HtmlView

# The data. The page is only a view of it.
var scores := [
	{"name": "Rowan", "score": 12480, "friend": false, "me": true},
	{"name": "Ilse", "score": 15320, "friend": true, "me": false},
	{"name": "Dax", "score": 9800, "friend": true, "me": false},
	{"name": "Mika", "score": 18900, "friend": false, "me": false},
	{"name": "Oren <b>", "score": 7210, "friend": false, "me": false},
]
var filter := "all"


func _ready() -> void:
	_rebuild()


func _on_filter(event: HtmlEvent) -> void:
	var chip := event.current_target
	filter = chip.get_attribute("data-filter")
	# Move the "active" look to the chip that was pressed.
	for other in query_selector_all(".chip"):
		other.toggle_class("active", other.is_same(chip))
	_rebuild()


func _rebuild() -> void:
	var rows := get_element_by_id("rows")
	rows.inner_html = ""  # drops the old rows and their listeners in one go

	var shown: Array = scores.filter(func(s): return filter == "all" or (filter == "friends" and s.friend) or (filter == "mine" and s.me))
	shown.sort_custom(func(a, b): return a.score > b.score)

	var rank := 1
	for entry in shown:
		var row := create_element("li")
		row.add_class("row")
		row.toggle_class("me", entry.me)
		row.set_attribute("data-name", entry.name)

		# text_content never parses HTML, so a name like "Oren <b>" is shown as typed.
		var rank_el := create_element("span")
		rank_el.add_class("rank")
		rank_el.text_content = str(rank)
		var name_el := create_element("span")
		name_el.add_class("name")
		name_el.text_content = entry.name
		var score_el := create_element("span")
		score_el.add_class("score")
		score_el.text_content = str(entry.score)

		row.append_child(rank_el)
		row.append_child(name_el)
		row.append_child(score_el)
		rows.append_child(row)
		rank += 1

	# toggle the "hidden" attribute for the empty message
	var empty := get_element_by_id("empty")
	if shown.is_empty():
		empty.remove_attribute("hidden")
	else:
		empty.set_attribute("hidden", "")
	get_element_by_id("count").text_content = "%d of %d players" % [shown.size(), scores.size()]
```

Run it, and press **Friends**:

![The Friends filter: two rows](images/html-ui/script-friends.png)

## The `HtmlElement` API

An `HtmlElement` is a small handle: the view, the element's id inside it, and a generation counter. It is not the element itself, which has consequences:

- Keep a handle as long as you like. When the element is removed from the page the handle becomes invalid. `is_valid()` tells you. Calling other methods on an invalid handle prints an error and does nothing.
- Two handles to the same element are two different objects, so `a == b` is `false`. Use `a.is_same(b)`, as the script does to find the pressed chip, or compare an `id` or a `data-` attribute.
- Handles are `RefCounted`: store them in variables, arrays and dictionaries.

### Finding elements

```gdscript
var list := get_element_by_id("rows")             # or null
var first := query_selector(".row.me")            # the first match, or null
var chips := query_selector_all(".chip")          # an Array of HtmlElement
var inside := list.query_selector_all("li")       # search inside one element
var row := event.target.closest(".row")           # the nearest ancestor (or itself) that matches
```

Any CSS selector works. On the view they search the whole page, on an element they search inside it.

### Creating and arranging

```gdscript
var row := create_element("li")      # not in the page yet
row.add_class("row")
list.append_child(row)               # the last child
list.insert_before(row, other)       # before another child
row.remove()                         # out of the page; row and its children are now invalid
list.inner_html = ""                 # empty the container and drop its listeners
```

`append_child()` of an element that is already in the page moves it. That is how you reorder a list without rebuilding it.

### Reading and writing

| Member | Use |
| --- | --- |
| `text_content` | All the text inside. Setting it replaces the children with one text node |
| `inner_html`, `outer_html` | The contents as HTML. Setting `inner_html` parses a fragment |
| `get_attribute()`, `set_attribute()`, `has_attribute()`, `remove_attribute()` | Attributes as strings. A missing one reads as `""` |
| `add_class()`, `remove_class()`, `has_class()`, `toggle_class(name, force)` | The class list. `toggle_class("on", enabled)` sets it |
| `set_style(prop, value)` | An inline style. An empty value removes it |
| `get_computed_style(prop)` | The value after the cascade |
| `get_bounding_rect()` | A `Rect2` in the view's space |

> **Warning:** `inner_html` parses what you give it. Use `text_content` for anything a player typed or any text you did not write. The sample list has a player called `Oren <b>`, and it appears exactly like that on screen, tag and all, because the name goes in through `text_content`.

### Classes, not inline styles

Prefer a class for the look. A class keeps it in the CSS file, where a designer (or you, tomorrow) will look for it. Use `set_style()` for values that are numbers from the game, such as the width of a bar. In the sample the `me` class marks your own row, and `toggle_class("me", entry.me)` sets it from the data.

### Timing

Style and layout run once per frame, if something changed. Ten changes in a frame cost one layout. The exception is reading layout straight after a change: `get_bounding_rect()`, `focus()` or `scroll_into_view()` on an element you have only just created needs `update_now()` first.

## Building a list from data

The shape of `_rebuild()` is worth copying:

1. Empty the container: `rows.inner_html = ""`.
2. Compute what to show, from the data: filter, then sort.
3. For each item, create the elements, fill them with `text_content` and `set_attribute()`, and append them.
4. Update the things that depend on the whole list (an empty message, a count).

For a list of a few hundred rows that is fine, and the code is simple. [Performance tips](HTML-CSS-UI-Manual-Performance-Tips) has the numbers, and what to do for more: update the rows that changed, or keep a window of visible rows.

> **Tip:** To react to a click on a row without a listener on each one, put the listener on the list and use `event.target.closest(".row")`: see [Events and input](HTML-CSS-UI-Manual-Events-and-Input#event-delegation). The `data-name` attribute the sample puts on each row is what such a handler would read.

## What you learned

- Find with `get_element_by_id()` and `query_selector()`, create with `create_element()`, arrange with `append_child()` and `remove()`.
- `text_content` for text, classes for looks, `set_style()` for numbers.
- A page is a view of the data: rebuild or update it when the data changes.

## See also

- [Scripting](HTML-CSS-UI-Scripting#htmlelement), the full member list, and [Updating from game state](HTML-CSS-UI-Scripting#updating-from-game-state)
- Class reference: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), [HtmlView](HTML-CSS-UI-Class-HtmlView)
- [Components](HTML-CSS-UI-Manual-Components), for rows with their own behaviour
- [Manual index](HTML-CSS-UI-Manual)
