What HTML and CSS an `HtmlView` understands, what it does not yet, and the extensions made for games.

The rule is: where something is supported it follows the CSS specification and Chrome's behaviour, and layout is checked
against Chrome by a test harness. Where it is not supported, the declaration is ignored (the rest of the rule still
applies), as in any browser. A rule, a selector or a value that fails to parse is skipped without stopping the rest of the
stylesheet.

The list at the end says what is missing.

## HTML elements

Pages are parsed with a real HTML parser, so the usual shorthand works (omitted `<html>`, `<head>` and `<body>`, unquoted
attributes, void elements). Anything you would write in a UI works: `div`, `span`, `p`, `h1` to `h6`, `ul`, `ol`, `li`,
`a`, `button`, `img`, `input`, `textarea`, `select`, `label`, `header`, `nav`, `main`, `section`, `footer`, `strong`, `em`,
`kbd`, `br`, `hr`, `table`, `details`, and so on. Unknown tags are treated as inline elements,
except custom elements (a tag with a hyphen in its name), which are the hook for components.

Added most recently:

- **Floats:** supported (`float` and `clear`, text wrapping around floats, floats inside inline and block formatting contexts).
- **Tables:** supported (`<table>` and its parts, and `display: table` and its parts on any element): automatic and
  fixed layout, `colspan`, `rowspan`, `border-spacing`, `border-collapse`, `caption-side`, column widths and cell
  `vertical-align`. Not yet: an inline table's baseline matches Chrome only roughly, and a caption sits inside the
  table's border.
