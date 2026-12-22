In this tutorial you will give a screen a theme that you can swap at run time, and style the states of a button, with transitions, an animation and your own font.

You will learn:

- how custom properties (`--name`) work as a theme;
- how a second theme is the same names with other values;
- how to style `:hover`, `:focus-visible`, `:active` and `:disabled`;
- how `transition` and `@keyframes` animate without code;
- how to load a font file with `@font-face`.

![The card in the dark theme](images/html-ui/styling-dark.png)

## 1. Declare the theme once

A custom property is a name that starts with `--`, set on an element and read with `var(--name)`. It inherits like `color` does, so a property set on `:root` (the `<html>` element) is visible everywhere on the page. That makes `:root` the place for every colour, size and radius that you would otherwise repeat.

Create `styling/theme.css`:

```css
/* The theme: every colour, size and radius the UI uses, declared once. */
@font-face {
	font-family: "Inter";
	src: url(../fonts/Inter_Regular.woff2);
	font-weight: 400;
}
@font-face {
	font-family: "Inter";
	src: url(../fonts/Inter_Bold.woff2);
	font-weight: 700;
}

:root {
	--bg: #0d1226;
	--panel: #1a2036;
	--edge: #36426e;
	--ink: #eaf0ff;
	--muted: #8d9ac4;
	--accent: #ffb02e;
	--on-accent: #261a00;
	--radius: 0.6rem;
	--gap: 1rem;
	--font: "Inter", sans-serif;
}

/* A second theme is the same names with other values. */
:root.light {
	--bg: #e9edf8;
	--panel: #ffffff;
	--edge: #b9c3e0;
	--ink: #151a30;
	--muted: #59648a;
	--accent: #ff8a00;
	--on-accent: #ffffff;
}
```

- The first block loads the font, covered in step 5.
- The second block is the **dark** theme: the default.
- The last block, `:root.light`, is the **light** theme. It is not a different set of rules: it is the same names with other values, and it only applies while `<html>` has the class `light`.

Anything written with `var()` follows whichever block applies. Nothing else in the project needs to know that there are two themes.

> **Tip:** Name properties for their job, not their value: `--panel`, `--accent`, `--on-accent` (the text colour on an accent background). A theme that renames `--accent` from orange to teal never has to touch the layout.

## 2. Use the theme

Create `styling/styling.css`. It has no colour codes in it. Everything is a `var()`:

```css
html, body { height: 100%; margin: 0; }

body {
	display: grid;
	place-items: center;
	font-family: var(--font);
	color: var(--ink);
	background: var(--bg);
}

.card {
	width: 30rem;
	padding: 1.5rem;
	background: var(--panel);
	border: 2px solid var(--edge);
	border-radius: var(--radius);
}

.card h1 { margin: 0 0 0.25rem; font-size: 1.6rem; font-weight: 700; }
.card p { margin: 0 0 1.25rem; color: var(--muted); line-height: 1.45; }

.row { display: flex; align-items: center; gap: var(--gap); }

/* Base state, with the transition on it so it plays in both directions. */
.btn {
	padding: 0.6rem 1.2rem;
	font-family: var(--font);
	font-size: 1rem;
	color: var(--ink);
	background: transparent;
	border: 2px solid var(--edge);
	border-radius: var(--radius);
	transition: background-color 0.15s ease-out, border-color 0.15s ease-out, transform 0.12s ease-out;
}
.btn:hover, .btn:focus-visible { border-color: var(--accent); }
.btn:active { transform: translateY(2px); }
.btn:disabled { opacity: 0.4; }

.btn.primary { background: var(--accent); border-color: var(--accent); color: var(--on-accent); font-weight: 700; }
.btn.primary:hover { transform: translateY(-2px); }

/* An animation: a badge that pulses until the player looks at it. */
.badge {
	margin-left: auto;
	padding: 0.2rem 0.6rem;
	font-size: 0.75rem;
	font-weight: 700;
	color: var(--on-accent);
	background: var(--accent);
	border-radius: 999px;
	animation: pulse 1.2s ease-in-out infinite;
}

@keyframes pulse {
	0%, 100% { transform: scale(1); }
	50% { transform: scale(1.15); }
}
```

And the page, `styling/styling.html`:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="theme.css">
	<link rel="stylesheet" href="styling.css">
</head>
<body>
	<section class="card">
		<h1>Night shift</h1>
		<p>One file holds the colours. Press the button to swap the whole screen to the light theme.</p>
		<div class="row">
			<button id="theme" class="btn primary" on:click="_on_toggle_theme">Switch theme</button>
			<button class="btn">Later</button>
			<button class="btn" disabled>Locked</button>
			<span class="badge">NEW</span>
		</div>
	</section>
