In this tutorial you will build a main menu from nothing: a scene with an `HtmlView`, a page that says what is on screen, a stylesheet that says how it looks, and a script that says what the buttons do.

You will learn:

- how an `HtmlView` loads an `.html` file and its `.css` file;
- how to lay a column of buttons out with flex;
- how to style hover, press and focus without any code;
- how an `on:click` attribute reaches a GDScript method;
- how to change the page from the script.

![The finished main menu](images/html-ui/menu.png)

## Before you start

You need the editor from this fork, and an empty project. Make a folder called `menu` in it. All four files of this tutorial go there.

## 1. Make the scene

1. In the Scene dock choose **Other Node** and pick **HtmlView**. It is a `Control`, so it behaves like any other: it has anchors and a rectangle.
2. In the Inspector, under **Layout**, set **Anchors Preset** to **Full Rect** (or use the anchor preset button in the toolbar), so the view fills the window.
3. Rename the node `Menu` and save the scene as `menu/menu.tscn`.

The view is empty until it has a document. You will add one in step 4.

## 2. Write the page

The page lists what is on screen and nothing about how it looks. Create `menu/menu.html`. The FileSystem dock can do it (right-click the folder, **New Text File**), and so can any text editor.

```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title>Main menu</title>
	<link rel="stylesheet" href="menu.css">
</head>
<body>
	<main class="menu">
		<header>
			<p class="eyebrow">A small adventure</p>
			<h1>Lantern Run</h1>
		</header>

		<nav class="buttons">
			<button id="play" class="btn primary" on:click="_on_play">Play</button>
			<button class="btn" on:click="_on_options">Options</button>
			<button class="btn" on:click="_on_credits">Credits</button>
			<button class="btn danger" on:click="_on_quit">Quit</button>
		</nav>

		<p id="status" class="status">Use the mouse, the arrow keys or a gamepad.</p>
	</main>
</body>
</html>
```

Three things to notice:

- `<link rel="stylesheet" href="menu.css">` loads the stylesheet next to the page. A relative `href` is resolved against the page's own path.
- Every button has `on:click="_on_something"`. That is a method name, not code. You will write the methods in step 5.
- `id="play"` and `id="status"` are there so the script can find those two elements.

> **Note:** `on:click` is not JavaScript. The value is the name of a method on the view's script, or a call of one with arguments, such as `on:click="select(3)"`. Here it needs none. [Events and input](HTML-CSS-UI-Manual-Events-and-Input) shows how to pass data to a handler.

## 3. Write the stylesheet

Create `menu/menu.css`:

```css
:root {
	--ink: #eaf0ff;
	--muted: #8d9ac4;
	--panel: #1a2036;
	--edge: #36426e;
	--accent: #ffb02e;
	--danger: #e11d48;
}

html, body {
	height: 100%;
	margin: 0;
	font-family: sans-serif;
	color: var(--ink);
	background: linear-gradient(160deg, #0d1226, #1d2750);
}

.menu {
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	gap: 2rem;
	height: 100%;
}

.eyebrow {
	margin: 0;
	text-align: center;
	text-transform: uppercase;
	letter-spacing: 0.3em;
	font-size: 0.8rem;
	color: var(--muted);
}

h1 {
	margin: 0.25rem 0 0;
	font-size: 3.5rem;
	text-align: center;
}

.buttons {
	display: flex;
	flex-direction: column;
	gap: 0.75rem;
	width: 16rem;
}

.btn {
	padding: 0.75rem 1.5rem;
	font-size: 1.1rem;
	color: var(--ink);
	background: var(--panel);
	border: 2px solid var(--edge);
	border-radius: 0.5rem;
	transition: background-color 0.15s ease-out, transform 0.12s ease-out;
}

.btn:hover, .btn:focus-visible {
	background: var(--accent);
	border-color: var(--accent);
	color: #261a00;
	transform: translateY(-2px);
}

.btn:active { transform: translateY(1px); }
.btn.danger:hover, .btn.danger:focus-visible { background: var(--danger); border-color: var(--danger); color: white; }

.status {
	margin: 0;
	font-size: 0.9rem;
	color: var(--muted);
}

.btn.primary { border-color: var(--accent); }
```

Read it from the top:

