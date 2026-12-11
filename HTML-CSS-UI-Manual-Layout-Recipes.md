In this tutorial you will lay out the screens a game needs most: a HUD with something in each corner, an inventory grid, a settings list, a dialog over the game, and a screen that rearranges itself on a phone.

You will learn:

- grid areas, for putting things in the corners and the middle;
- `repeat(auto-fill, minmax(...))`, for a grid that fills whatever width it has;
- flex rows with a growing label, for lists of settings;
- a fixed overlay with a centred box, for dialogs;
- media queries (the size of the view) and container queries (the size of the box a component sits in), for adapting.

Each recipe is one page with a `<style>` block, so you can copy it into a file and open it. Put one in a screen as in [Your first HTML UI](HTML-CSS-UI-Manual-First-UI): an `HtmlView` as the root, anchored to the full rectangle, with the file in its `document` property.

> **Tip:** When a layout does not do what you expect, open the page in the editor's **UI** screen and click the element. It draws the margin, border and padding boxes over the preview. See [Debugging](HTML-CSS-UI-Manual-Debugging).

## Recipe 1: a HUD in four corners

![A HUD with health, score, a hotbar and prompts](images/html-ui/layout-hud.png)

A HUD sits over the game, so its page has no background of its own. The gradient on `html` here only stands in for your 3D scene.

```html
<!DOCTYPE html>
<html>
<head>
<style>
	/* The background stands in for your 3D scene. Delete it in a real game. */
	html { background: linear-gradient(#6f93bd, #3a5a3c 70%); }
	html, body { height: 100%; margin: 0; font-family: sans-serif; color: white; }

	.hud {
		box-sizing: border-box;
		height: 100%;
		padding: 1rem;
		display: grid;
		grid-template-columns: 1fr auto 1fr;
		grid-template-rows: auto 1fr auto;
		grid-template-areas:
			"tl . tr"
			". . ."
			"bl bc br";
	}

	.panel { background: #0b1024b0; border: 2px solid #ffffff30; border-radius: 0.5rem; padding: 0.5rem 0.75rem; }

	.top-left     { grid-area: tl; justify-self: start; }
	.top-right    { grid-area: tr; justify-self: end; text-align: right; }
	.bottom-left  { grid-area: bl; justify-self: start; align-self: end; }
	.bottom-mid   { grid-area: bc; align-self: end; }
	.bottom-right { grid-area: br; justify-self: end; align-self: end; }

	.bar { width: 12rem; height: 0.9rem; background: #0008; border-radius: 999px; overflow: hidden; }
	.bar > div { height: 100%; width: 72%; background: #22c55e; }
	.label { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; opacity: 0.8; margin-bottom: 0.25rem; }
	.score { font-size: 1.75rem; font-weight: bold; }

	.hotbar { display: flex; gap: 0.4rem; }
	.hotbar .slot { width: 3rem; height: 3rem; display: grid; place-items: center; background: #ffffff18; border-radius: 0.35rem; }
	.hotbar .slot.active { outline: 3px solid #ffb02e; }
</style>
</head>
<body>
	<div class="hud">
		<div class="panel top-left">
			<div class="label">Health</div>
			<div class="bar"><div></div></div>
		</div>

		<div class="panel top-right">
			<div class="label">Score</div>
			<div class="score">12,480</div>
		</div>

		<div class="panel bottom-left">Press E to pick up</div>

		<div class="panel bottom-mid hotbar">
			<div class="slot active">1</div>
			<div class="slot">2</div>
			<div class="slot">3</div>
			<div class="slot">4</div>
			<div class="slot">5</div>
		</div>

		<div class="panel bottom-right">Ammo 24 / 90</div>
	</div>
</body>
</html>
```

How it works:

- `grid-template-areas` is a drawing of the screen. Each quoted string is a row, each word a cell, and `.` is an empty cell. Naming the areas means the HTML can be in any order and the CSS decides where each piece goes.
- The columns are `1fr auto 1fr`: the two sides share the leftover space equally and the middle is as wide as the hotbar, which keeps the hotbar centred however wide the left and right panels are.
- The rows are `auto 1fr auto`: the top and bottom rows are as tall as their content and the middle one takes the rest.
- `justify-self` and `align-self` place a panel inside its own cell. The top right panel uses `justify-self: end`, the bottom ones add `align-self: end`.

