In this guide you will measure what an HTML UI costs on your own screens, and learn the few habits that keep it cheap.

You will learn:

- the cost of the things a game does to a page: rebuild a list, change one row, change one value;
- how to measure a screen yourself with a short script;
- the habits that matter, in the order they matter.

The [Performance](HTML-CSS-UI-Performance) page explains how a frame goes (style, layout, paint, and what is incremental) and has the module's own numbers. This page is the practical side.

## Measure first

A page that runs at the speed of your game needs nothing from this page. Measure before you change anything. This script builds a list of 300 rows and times the operations a game does to it. Put it on a screen with the page below, and run it with the scene (it prints and quits):

```html
<!DOCTYPE html>
<html><head><style>
body { margin: 0; font-family: sans-serif; }
.list { width: 400px; height: 500px; overflow: auto; }
.row { display: flex; gap: 8px; padding: 4px 8px; }
.row.hot { background: #ffb02e; }
.row .name { flex: 1; }
</style></head><body><div id="list" class="list"></div></body></html>
```

```gdscript
extends HtmlView

const ROWS := 300


func _fill() -> void:
	var list := get_element_by_id("list")
	list.inner_html = ""
	for i in ROWS:
		var row := create_element("div")
		row.add_class("row")
		var name_el := create_element("span")
		name_el.add_class("name")
		name_el.text_content = "Player %d" % i
		var score_el := create_element("span")
		score_el.text_content = str(i * 10)
		row.append_child(name_el)
		row.append_child(score_el)
		list.append_child(row)


func _time(label: String, callable: Callable, runs := 20) -> void:
	update_now()
	var start := Time.get_ticks_usec()
	for i in runs:
		callable.call()
		update_now()
	print("%-40s %8.3f ms per run" % [label, (Time.get_ticks_usec() - start) / 1000.0 / runs])


func _ready() -> void:
	await get_tree().process_frame
	_time("rebuild all %d rows" % ROWS, _fill)
	var rows := query_selector_all(".row")
	var counter := [0]
	_time("rewrite the text of every row", func():
		counter[0] += 1
		for r in rows:
			r.get_last_child().text_content = str(counter[0]))
	_time("toggle a class on one row", func(): rows[150].toggle_class("hot"))
	var hot := get_element_by_id("list")
	_time("set an inline style on one row", func(): rows[150].set_style("opacity", "0.9" if counter[0] % 2 == 0 else "1"))
	_time("re-read the rect of one row after a change", func():
		rows[150].toggle_class("hot")
		var r := rows[150].get_bounding_rect()
		r = rows[151].get_bounding_rect())
	get_tree().quit()
```

`update_now()` is in the timer, because style and layout are lazy: a change is only paid for when the frame (or an `update_now()`) runs them. The numbers below come from a release build of the editor on a desktop, run with `--headless`, and are for comparison only. Yours will differ, and a phone is several times slower.

| Operation | Time per run |
| --- | --- |
| Rebuild all 300 rows | 29 ms |
| Rewrite the text of all 300 rows | 32 ms |
| Toggle a class on one row | 0.4 ms |
| Set an inline style on one row | 0.03 ms |
| Change a row, then read the rectangle of it and the next | 0.25 ms |

Read the table as a ratio, not as a time. A change to **one** element costs hundreds of times less than a change to all of them, and rebuilding a list from scratch costs the same as touching every row of it. The module's own benchmark, a game screen of a HUD, an inventory and a list of 1,219 elements, measures 6.5 ms from scratch and 7 to 40 microseconds for a local edit.

## The habits

### 1. Change what changed

Update the page when the state changes, and only the part that changed. Do not rebuild a list to change one row, and do not rewrite every label every frame:

```gdscript
# Bad: every frame, every label.
func _process(_delta: float) -> void:
	for row in rows:
		row.text_content = str(score_of(row))

# Good: when a score changes, that row.
func _on_score_changed(player: int, score: int) -> void:
	rows[player].text_content = str(score)
```

A value that has not changed is a cheap write, but not a free one. Compare with the last value (`if score == last: return`) for something you must update every frame.

### 2. Cache your handles

Find an element once, in `_ready()`, and keep the `HtmlElement`. `query_selector()` per update is a search each time.

```gdscript
@onready var health_fill := get_element_by_id("health")
```

### 3. Animate `opacity` and `transform`

Both change what is drawn and never the layout. `width`, `height`, `margin` and `top` lay the page out on every frame of the animation. If a bar has to grow over time, a `transform: scaleX()` on a full width element is cheaper than `width`, and a slide is a `translate`, not a `left`.

Setting a bar's width from a script is fine. `set_style("width", "40%")` on the fill lays nothing out, as long as the fill is an ordinary block (not a flex or grid item, not floated), its parent's width does not come from its content, the fill is empty or holds one left-aligned line with `white-space: nowrap`, and `width` has no transition.

An element whose `transform` or `opacity` alone changes in a frame is moved in place: the engine changes its recorded layer and draws it again, without recording the page again. That holds for a leaf element in one plain layer, such as an `<img>` or a box with a background or a border radius, including an `<img>` with a drop-shadow outline.