- **Sticky positioning:** supported (`position: sticky`), against the nearest scroll container or the view.
- **`<details>` and `<summary>`:** supported; a click on the summary toggles `open` and fires a `toggle` event.
- **Components (custom elements):** supported; see [Scripting](HTML-CSS-UI-Scripting#components).

## Selectors

| Kind | Supported |
| --- | --- |
| Basic | `*`, `div`, `.class`, `#id`, and compounds of them: `button.primary#play` |
| Attribute | `[a]`, `[a=v]`, `[a~=v]`, `[a\|=v]`, `[a^=v]`, `[a$=v]`, `[a*=v]`, with an optional `i` flag |
| Combinators | descendant (space), child `>`, next sibling `+`, later sibling `~` |
| Structure | `:root`, `:empty`, `:first-child`, `:last-child`, `:only-child`, `:first-of-type`, `:last-of-type`, `:only-of-type`, `:nth-child()`, `:nth-last-child()`, `:nth-of-type()`, `:nth-last-of-type()` (`2n+1`, `odd`, `even`, and `of <selector>`) |
| Logic | `:not()`, `:is()`, `:where()` |
| State | `:hover`, `:active`, `:focus`, `:focus-visible`, `:focus-within`, `:checked`, `:disabled`, `:enabled`, `:target`, `:link`, `:any-link`, `:placeholder-shown` |
| Language | `:lang()`, `:dir()` |
| Pseudo-elements | `::before`, `::after`, `::placeholder`, `::selection`, `::marker` |
| Nesting | CSS nesting with `&`: `.btn { &:hover { ... } }` |
| Godot | `:-godot-gamepad` |

`:focus-visible` matches focus that came from the keyboard or a gamepad, and not a mouse click on a button, which is what
you want for focus rings. A keyboard-focused control gets a default ring, the user agent's `:focus-visible { outline: 2px solid ... }`; `outline: none` (or `outline: 0`) on it removes the ring, as in a browser, so give the control another focus look when you do. `:hover` follows the mouse and does nothing on a touch screen.

## Properties

### Box model and layout

`display` (`block`, `inline`, `inline-block`, `flex`, `inline-flex`, `grid`, `inline-grid`, `flow-root`, `contents`,
`list-item`, `table` and its parts, `none`), `position` (`static`, `relative`, `absolute`, `fixed`, `sticky`), `float` and `clear`, `top`, `right`, `bottom`, `left`, `inset`,
`z-index`, `box-sizing`, `width`, `height`, `min-*`, `max-*`, `aspect-ratio`, `margin`, `padding` (all sides and the
logical forms), `overflow` and `overflow-x`/`-y` (`visible`, `hidden`, `clip`, `scroll`, `auto`), `visibility`, `opacity`,
`vertical-align`, `object-fit`, `object-position`.

Percentages, `auto` margins (centring), negative margins and margin collapsing work as in Chrome.

### Flex and grid

`flex-direction`, `flex-wrap`, `flex-flow`, `flex`, `flex-grow`, `flex-shrink`, `flex-basis`, `order`, `gap`, `row-gap`,
`column-gap`, `justify-content`, `align-items`, `align-content`, `align-self`, `justify-items`, `justify-self`,
`place-content`, `place-items`, `place-self`.

`grid-template-columns`, `grid-template-rows`, `grid-template-areas`, `grid-template`, `grid`, `grid-auto-columns`,
`grid-auto-rows`, `grid-auto-flow`, `grid-row`, `grid-column`, `grid-area` and their `-start`/`-end` forms. Track sizes
can be lengths, percentages, `fr`, `auto`, `min-content`, `max-content`, `minmax()` and `fit-content()`, and `repeat()`
with a count, `auto-fill` or `auto-fit`. Named lines and areas work.

### Painting

- Backgrounds: `background-color`, `background-image` (`url()` and gradients, several layers), `background-position`,
  `background-size`, `background-repeat`, `background-origin`, `background-clip`, `background-attachment`, and the
  `background` shorthand.
- Any texture resource as an image (`url(res://icon.tres)`, `<img src="res://icon.tres">`). An `AtlasTexture` draws its region, and its
  `filter_clip` keeps neighbouring sprites out of its edges.
- Gradients: `linear-gradient()`, `radial-gradient()`, `conic-gradient()` and the `repeating-` forms.
- Borders: `border` and every side, width, style and colour, `border-radius` (and each corner, elliptical radii too).
- `outline`, `outline-offset`.
- Shadows: `box-shadow` (outer and inset, several), `text-shadow`.
- `transform` and `transform-origin`: `translate`, `translateX/Y`, `rotate`, `scale`, `scaleX/Y`, `skew`, `skewX/Y` and
  `matrix`, in two dimensions.
- `cursor`, `pointer-events`, `user-select`.
- `content` on `::before` and `::after` (strings, `attr()`).

### Text

`color`, `font`, `font-family`, `font-size`, `font-weight`, `font-style`, `font-stretch`, `font-feature-settings`,
`font-kerning`, `line-height`, `letter-spacing`, `word-spacing`, `text-align`, `text-align-last`, `text-indent`,
`text-transform`, `text-decoration` (line, colour, style, thickness), `text-overflow` (`clip`, `ellipsis`), `white-space`,
`word-break`, `overflow-wrap` (`word-wrap`), `tab-size`, `direction`, `list-style`.

Text is shaped by the engine's text server, so complex scripts, right-to-left text and fallback fonts work as they do in
Godot's own controls.

### Transitions and animations

`transition` (property, duration, delay, timing function, `transition-behavior`) and `animation` (name, duration, delay,
iteration count, direction, fill mode, play state, timing function) with `@keyframes`. Lengths, colours, numbers,
shadows, transforms and gradients' colours animate. Timing functions: `ease`, `linear`, `ease-in`, `ease-out`,
`ease-in-out`, `cubic-bezier()`, `steps()`. The `transitionend` and `animationend` events fire.

A transition starts when a computed value changes: a class toggled from script, `:hover`, `:active`, `:focus`, or a
`set_style()` call. Put the `transition` on the base rule, not on the `:hover` one, so that it plays in both directions.

### Custom properties

`--name: value` declared anywhere, read with `var(--name, fallback)`. They inherit. Declared on `:root` they are the
palette and spacing scale of the whole UI. One registered with `@property` has a type, an initial value and its own
inheritance, so it can be animated; any other is an untyped run of tokens.

## Units and values

| Kind | Supported |
| --- | --- |
| Lengths | `px`, `em`, `rem`, `ex`, `ch`, `lh`, `vw`, `vh`, `vmin`, `vmax`, `%` |
| Grid | `fr` |
| Angles | `deg`, `rad`, `grad`, `turn` |
| Time | `s`, `ms` |
| Functions | `calc()`, `min()`, `max()`, `clamp()`, `var()`, `url()`, `attr()` in `content` |
| Colours | `#rgb`, `#rrggbb`, `#rrggbbaa`, named colours, `transparent`, `currentColor`, `rgb()`, `hsl()`, `hwb()`, `lab()`, `lch()`, `oklab()`, `oklch()`, `color-mix()`, `light-dark()` |
| Global keywords | `inherit`, `initial`, `unset` |

One CSS pixel is one pixel of the `HtmlView`. `rem` is the root element's font size, 16 px unless you set
`html { font-size: ... }`, so a UI written in `rem` scales by changing that one number. The `vw` and `vh` units are
relative to the view, not to the window.

## At-rules

| Rule | Notes |
| --- | --- |
| `@media` | `width`, `height`, `aspect-ratio`, `resolution`, `orientation`, `hover`, `pointer`, `prefers-color-scheme`, `prefers-reduced-motion`, range syntax (`width >= 800px`), `and`, `or`, `not`, and the Godot feature `input` below |
| `@font-face` | `font-family`, `src: url(...)`, `font-weight`, `font-style`. WOFF2, WOFF, TTF and OTF files that Godot can load |
| `@keyframes` | Names, percentages, `from` and `to` |
| `@supports` | Property and value tests |
| `@import` | A stylesheet by path |
| `@property` | `syntax`, `inherits` and `initial-value` |

## Godot extensions

### `<godot-slot>`

A box in the page that hosts a normal Godot `Control`. It is an ordinary box for CSS (size, margin, flex item, `display: none`
to hide it); the way to fill it is in [Scripting](HTML-CSS-UI-Scripting#godot-slot).

### `@media (input: gamepad)`

True while a joypad is connected, false otherwise. Use it to show button prompts and larger targets:

```css
.hint-keyboard { display: block; }
.hint-gamepad { display: none; }

@media (input: gamepad) {
	.hint-keyboard { display: none; }
	.hint-gamepad { display: block; }
	.btn { padding: 1rem 2rem; }
}
```

The query re-evaluates when a controller connects or disconnects. `(input: mouse)`, `(input: keyboard)` and
`(input: pointer)` are the opposite while a joypad is connected.

### `:-godot-gamepad`

Matches the focused element when focus was moved by gamepad navigation. Style it with something obvious, since a
controller has no pointer to say where you are:

```css
.btn:-godot-gamepad { outline: 3px solid #fff; outline-offset: 3px; }
```

### Gamepad navigation

With a gamepad, the `ui_up`, `ui_down`, `ui_left` and `ui_right` actions move focus to the nearest focusable element in
that direction (spatial navigation), and `ui_accept` activates the focused element, firing its `click`. Nothing needs to
be set up: any button, link, input or element with a `tabindex` is a target, and the arrangement on screen decides
where the focus goes, so a grid navigates as a grid.

- Give the screen a starting point: call `focus()` on the main button when it opens. `update_now()` first if the page was
  only just loaded.
- When nothing lies further in a direction, the event is not consumed and Godot's own focus navigation may take over. That
  lets a page hand focus to a Godot Control next to it.
- Elements with `display: none`, `visibility: hidden` or `disabled` are skipped.
- Tab and Shift+Tab move through the page in document order, with `tabindex` honoured.

## Not supported yet

Most of what this page once listed here works now: filters, 3D transforms, `:has()`, container queries, `@layer`, multi-column layout, subgrid, vertical writing, scroll snapping, counters and inline `<svg>` among them. A declaration with one of these is dropped, `get_css_warnings()` says so, and the rest of the page works.

| Missing | Instead |
| --- | --- |
| `zoom` | Scale with `transform`. |
| `all: unset` | Reset properties by name. |
| `will-change` | Nothing: the engine decides. |
| `interpolate-size`, `calc-size()` | Give a panel that opens a fixed height to animate to. |
| `field-sizing: content` | Size the field yourself. |
| `text-box-trim`, `text-box-edge`, `initial-letter`, `text-autospace`, `hanging-punctuation`, `text-justify`, `font-synthesis`, `font-optical-sizing`, `font-size-adjust`, `font-palette` | Use another font or adjust the line height. |
| `corner-shape` | Use `border-radius` or `clip-path`. |
| `shape-outside` | Text does not wrap around a shape. |
| `height: stretch` | Use a flex or grid layout. |
| `if()`, `sibling-index()`, `sibling-count()`, `random()` | Pass an index as a custom property. |
| `sin()`, `cos()`, `abs()`, `mod()`, `pow()`, `hypot()` and the other math functions beyond `calc()`, `min()`, `max()`, `clamp()`, and `round()` | Compute the value in script. |
| Relative color syntax (`rgb(from red r g b)`) and `contrast-color()` | Use `color-mix()`. |
| `attr()` outside `content` | Use a custom property. |
| `cross-fade()`, `paint()`, `element()` | Use an image or a `-godot-material`. |
| `container-type: scroll-state` | Use a script and a class. |
| `scroll-marker-group`, `reading-flow`, `overflow-clip-margin`, `overflow-anchor`, `animation-composition`, `view-transition-class`, `transform-box`, `margin-trim` | Not available. |
| `::part()`, `:state()`, `:autofill`, `text-decoration-skip-ink` | Not available. |
| The line of a `text-decoration` under `<sup>` and `<sub>` inside | It moves up or down with their text. Chrome keeps it level. |
| `@namespace`, `@page`, `@font-feature-values`, `@custom-media`, `@function` | Not available. A `prefers-reduced-sound` media feature does not exist either: use `-godot-prefers-reduced-sound`. |
| JavaScript: `<script>` elements, `javascript:` URLs and inline `onclick="..."` code | `on:click="_method"`, which names a GDScript method |

## See also

- [HTML + CSS UI](HTML-CSS-UI)
- [HTML + CSS UI Scripting](HTML-CSS-UI-Scripting)
- [HTML + CSS UI Jam Cheatsheet](HTML-CSS-UI-Jam-Cheatsheet)
- [CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS) (MDN)