> **Note:** A view takes all the mouse input inside its rectangle, except over a transparent root or body. With `mouse_passthrough_empty` on (the default) a click on an empty part of the HUD goes through to the game behind it. For a HUD that must never block the game, even over its panels, set the view's `mouse_filter` to **Ignore**.

> **Tip:** Write sizes in `rem` and the whole HUD scales by changing one number: `html { font-size: 20px; }`. With the project's stretch mode set to `canvas_items`, one CSS pixel is one pixel of the scaled viewport, so a HUD scales with the window like any 2D UI.

## Recipe 2: an inventory grid

![An inventory grid of 4 by 3 slots, the second hovered](images/html-ui/layout-inventory.png)

```html
<!DOCTYPE html>
<html>
<head>
<style>
	html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
	body { display: grid; place-items: center; }

	.inventory { width: 24rem; padding: 1rem; background: #1a2036; border: 2px solid #36426e; border-radius: 0.75rem; }
	h2 { margin: 0 0 0.75rem; font-size: 1.1rem; }

	/* As many 4.5rem columns as fit, sharing the leftover width. */
	.grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(4.5rem, 1fr));
		gap: 0.5rem;
	}

	/* A square slot. The count sits in the bottom right corner. */
	.slot {
		display: flex;
		align-items: flex-end;
		justify-content: flex-end;
		aspect-ratio: 1;
		padding: 0.2rem 0.4rem;
		background: #0b1024;
		border: 2px solid #2a3560;
		border-radius: 0.4rem;
	}
	.slot:hover { border-color: #ffb02e; }

	/* The item is a coloured square drawn as a background, in the colour the slot names. */
	.slot.item {
		background-image: linear-gradient(var(--item), var(--item));
		background-size: 50% 50%;
		background-position: center;
		background-repeat: no-repeat;
	}
	.count { font-size: 0.8rem; font-weight: bold; }
</style>
</head>
<body>
	<div class="inventory">
		<h2>Backpack</h2>
		<div class="grid">
			<div class="slot item" style="--item: #e11d48"><span class="count">3</span></div>
			<div class="slot item" style="--item: #3b82f6"><span class="count">1</span></div>
			<div class="slot item" style="--item: #22c55e"><span class="count">12</span></div>
			<div class="slot"></div>
			<div class="slot item" style="--item: #ffb02e"><span class="count">1</span></div>
			<div class="slot"></div>
			<div class="slot item" style="--item: #a855f7"><span class="count">5</span></div>
			<div class="slot"></div>
			<div class="slot"></div>
			<div class="slot item" style="--item: #38bdf8"><span class="count">2</span></div>
			<div class="slot"></div>
			<div class="slot"></div>
		</div>
	</div>
</body>
</html>
```

How it works:

- `repeat(auto-fill, minmax(4.5rem, 1fr))` means "as many columns of at least 4.5 rem as fit, and share the extra width out". Make `.inventory` wider and the grid gets a fifth column, with no change anywhere else.
- `aspect-ratio: 1` keeps every slot square, whatever the column width works out to.
- The item is a coloured square drawn as a `background-image` in a custom property, `--item`, that each slot sets in its `style` attribute. Slot art is an image in the same place: `background-image: url(items/potion.png)`.
- `display: flex` with `align-items: flex-end; justify-content: flex-end` puts the count in the bottom right corner without positioning it.

> **Tip:** Twelve slots written by hand are fine for a layout. For a real inventory, build the slots from your data in script: [Changing the page from script](HTML-CSS-UI-Manual-Changing-the-Page-from-Script), or as your own tag: [Components](HTML-CSS-UI-Manual-Components).

## Recipe 3: a settings list

![A settings panel with labels on the left and controls on the right](images/html-ui/layout-settings.png)