### 4. Give changing things a fixed size

A change inside a box with a fixed pixel width and height is laid out inside that box and nothing else. Panels, slots and bars that change often should have one, so an edit in them does not lay out the page. A box that sizes to its content inside a parent that also sizes to its content can send the change up the whole chain.

### 5. Do not read layout straight after writing

`get_bounding_rect()` after a change forces a layout at that point. Batch the writes, call `update_now()` once, then read, as the last row of the table does:

```gdscript
# Two layouts:
a.toggle_class("big"); var ra := a.get_bounding_rect()
b.toggle_class("big"); var rb := b.get_bounding_rect()

# One:
a.toggle_class("big"); b.toggle_class("big")
update_now()
var ra := a.get_bounding_rect()
var rb := b.get_bounding_rect()
```

When nothing is pending, `get_bounding_rect()` and `get_computed_style()` run no update, so reading a rectangle every frame, for a marker that follows an element, costs the read and nothing else.

### 6. Keep long lists short

A few hundred rows are fine. For thousands, page the list, or keep a window of visible rows and rewrite their text as it scrolls. A list of 5,000 players is not a screen anyone reads.

### 7. Count the expensive paint

Large blurred `box-shadow`s, many gradients and big images are drawn as 2D canvas work. A few are free. Dozens of large ones on a phone are not. Keep them for the elements that need them.

A `filter` with no blur (colour functions, or `drop-shadow()` with a 0 blur radius, such as a 1 px outline round an icon) is drawn together with the other filtered elements around it, in about one GPU pass, as long as their pictures stay a few pixels apart. That holds even with other elements between them in paint order, so outlining every icon of a bar is cheap. An `<img>` whose filter is only `drop-shadow()`s with no blur needs no pass at all: it is drawn as the picture again in each shadow's colour, moved by the offsets, under the picture itself (16 draws of the image for a four shadow outline, batched with the page's other images). That holds for a loaded raster image with no border, background, `border-radius`, `mask`, blend mode or `opacity` of its own, under no scale or rotation, whose shadows after the first are opaque. At whole pixel offsets the picture is the same as the filter's, to rounding; at fractions of a pixel the edge pixels of the outline differ a little. A leading `brightness(0)` is allowed too: the picture is then drawn last as a black silhouette, so a locked icon with an outline needs no pass either. Text gets the same treatment: a block whose children are all plain text runs (no `text-shadow`, decoration or stroke, and no scale or rotation) with a `filter` of `drop-shadow()`s with no blur, such as a count with a 2 px outline, is drawn as shifted copies of its text, with no pass. A blur, a fade, a translucent later shadow, a background, a border or an inline element inside the text keeps the pass. The environment variable `GODOT_HTML_UI_IMG_SHADOW` turns this off when you want to compare: `0` for images and text, `img` for text only. A `blur()`, a drop shadow with a blur radius, `backdrop-filter` and `mask` still take a pass each.

### 8. One font file per weight you use

Each distinct family, weight and size is shaped and cached once. More weights means more to load and keep.

Give your pages the same `@font-face` rules, in the same order. A new view whose page repeats the last one's rules keeps every font the other views already resolved, so a themed popup can be made as often as you like. A page with different rules clears the shared font caches, and every view resolves its fonts again.

Use the same style sheets in every view of a game: the same linked files, `<style>` text, or `add_stylesheet_string()` text. Views with the same sheets, with no `@media`, `@layer`, `@scope`, `@container`, or `@counter-style` rule in them, parse them once and read one rule index, so making another view of the page (a ghost, a popup, a row of cards) styles it without registering the rules again. With `<style>` or string text, the views must also use the same page path. Editing one view's `<style>` gives that view its own copy. A new view is also styled once before its first frame, not twice. A sheet with `@media` rules gives each view its own index, as before.

### 9. Hide a closed panel instead of rebuilding it

A hidden view (`visible = false` on it or on a parent) does no update of its own. Model changes only mark its bindings: nothing is flushed, laid out or painted until it is shown again or you call `update_now()`. Keep a closed panel in the scene and pay nothing for it.

## On a phone and the web

The same code runs in the wasm export, and on a phone each cost is several times larger. The habits count for more there: fixed sizes, few elements changing at once, `transform` for movement. Test on the phone, with the page open in the editor's UI screen at 390 x 844 to see the layout, and on the device for the time.

## What you learned

- Measure with `update_now()` in a timer.
- Change one thing, not everything; cache handles; animate `transform` and `opacity`.
- Fixed-size boxes make edits local.

## See also

- [Performance](HTML-CSS-UI-Performance), how a frame goes and the module's numbers
- Class reference: [HtmlView.update_now()](HTML-CSS-UI-Class-HtmlView#method-update-now)
- [Animating from GDScript](HTML-CSS-UI-Manual-Animating-from-GDScript)
- [Manual index](HTML-CSS-UI-Manual)
