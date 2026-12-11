In this tutorial you will animate a screen from GDScript: a health bar driven by a `Tween`, menu entries that arrive one after another, a whole screen that fades in, and a toast that slides in and takes itself out.

You will learn:

- the three levers: class changes with CSS transitions, `Tween` on a number that you write into the page, and `Tween` on the view itself;
- how to stagger elements;
- why a new element needs a frame before it can transition;
- how to run code when a transition ends.

![A health bar tweened down to 25 percent, four entries that arrived, and a toast](images/html-ui/animate.png)

## Choosing the lever

| You want | Use | Why |
| --- | --- | --- |
| A hover, focus or toggle that eases | CSS `transition` on the element | No code. A class change from script is enough |
| Something that moves on its own | CSS `animation` and `@keyframes` | No code |
| A number that glides, such as a bar | `Tween.tween_method()` writing into the page | The number is yours: it may be a health value |
| Many elements one after another | A `Tween` adding a class to each | The CSS does the movement, the Tween does the timing |
| The whole screen fading or sliding | `Tween` on the view's `modulate` or `position` | `HtmlView` is a `Control` |

The CSS side is in [Styling and theming](HTML-CSS-UI-Manual-Styling-and-Theming#4-transitions-and-animations). This page is the script side.

## 1. The page and the style

`animate/animate.html`:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="animate.css">
</head>
<body>
	<main class="screen">
		<h1>Animating from script</h1>

		<section>
			<h2>A value tweened by a Tween</h2>
			<div class="bar"><div id="fill" class="fill"></div></div>
			<div class="buttons">
				<button class="btn" on:click="_on_damage">Take damage</button>
				<button class="btn" on:click="_on_heal">Heal</button>
			</div>
		</section>

		<section>
			<h2>Entries that arrive one after another</h2>
			<ul class="entries">
				<li class="entry">New game</li>
				<li class="entry">Continue</li>
				<li class="entry">Options</li>
				<li class="entry">Quit</li>
			</ul>
		</section>

		<button class="btn" on:click="_on_toast">Show a toast</button>
	</main>
</body>
</html>
```

`animate/animate.css`:

```css
html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
.screen { width: 30rem; margin: 0 auto; padding-top: 1.25rem; }
h1 { margin: 0 0 1rem; font-size: 1.4rem; }
h2 { margin: 1rem 0 0.5rem; font-size: 0.8rem; letter-spacing: 0.15em; text-transform: uppercase; color: #8d9ac4; }

.bar { height: 1.2rem; overflow: hidden; background: #0b1024; border: 2px solid #2a3560; border-radius: 999px; }
.fill { height: 100%; width: 100%; background: #22c55e; }
.fill.low { background: #e11d48; }
.buttons { display: flex; gap: 0.5rem; margin-top: 0.6rem; }

.btn { padding: 0.45rem 1rem; color: #eaf0ff; background: #232b47; border: 2px solid #36426e; border-radius: 0.4rem; }
.btn:hover { border-color: #ffb02e; }

/* The start state of an entry, and the transition that plays when the "in" class arrives. */
.entries { list-style: none; margin: 0 0 1rem; padding: 0; display: flex; gap: 0.5rem; }
.entry {
	padding: 0.5rem 0.9rem;
	background: #1a2036;
	border: 2px solid #36426e;
	border-radius: 0.4rem;
	opacity: 0;
	transform: translateY(1rem);
	transition: opacity 0.3s ease-out, transform 0.3s ease-out;
}
.entry.in { opacity: 1; transform: none; }

/* A toast: fixed to the bottom, slides up while "in". */
.toast {
	position: fixed;
	left: 50%;
	bottom: 1rem;
	margin-left: -6rem;
	width: 12rem;
	padding: 0.7rem 1rem;
	text-align: center;
	background: #ffb02e;
	color: #261a00;
	font-weight: bold;
	border-radius: 0.5rem;
	opacity: 0;
	transform: translateY(2rem);
	transition: opacity 0.25s ease-out, transform 0.25s ease-out;
}
.toast.in { opacity: 1; transform: none; }
```

The `.entry` rule is the start state: transparent, and moved down by 1 rem. `.entry.in` is the end state. The `transition` on `.entry` is what moves an entry from one to the other when `in` is added. `.toast` works the same way.

## 2. The script

`animate/animate.gd`:

```gdscript
extends HtmlView

var health := 100.0
var shown_health := 100.0


func _ready() -> void:
	# The view is a Control, so a Tween can fade the whole screen in.
	modulate.a = 0.0
	create_tween().tween_property(self, "modulate:a", 1.0, 0.4)

	# Stagger the entries: a Tween only has to add a class, and the CSS transition does the movement.
	var stagger := create_tween()
	for entry in query_selector_all(".entry"):
		stagger.tween_callback(entry.add_class.bind("in")).set_delay(0.08)


func _on_damage() -> void:
	_set_health(health - 25.0)


func _on_heal() -> void:
	_set_health(health + 25.0)


func _set_health(value: float) -> void:
	health = clampf(value, 0.0, 100.0)
	# tween_method calls a function with each in-between number, so any number can drive the page.
	var tween := create_tween().set_trans(Tween.TRANS_CUBIC).set_ease(Tween.EASE_OUT)
	tween.tween_method(_draw_health, shown_health, health, 0.4)


func _draw_health(value: float) -> void:
	shown_health = value
	var fill := get_element_by_id("fill")
	fill.set_style("width", "%.1f%%" % value)
	fill.toggle_class("low", value <= 30.0)


func _on_toast() -> void:
	var toast := create_element("div")
	toast.add_class("toast")
	toast.text_content = "Game saved"
	get_body().append_child(toast)

	# The element must be styled once in its start state, or there is nothing to transition from.
	await get_tree().process_frame
	toast.add_class("in")

	await get_tree().create_timer(1.5).timeout
	if not toast.is_valid():
		return  # the screen was left meanwhile
	toast.remove_class("in")
	# transitionend fires once per property, so take the element out on the first one.
	toast.add_event_listener("transitionend", func(_e: HtmlEvent) -> void:
		if toast.is_valid():
			toast.remove())
```

## How it works

### A Tween on the view

```gdscript
modulate.a = 0.0
create_tween().tween_property(self, "modulate:a", 1.0, 0.4)
```

`HtmlView` is a `Control`, so every property a `Tween` can animate on one works: `modulate`, `position`, `scale`, `rotation`. This fades the screen in. It is the cheapest way to move a whole screen, since the page itself does not change, and nothing is laid out again.

### A Tween on a number, written into the page

```gdscript
tween.tween_method(_draw_health, shown_health, health, 0.4)
```

`tween_method()` calls a function with every in-between value. `_draw_health()` turns the number into a width with `set_style("width", ...)` and toggles the `low` class under 30 percent. The tween is the animation, and the page only receives numbers, which is why it works for anything: a counter, a number that rolls up, a bar. The easing comes from the tween (`TRANS_CUBIC`, `EASE_OUT`).

> **Tip:** For a bar you could also write the final width once and let a CSS `transition: width 0.4s` do it. Use the Tween when the value should do more than move (a counter, a colour that depends on the number) or when you want a Tween's easing and chaining.

### Staggering with a class

```gdscript
for entry in query_selector_all(".entry"):
	stagger.tween_callback(entry.add_class.bind("in")).set_delay(0.08)
```

A `Tween` is a good clock. Each callback adds the class `in` to one entry, 0.08 seconds after the one before, and the CSS transition on `.entry` plays the fade and the rise. The tween never touches a style.

### A new element needs a frame

```gdscript
get_body().append_child(toast)
await get_tree().process_frame
toast.add_class("in")
```

A transition runs from one computed style to another. A new element has no earlier style, so if you add it and the class in the same frame, there is nothing to transition from and it simply appears. Waiting one frame lets it be styled once in its start state. That is a rule for anything you create from script and want to ease in.

### When it ends: `transitionend`

```gdscript
toast.remove_class("in")
toast.add_event_listener("transitionend", func(_e: HtmlEvent) -> void:
	if toast.is_valid():
		toast.remove())
```

`transitionend` fires when a transition finishes, once for each property that was changing. The toast fades `opacity` and moves `transform`, so it fires twice, and the guard (`is_valid()`) makes the second a no-op. `animationend` is the same for `@keyframes`.

> **Warning:** The timer is the game's, not the screen's. If the player leaves the screen while it runs, the view is freed and the toast handle becomes invalid, so the sample checks `is_valid()` after waiting. A `Timer` node that is a child of the view goes when the screen does, and needs no check.

> **Note:** `opacity` and `transform` are the properties to animate. They change what is drawn and never the layout. Animating `width`, `margin` or `top` lays out the page on every frame of the animation.

## What you learned

- Add a class and let a CSS transition do the movement, or write numbers from a `Tween`.
- `HtmlView` is a `Control`, so a `Tween` can fade or move the whole screen.
- A created element needs one frame in its start state before it can transition.
- `transitionend` and `animationend` tell you when it is over.

## See also

- [CSS Support](HTML-CSS-UI-CSS-Support#transitions-and-animations)
- [Performance tips](HTML-CSS-UI-Manual-Performance-Tips)
- Class reference: [HtmlElement.add_event_listener()](HTML-CSS-UI-Class-HtmlElement#method-add-event-listener), [HtmlElement.set_style()](HTML-CSS-UI-Class-HtmlElement#method-set-style)
- [Manual index](HTML-CSS-UI-Manual)