```html
<!DOCTYPE html>
<html>
<head>
<style>
	html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
	body { display: grid; place-items: center; }

	.settings { width: 34rem; background: #1a2036; border: 2px solid #36426e; border-radius: 0.75rem; overflow: hidden; }
	h2 { margin: 0; padding: 1rem 1.25rem; font-size: 1.2rem; border-bottom: 2px solid #36426e; }

	/* A row: the label takes the space, the control sits at the end. */
	.row { display: flex; align-items: center; gap: 1rem; padding: 0.8rem 1.25rem; border-bottom: 1px solid #2a3560; }
	.row:last-child { border-bottom: none; }
	.row label { flex: 1; }
	.row small { display: block; color: #8d9ac4; margin-top: 0.15rem; }
	.row input[type=range] { width: 11rem; }
	.row select { min-width: 9rem; padding: 0.3rem 0.5rem; color: #eaf0ff; background: #0b1024; border: 2px solid #36426e; border-radius: 0.3rem; }

	h3 { margin: 0; padding: 0.6rem 1.25rem; font-size: 0.8rem; letter-spacing: 0.15em; text-transform: uppercase; color: #8d9ac4; background: #151b30; }
</style>
</head>
<body>
	<div class="settings">
		<h2>Options</h2>

		<h3>Audio</h3>
		<div class="row"><label for="master">Master volume</label><input id="master" type="range" min="0" max="100" value="80"></div>
		<div class="row"><label for="music">Music volume</label><input id="music" type="range" min="0" max="100" value="55"></div>

		<h3>Video</h3>
		<div class="row">
			<label for="mode">Window mode<small>Takes effect at once</small></label>
			<select id="mode"><option>Windowed</option><option>Fullscreen</option></select>
		</div>
		<div class="row"><label for="vsync">Vertical sync</label><input id="vsync" type="checkbox" checked></div>
	</div>
</body>
</html>
```

How it works:

- Each `.row` is a flex row. `.row label { flex: 1; }` makes the label take all the room the control does not need, which pushes the control to the right edge. Every control lines up, whatever its width.
- `<label for="master">` is linked to the input with the id `master`. Clicking the label focuses or clicks the control, as in a browser.
- `h3` is a section heading drawn as a band. Nothing groups the rows except their order.
- The sliders, the select and the check box are drawn by the view and styled with CSS. This page does not read them. [Forms and settings screens](HTML-CSS-UI-Manual-Forms-and-Settings) does.

## Recipe 4: a dialog

![A confirmation dialog over a dimmed screen](images/html-ui/layout-dialog.png)

This one has a script, because opening the dialog is a click.

```html
<!DOCTYPE html>
<html>
<head>
<style>
	html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
	body { display: grid; place-items: center; }
	.btn { padding: 0.6rem 1.2rem; font-size: 1rem; color: #eaf0ff; background: #232b47; border: 2px solid #36426e; border-radius: 0.4rem; }
	.btn:hover, .btn:focus-visible { border-color: #ffb02e; }
	.btn.danger { background: #e11d48; border-color: #e11d48; }

	/* The overlay covers the whole view and centres the dialog. It is hidden until it has the "open" class. */
	.overlay { position: fixed; inset: 0; display: none; place-items: center; background: #0008; }
	.overlay.open { display: grid; }

	.dialog { width: 24rem; padding: 1.25rem; background: #1a2036; border: 2px solid #36426e; border-radius: 0.75rem; box-shadow: 0 1rem 3rem #000; }
	.dialog h2 { margin: 0 0 0.5rem; font-size: 1.2rem; }
	.dialog p { margin: 0 0 1.25rem; color: #b8c3e6; line-height: 1.4; }
	.actions { display: flex; justify-content: flex-end; gap: 0.75rem; }
</style>
</head>
<body>
	<button id="open" class="btn" on:click="_on_open">Delete save</button>

	<div id="overlay" class="overlay">
		<div class="dialog" role="dialog">
			<h2>Delete this save?</h2>
			<p>Slot 2, 14 hours played. This cannot be undone.</p>
			<div class="actions">
				<button id="cancel" class="btn" on:click="_on_close">Cancel</button>
				<button class="btn danger" on:click="_on_close">Delete</button>
			</div>
		</div>
	</div>
</body>
</html>
```

```gdscript
extends HtmlView


func _on_open() -> void:
	get_element_by_id("overlay").add_class("open")
	update_now()
	get_element_by_id("cancel").focus()


func _on_close() -> void:
	get_element_by_id("overlay").remove_class("open")
	get_element_by_id("open").focus()
```

How it works:

- `position: fixed; inset: 0` makes `.overlay` cover the whole view. `inset` is `top`, `right`, `bottom` and `left` in one.
- `display: grid; place-items: center` centres the dialog both ways. The dim background is the overlay's own `background`.
- The overlay is `display: none` until the script adds the `open` class. Showing and hiding by a class keeps the look in the CSS.
- When the dialog opens, the script moves the focus into it (`update_now()` first, because the button was `display: none` a moment ago and has no box yet). When it closes the focus goes back to the button that opened it.