</body>
</html>
```

The stylesheets are linked in order, theme first. Later rules win ties, so put what is shared before what is specific.

## 3. Style the states

A button has more than one look. The rules in `styling.css` cover them. When two rules are equally specific, the later one wins, so the order in the file matters:

| Selector | When | Used here for |
| --- | --- | --- |
| `.btn` | Always | The base look, and the `transition` |
| `.btn:hover` | The mouse is over it | The accent border |
| `.btn:focus-visible` | It has focus from the keyboard or a gamepad (not from a mouse click) | The same accent border, so a gamepad player sees where they are |
| `.btn:active` | The button is held down | Moved down by 2 px |
| `.btn:disabled` | It has a `disabled` attribute | Faded to 40 percent |

Selectors can be chained, as with `.btn.primary:hover`. And `.btn:hover, .btn:focus-visible` is a list: one declaration block for two selectors.

> **Note:** `:hover` follows the mouse and never matches on a touch screen. Do not hide information behind it. `:focus-visible` is the one to use for anything that must also work with a gamepad.

## 4. Transitions and animations

A **transition** plays when a value changes. In `.btn`:

```css
transition: background-color 0.15s ease-out, border-color 0.15s ease-out, transform 0.12s ease-out;
```

Each entry is a property, a duration and a timing function. Whenever one of those properties changes, whatever the reason (a hover, a class, a `set_style()` call), the value glides to its new one rather than jumping. It is on the base rule, so it plays in both directions.

An **animation** plays by itself. `.badge` runs `pulse`, defined with `@keyframes`:

```css
animation: pulse 1.2s ease-in-out infinite;
```

```css
@keyframes pulse {
	0%, 100% { transform: scale(1); }
	50% { transform: scale(1.15); }
}
```

Lengths, colours, numbers, shadows, transforms and the colours of gradients can animate. `opacity` and `transform` are the cheap ones: they change what is drawn but never the layout. See [Performance tips](HTML-CSS-UI-Manual-Performance-Tips).

> **Tip:** The timing functions are `ease`, `linear`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier()` and `steps()`. `ease-out` is a good default for things that appear, `ease-in` for things that leave.

## 5. Fonts

The generic families (`sans-serif`, `serif`, `monospace`, `system-ui`) use the fonts of the system. To ship your own, declare it with `@font-face`: a family name, a path to a font file in the project, and the weight it provides. That is the top of `theme.css`:

```css
@font-face {
	font-family: "Inter";
	src: url(../fonts/Inter_Regular.woff2);
	font-weight: 400;
}
```

- The `url()` is relative to the stylesheet. In `styling/theme.css`, `../fonts/` is the `fonts` folder next to `styling`.
- WOFF2, WOFF, TTF and OTF files work, anything Godot can load as a font.
- One `@font-face` per weight you use. The `font-weight` you declare is what a rule's `font-weight` is matched against: `font-weight: 700`, as on `h1` and `.badge` here, picks the bold file.
- Then use it by name: `--font: "Inter", sans-serif;`. The name after the comma is the fallback while the font loads, and for any character the font does not have.

Big text (64 pixels and up, or text a `transform` scales) is drawn from MSDF glyphs, smaller text from bitmap glyphs, so a heading stays sharp at any size. Like a `Label`, the page samples all of it with the filter of the `HtmlView`: its own `texture_filter`, else the one it inherits from the controls above it, else the project's default (only `image-rendering: pixelated` images stay nearest). A pixel art project that defaults to Nearest draws big text as a staircase, so set `texture_filter` to Linear on the view that has text (a scene of pixel art sets Nearest on its own root). If a font ever shows stray marks around big letters, `-godot-text-rendering: bitmap` on that text draws it from bitmaps instead. Text that a typing or other text effect animates letter by letter is always drawn from bitmaps, unless it is MSDF text.

> **Warning:** Do not rely on system fonts for anything that has to look the same everywhere, or on the web, where the browser's fonts are not available to the engine. Ship the font file and declare it.

## 6. Switch the theme from script

The last step is one line. `styling/styling.gd`:

```gdscript
extends HtmlView


func _on_toggle_theme() -> void:
	# One class on <html> changes every custom property under it, so the whole screen restyles at once.
	get_document_element().toggle_class("light")
```

`toggle_class("light")` on `<html>` turns the second block of `theme.css` on and off. Every custom property under it changes at once, and every `var()` follows. Here is the same card after pressing the button, with the mouse over **Later**:

![The same card in the light theme](images/html-ui/styling-light.png)

## What you learned

- A custom property on `:root` is a theme; a class on `<html>` that sets the same names is another one.
- State styles are selectors on the same element: `:hover`, `:focus-visible`, `:active`, `:disabled`.
- A transition on the base rule animates every change to the property; `@keyframes` animates by itself.
- `@font-face` with a relative path ships a font.

## See also

- [CSS Support](HTML-CSS-UI-CSS-Support#custom-properties), [transitions and animations](HTML-CSS-UI-CSS-Support#transitions-and-animations)
- Class reference: [HtmlElement.toggle_class()](HTML-CSS-UI-Class-HtmlElement#method-toggle-class), [HtmlView.add_stylesheet_string()](HTML-CSS-UI-Class-HtmlView#method-add-stylesheet-string)
- [Animating from GDScript](HTML-CSS-UI-Manual-Animating-from-GDScript)
- [Manual index](HTML-CSS-UI-Manual)
