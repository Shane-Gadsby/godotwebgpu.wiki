Build game UI in HTML and CSS, drawn and driven by the engine, with no browser inside it.

To try HTML and CSS before writing a project, use the [playground](https://apps.gakkle.com/godot-docs/tutorials/ui/html_ui/playground.html),
which draws your text with an `HtmlView` beside your browser.

`html_ui` is a module of this fork. An `HtmlView` node loads an `.html` file and its `.css` files, runs the style
cascade and layout (block, inline, flex, grid, floats, tables, positioning) itself, and paints the result as ordinary canvas
items. Mouse, touch, keyboard and gamepad input go through a DOM-style event system, and GDScript talks to the page through
a small set of classes. There is no JavaScript and no web engine: the page is a layout and styling language for your UI, and
your game logic stays in GDScript.

The editor has a **UI** main screen for it: a live preview, the DOM tree, a Styles panel in the style of browser developer
tools, and every edit written back to your `.html` and `.css` files as a minimal text change. See
[Editor](HTML-CSS-UI-Editor).

## Why

- Menus, HUDs, inventories and settings screens are mostly boxes in rows and columns. Flex and grid describe that in a
  few lines, where Control containers need a node per box.
- Hover, press and focus styles, transitions and animations are CSS rules, not code.
- Text wraps, scrolls and resizes the way you expect, and one stylesheet can restyle every screen.
- You can write the layout in a text editor, save, and see it change in the running game (hot reload).
- It lays out like Chrome does. The module's test harness compares every box of 288 fixture pages with Chrome 159 and all
  288 agree to within 0.5 px, so a page you design in a browser comes out the same in the game.

## Where it runs

| Target | State |
| --- | --- |
| Native, Forward+ (Vulkan) | Works |
| Native, Mobile | Works |
| Native, Compatibility | Works |
| Web export, WebGPU Forward+ | Works: Chrome with no threads, with threads, and with the separate render thread; touch on mobile |
| Web export, Firefox | Checked |
| Safari and iOS | Not tested |

The web template grows by 271 KB brotli (2.7 percent) for the wasm, so a project that does not use it pays almost nothing.

## What you get

| Piece | What it is |
| --- | --- |
| `HtmlView` | A `Control`. Its `document` property is the page to show. It fills its own rectangle, so anchor it like any Control |
| `HtmlDocument` | The `.html` resource. Loads and saves as text |
| `CssStyleSheet` | The `.css` resource. Loads and saves as text |
| `HtmlElement` | A handle to one element, for GDScript: classes, attributes, styles, text, children, listeners |
| `HtmlEvent` | The event object your handlers receive |
| `<godot-slot name="...">` | A box in the page where a normal Godot Control is placed. See [Scripting](HTML-CSS-UI-Scripting#godot-slot) |

## Quick start

1. Make a folder in your project and save this as `hello.html`:

   ```html
   <!DOCTYPE html>
   <html>
   <head>
   	<style>
   		body { font-family: sans-serif; display: grid; place-items: center; height: 100%; margin: 0; }
   		button { font-size: 1.25rem; padding: 0.75rem 1.5rem; }
   	</style>
   </head>
   <body>
   	<div>
   		<button on:click="_on_hello">Say hello</button>
   		<p id="out"></p>
   	</div>
   </body>
   </html>
   ```

2. Add an `HtmlView` node to a scene, anchor it to the full rect, and drag `hello.html` into its `document` property.
3. Attach a script to the `HtmlView`:

   ```gdscript
   extends HtmlView

   func _on_hello(event: HtmlEvent) -> void:
   	get_element_by_id("out").text_content = "Hello from HTML"
   ```

Run the scene and click the button. The `on:click="_on_hello"` attribute calls `_on_hello` on the script of the `HtmlView`,
or, if that script has no such method, on the owner of the scene. The method may take the event, as above, or no
arguments at all. The attribute can also be a call with arguments, `on:click="select(item.id)"`, and the event is passed
last if the method has a parameter left for it ([Scripting](HTML-CSS-UI-Scripting#handling-events)).

You can also open `hello.html` in the editor's **UI** main screen to see it laid out and to edit it by clicking.

## How a screen is put together

The pattern that works best in a game is one scene per screen, with the `HtmlView` as the scene's root:

```
menu.tscn        HtmlView with menu.gd and document = menu.html
menu.html        the structure
menu.css         the look, linked from the page with <link rel="stylesheet" href="menu.css">
menu.gd          the handlers: what a click does
```

The page says what is on screen and the script says what happens. Keep game state in the script (or an autoload) and
write it into the page when it changes; do not read game state back out of the page. The `jam_ui` example project in
`modules/html_ui/examples/jam_ui/` is built like this: a main menu, a HUD over a 3D scene, an inventory grid, an options
panel and a scrolling leaderboard, with one `main.tscn` that swaps them.

### Linking CSS and fonts

`<link rel="stylesheet" href="...">` loads a `CssStyleSheet`; a relative `href` is resolved against the page's own path,
and so are the `url(...)` values inside a stylesheet against that stylesheet. `<style>` blocks work too. You can also
fill the view's `stylesheets` array in the inspector, or call `add_stylesheet_string()` from script.

Generic font families (`sans-serif`, `serif`, `monospace`, `system-ui`) use the engine's system fonts. To ship your own
font, declare it with `@font-face` and a path to a font file in the project:

```css
@font-face {
	font-family: "Inter";
	src: url(../fonts/Inter_Regular.woff2);
	font-weight: 400;
}
```

### Sizing and input

- The page's viewport is the size of the `HtmlView`. `html, body { height: 100%; }` makes the body fill the view.
- One CSS pixel is one pixel of the Control. With the project's stretch mode set to `canvas_items`, the whole UI scales
  with the window like any other 2D UI.
- The `background` of `html` and `body` is transparent unless you set one, so a HUD can sit over a 3D scene.
- A view takes all mouse input inside its rectangle, except over nothing but a transparent root or body, which lets the
  mouse through to what is under the view while `mouse_passthrough_empty` is on (the default). For a view that must never
  block the game behind it, set `mouse_filter` to `Ignore`.
- A button, a link with an `href`, an input, or any element with a `tabindex` takes keyboard focus. Tab moves focus,
  Enter and Space activate it, and the `ui_*` actions move it on a gamepad (see
  [Scripting](HTML-CSS-UI-Scripting#keyboard-and-gamepad)).
- On a touch screen a tap is a `click`, a drag scrolls with inertia, and a text field opens the platform's virtual keyboard.

### Hot reload

`HtmlDocument` and `CssStyleSheet` emit `changed` when their file is reloaded, and a view using them applies the new
version at once. Edit the CSS in your editor, switch to the running game (or reimport in the editor) and the screen
restyles without a restart. Script changes still need a restart, as for any scene.

## Limits worth knowing before a jam

- There is no JavaScript. `<script>` elements do nothing, and `javascript:` links do nothing.
- A few CSS properties are not supported, `zoom`, `will-change` and `shape-outside` among them. The full list is in
  [CSS Support](HTML-CSS-UI-CSS-Support#not-supported), so check it before you design around one.
- Layout is fast but not free (see [Performance](HTML-CSS-UI-Performance)). A screen with a few hundred elements is
  nothing. A list of thousands of rows is not what this is for; page it, or only create the rows that are visible.
- On the web, input method editors (for Chinese, Japanese and Korean text) and the virtual keyboard's exact behaviour in
  text fields have had less testing than the rest.

### Fixed limits

Besides the `max_*` limits of `HtmlView`, a few are built in, so one odd line of CSS cannot crash or freeze the game. A page that
stays inside them never notices, and where one is passed there is one warning.

- `An+B` numbers in selectors such as `:nth-child()` are clamped to the range of a 32-bit integer.
- A grid line number or span is clamped to 10000, a track list keeps at most 10000 tracks, and a grid of more than 16 million
  cells gets no occupancy table (auto-placement then no longer avoids overlaps for items outside it).
- A table has at most 1000 columns: a cell that starts past the last stacks on it, and a `colspan` stops there.
- Conditions in `@media`, `@container` and `@supports` nest at most 32 parentheses deep. A deeper one is unknown (never true), or
  false for `@supports`.
- Custom properties chain at most 256 `var()` references deep, and a value made by `var()` has at most 65536 tokens. Past either
  the property is invalid at computed-value time.
- The `@import` rules of a page load at most 256 style sheets in all.
- `bind:for` reads at most `max_dom_nodes` items.

## Pages

| Page | Contents |
| --- | --- |
| [Manual](HTML-CSS-UI-Manual) | Step by step tutorials: a first menu, layout recipes, theming, events, forms, components, hosting Godot nodes, localisation, animation, debugging, export, performance and migrating from Control UI |
| [Scripting](HTML-CSS-UI-Scripting) | `HtmlView`, `HtmlElement` and `HtmlEvent`, `on:<event>` attributes, listeners, capture and bubble, forms, keyboard and gamepad focus, `<godot-slot>` |
| [CSS Support](HTML-CSS-UI-CSS-Support) | Selectors, properties, units and at-rules that work, what does not yet, and the Godot extensions |
| [Editor](HTML-CSS-UI-Editor) | The UI main screen: preview, DOM tree, Styles panel, attributes, events and source patching |
| [Performance](HTML-CSS-UI-Performance) | What a page costs to style, lay out and paint, and how to keep it cheap |
| [Jam Cheatsheet](HTML-CSS-UI-Jam-Cheatsheet) | Ten snippets for the things a game UI needs most |

## See also

- [HTML + CSS UI Scripting](HTML-CSS-UI-Scripting)
- [HTML + CSS UI CSS Support](HTML-CSS-UI-CSS-Support)
- [HTML + CSS UI Editor](HTML-CSS-UI-Editor)
- [HTML + CSS UI Performance](HTML-CSS-UI-Performance)
- [HTML + CSS UI Jam Cheatsheet](HTML-CSS-UI-Jam-Cheatsheet)
- [CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS) (MDN). Most of it applies as written; the support
  page says where it does not.