> **Warning:** The overlay catches mouse clicks that miss the dialog, but it does not stop the keyboard: the buttons of the page underneath are still in the Tab order, so Tab and the arrow keys can move the focus out of the dialog. If that matters, set `tabindex="-1"` on the elements underneath while the dialog is open, or stop `keydown` in the capture phase on `<body>` (see [Events and input](HTML-CSS-UI-Manual-Events-and-Input#capture-and-bubble)).

## Recipe 5: a screen that adapts

A screen written for 1920 pixels has to work on a phone. There are two tools, and they answer different questions.

- A **media query** looks at the view: how wide is the whole screen?
- A **container query** looks at the box a component is in: how wide is the column I was put in?

```html
<!DOCTYPE html>
<html>
<head>
<style>
	html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
	body { padding: 1rem; box-sizing: border-box; }

	/* Media queries look at the whole view. */
	.page { display: grid; grid-template-columns: 14rem 1fr; gap: 1rem; }
	@media (max-width: 640px) {
		.page { grid-template-columns: 1fr; }
	}

	.side, .card { background: #1a2036; border: 2px solid #36426e; border-radius: 0.75rem; padding: 1rem; }
	.side h2 { margin: 0 0 0.5rem; font-size: 1rem; }
	.side ul { margin: 0; padding-left: 1.2rem; line-height: 1.6; }

	/* Container queries look at the box a component sits in, so the card adapts wherever you put it. */
	.cards { container-type: inline-size; display: grid; gap: 1rem; align-content: start; }
	.card { display: flex; flex-direction: column; gap: 0.75rem; }
	.card .art { height: 5rem; border-radius: 0.5rem; background: linear-gradient(120deg, #ffb02e, #e11d48); }
	.card h3 { margin: 0 0 0.25rem; }
	.card p { margin: 0; color: #b8c3e6; }

	@container (min-width: 30rem) {
		.card { flex-direction: row; align-items: center; }
		.card .art { width: 8rem; height: 5rem; flex: none; }
	}
</style>
</head>
<body>
	<div class="page">
		<aside class="side">
			<h2>Chapters</h2>
			<ul><li>The lighthouse</li><li>The long road</li><li>Under the hill</li></ul>
		</aside>
		<main class="cards">
			<article class="card">
				<div class="art"></div>
				<div><h3>The lighthouse</h3><p>A storm is coming and the lamp has gone out.</p></div>
			</article>
		</main>
	</div>
</body>
</html>
```

The page has a sidebar and a card. Here it is in a wide view:

![Wide: sidebar beside the content, and the card laid out in a row](images/html-ui/layout-responsive-wide.png)

At 640 pixels the media query (`max-width: 640px`) turns the two columns into one. The card still has plenty of room, so it stays in a row:

![Medium: the sidebar is above the content, the card is still a row](images/html-ui/layout-responsive-mid.png)

At 420 pixels the card's own container is narrower than 30 rem, so the container query stops applying and the card stacks its picture over its text:

![Narrow: everything is one column and the card is stacked](images/html-ui/layout-responsive-narrow.png)

How it works:

- `.cards { container-type: inline-size; }` makes the `.cards` box a query container. `@container (min-width: 30rem)` then applies its rules to elements inside, according to that box's width, not the view's.
- A component that uses container queries adapts to wherever you place it: in a narrow sidebar it stacks, in a wide panel it lays out in a row, with no knowledge of the screen.
- The editor's **UI** screen has a device menu (1920 x 1080, 1280 x 720, 390 x 844 phone, or a custom size). Switch it to check both kinds of query without running the game.

> **Note:** The size of the view is what `@media (width ...)`, `vw` and `vh` read, not the size of the window. If the view is a part of the window, the units follow the view.

> **Tip:** A player may plug in a gamepad. `@media (input: gamepad)` is true while a joypad is connected, so you can show bigger targets and button prompts without code. See [Events and input](HTML-CSS-UI-Manual-Events-and-Input#gamepad-and-keyboard-focus).

## See also

- [CSS Support](HTML-CSS-UI-CSS-Support#flex-and-grid), the list of flex and grid properties, and the at-rules
- [Jam Cheatsheet](HTML-CSS-UI-Jam-Cheatsheet), ten more snippets
- Class reference: [HtmlView](HTML-CSS-UI-Class-HtmlView)
- [Manual index](HTML-CSS-UI-Manual)