- `:root` holds the colours. Everything below says `var(--accent)` rather than a hex code, so a new colour scheme is a change to these six lines.
- `html, body { height: 100%; }` makes the body as tall as the view, and the gradient fills it.
- `.menu` is a flex container: `flex-direction: column` stacks the title, the buttons and the status line, and `align-items: center` with `justify-content: center` centres them in the view.
- `.btn:hover, .btn:focus-visible` is one rule for the mouse and for the keyboard and gamepad. The `transition` on the base `.btn` rule makes the colour and the lift animate in both directions.
- `.btn:active` presses the button down by two pixels while it is held.

> **Tip:** Put a `transition` on the base rule, not on the `:hover` one. If it is only on `:hover`, the change plays in but snaps back.

## 4. Connect the page to the view

1. Select the `Menu` node.
2. Drag `menu/menu.html` from the FileSystem dock to the **Document** property in the Inspector. (You can also click the property, choose **Quick Load** and pick the file.)

The view loads the page and the stylesheet it links. You can also open `menu.html` in the editor's **UI** main screen, which shows it laid out and lets you edit it by clicking. See [Debugging](HTML-CSS-UI-Manual-Debugging).

## 5. Write the script

Attach a script to the `Menu` node, saved as `menu/menu.gd`:

```gdscript
extends HtmlView


func _ready() -> void:
	# Style and layout run at the end of the frame. Run them now so focus() has a box to land on.
	update_now()
	get_element_by_id("play").focus()


func _on_play() -> void:
	_say("Starting a new game...")


func _on_options() -> void:
	_say("Options are the next tutorial.")


func _on_credits() -> void:
	_say("Made with HtmlView.")


func _on_quit() -> void:
	get_tree().quit()


func _say(text: String) -> void:
	get_element_by_id("status").text_content = text
```

The script `extends HtmlView`, so `get_element_by_id()`, `update_now()` and the other view methods are plain calls.

- `on:click="_on_play"` looks for `_on_play` on this script first, and then on the owner of the scene. A mouse click, Enter or Space on a focused button, and the accept button of a gamepad all end in the same `click` event, so one attribute serves all three.
- `text_content` replaces the text inside an element. It never parses HTML, so it is safe for text you did not write.
- Style and layout run once at the end of a frame. `focus()` needs the button to have a box, so `_ready()` calls `update_now()` first.

> **Warning:** A handler name that no script has is not an error at load time. You get a warning the first time the event fires, such as `on:click="_on_credtis": no such method on the view's script or its scene owner`. If a button does nothing, look at the Output panel for it.

## 6. Run it

Press **F6** to run the scene. Click a button, or press the arrow keys to move between the buttons and Enter to press one. The status line changes under the buttons.

Hover shows the other state of the rule you wrote:

![The Options button hovered](images/html-ui/menu-hover.png)

> **Note:** `focus()` from a script puts the focus on the Play button, but a ring or highlight drawn by `:focus-visible` only appears once someone uses the keyboard or a gamepad. A mouse click on a button does not draw it. That is what you want for a menu: the player with a mouse does not get a ring, and the player with a gamepad always sees where they are.

## How it works

```
menu.html -> DOM ----+
menu.css  -> rules --+-> style -> layout -> paint -> canvas items
menu.gd   <- on:click handlers <- events <- mouse, keyboard, gamepad, touch
```

`HtmlView` parses the page, applies the CSS, lays the boxes out and paints them as canvas items, only redoing the stages that changed. Input goes the other way: a click is hit-tested against the boxes, becomes an event, and runs your handlers. There is no browser: the layout code is the engine's own, and it is checked against Chrome's, box by box, to within half a pixel.

## Where to go next

- Make this menu adapt to a phone: [Layout recipes](HTML-CSS-UI-Manual-Layout-Recipes).
- Put the colours in a theme you can swap: [Styling and theming](HTML-CSS-UI-Manual-Styling-and-Theming).
- Add an options screen: [Forms and settings screens](HTML-CSS-UI-Manual-Forms-and-Settings).

## See also

- Class reference: [HtmlView](HTML-CSS-UI-Class-HtmlView), [HtmlElement](HTML-CSS-UI-Class-HtmlElement), [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument)
- [HtmlView.update_now()](HTML-CSS-UI-Class-HtmlView#method-update-now), [HtmlElement.focus()](HTML-CSS-UI-Class-HtmlElement#method-focus), [HtmlElement.text_content](HTML-CSS-UI-Class-HtmlElement#property-text-content)
- [Manual index](HTML-CSS-UI-Manual)
