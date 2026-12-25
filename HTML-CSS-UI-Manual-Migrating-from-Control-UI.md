This page is for someone who knows Godot's `Control` nodes and wants to know where everything goes in an HTML UI: what replaces a `Container`, a `Theme`, a signal, a node path.

You will learn:

- how the layout ideas of Containers map to flex, grid and padding;
- how a Theme and its StyleBoxes become CSS;
- how signals become `on:` handlers and listeners;
- the other differences that catch people out;
- what to keep as Controls.

## The model, in one paragraph

In a Control UI every box is a node, and layout is the job of Container nodes that arrange their children. In an HTML UI the boxes are elements in a text file, the layout is CSS on those elements, and one `HtmlView` node draws the lot. You still have a scene, a script and `Control` properties (the view *is* a `Control`), but a screen of forty buttons and labels is one node plus a file, not a tree of forty. The two are not exclusive: a page can host a Control ([Hosting Godot nodes](HTML-CSS-UI-Manual-Hosting-Godot-Nodes)), and a Control UI can have an `HtmlView` in one corner.

## Layout

| Godot | HTML and CSS |
| --- | --- |
| `HBoxContainer` | `display: flex;` (a row is the default direction) |
| `VBoxContainer` | `display: flex; flex-direction: column;` |
| `separation` theme constant | `gap: 0.5rem;` |
| `GridContainer` (`columns = 4`) | `display: grid; grid-template-columns: repeat(4, 1fr);` |
| A grid that adds columns as it widens | `grid-template-columns: repeat(auto-fill, minmax(4.5rem, 1fr));` |
| `FlowContainer` | `display: flex; flex-wrap: wrap;` |
| `MarginContainer` | `padding: 1rem;` on the parent, or `margin` on the child |
| `CenterContainer` | `display: grid; place-items: center;` |
| `ScrollContainer` | `overflow: auto;` with a fixed height (or `max-height`) |
| `PanelContainer`, `Panel` | Any element with a `background`, `border`, `border-radius` and `padding` |
| `HSplitContainer`, `TabContainer`, `Tree` | No equivalent: build with flex and classes, or host the Control in a `<godot-slot>` |
| Size flag `Expand` (stretch ratio 2) | `flex: 2;` |
| Size flag `Fill` | `align-self: stretch;` (the default in flex) |
| Size flag `Shrink Center` | `align-self: center;` or `margin: auto;` |
| `custom_minimum_size` | `min-width`, `min-height` |
| Anchors and offsets | `position: absolute; inset: ...;` in a positioned parent, or `position: fixed;` for the view; for the corners of a screen, grid areas (see [Layout recipes](HTML-CSS-UI-Manual-Layout-Recipes#recipe-1-a-hud-in-four-corners)) |
| `z_index` | `z-index` |
| `visible = false` | `display: none` (no space) or `visibility: hidden` (space kept); or the `hidden` attribute with `[hidden] { display: none; }` |
| `clip_contents` | `overflow: hidden` |
| Anchors preset on the `HtmlView` | The same as for any `Control`: it is the one box you anchor |

## Nodes to elements

| Control node | Element |
| --- | --- |
| `Label` | `<p>`, `<span>`, `<h1>` to `<h6>`; `text_content` instead of `text` |
| `RichTextLabel` | Inline elements in the page: `<strong>`, `<em>`, `<a>`, `<br>`, `<kbd>`; `inner_html` for a string of markup |
| `Button` | `<button>` |
| `CheckBox`, `CheckButton` | `<input type="checkbox">` with a `<label>` |
| `OptionButton` | `<select>` with `<option>` |
| `HSlider`, `VSlider` | `<input type="range">` |
| `SpinBox` | `<input type="number">` |
| `LineEdit` | `<input type="text">` (also `password`, `email`, `search`) |
| `TextEdit` | `<textarea>` |
| `ProgressBar` | `<progress>`, or a `div` inside a `div` with a width (see [Animating](HTML-CSS-UI-Manual-Animating-from-GDScript)) |
| `TextureRect` | `<img src="...">`, or a `background-image` |
| `ColorRect` | A `div` with a `background` |
| `ItemList` | `<ul>` and `<li>`, built from script |
| `LinkButton` | `<a href>` |
| `GraphEdit`, `VideoStreamPlayer`, `SubViewportContainer` | Keep as a Control in a `<godot-slot>` |

## Theme to CSS

| Godot | CSS |
| --- | --- |
| A `Theme` resource | A stylesheet: one `.css` file, linked from the page |
| Theme colours and constants | Custom properties on `:root`: `--accent: #ffb02e;` and `var(--accent)` |
| A theme type variation | A class: `.danger { ... }` |
| Switching a theme | Toggle a class on `<html>` that sets the same custom properties ([Styling and theming](HTML-CSS-UI-Manual-Styling-and-Theming)) |
| `StyleBoxFlat` | `background`, `border`, `border-radius`, `box-shadow`, `padding` |
| `StyleBoxTexture` | `background-image: url(...)` with `background-size`; for a nine-slice, `border-image` (`border-image: url(panel.png) 16 fill / 16px`, with `-slice`, `-width`, `-outset` and `-repeat`) |
| Style box per state (`normal`, `hover`, `pressed`, `disabled`, `focus`) | `.btn`, `.btn:hover`, `.btn:active`, `.btn:disabled`, `.btn:focus-visible` |
| `font`, `font_size`, `font_color` | `font-family` (with `@font-face`), `font-size`, `color` |
| `modulate` | `opacity` (on the element) |
| Per-control `theme_override_*` | An inline style (`set_style()`) or a class; prefer the class |
| `Tween` of a property | A CSS `transition`, or still a `Tween` ([Animating](HTML-CSS-UI-Manual-Animating-from-GDScript)) |
| `AnimationPlayer` on a Control | `@keyframes` with `animation`, for properties that CSS can animate |

## Converting a scene

An existing scene of Controls can become a first page. Right-click the `.tscn` in the FileSystem dock and choose **Convert to HTML UI...**, or run `godot --headless --scene-to-html res://menu.tscn res://ui/menu`, or call `HtmlSceneConverter.convert_scene()` from an `EditorScript`. It writes `menu.html`, `menu.css`, `menu.gd` (a script stub with a method for every signal the scene connects) and `menu_theme.css`, with `menu_assets/` beside them.

The page looks like the scene before anyone edits it. Every control is drawn from the theme the engine uses for it (the node's overrides, the themes above it, the project's theme and Godot's default theme), written as a complete rule set so that no browser style shows through. A `StyleBoxFlat` becomes CSS; any other style box is saved as a `.tres` file and drawn with `-godot-stylebox`, so it is the theme's own box. The hover, pressed, disabled and focus looks are pseudo-classes, fonts and icons are copied beside the page, and a look shared by several nodes is one class in `menu_theme.css`: change the class and every node that has it follows. Layout is mapped as in the table above (anchors to `calc()`, boxes to flex, grids to grid), including the minimum sizes the controls report and the split offset of a `SplitContainer`.

What a page cannot copy is listed in the result and in the console: the items of a `Tree` and of a `MenuButton` (a script makes them), a `GraphEdit` (the page has a labelled empty box) and the indeterminate `ProgressBar`. Text can sit a pixel off the scene, because the page and the controls rasterise a glyph on slightly different sub-pixel positions.

## Signals to handlers

| Godot | HTML UI |
| --- | --- |
| `button.pressed.connect(f)` | `<button on:click="f">`, or `element.add_event_listener("click", f)` |
| `toggled(on)` | `on:click`, then read `checked` |
| `LineEdit.text_changed(text)` | `on:input`; read `event.current_target.value` |
| `LineEdit.text_submitted` | `on:submit` on the `<form>`, or `keydown` for `Enter` |
| `Slider.value_changed(v)` | `on:input` on the range |
| `OptionButton.item_selected(i)` | `on:change` on the `<select>`; read `value` |
| `mouse_entered` / `mouse_exited` | `on:mouseenter` / `on:mouseleave` (or `mouseover` / `mouseout`, which bubble) |
| `focus_entered` / `focus_exited` | `on:focus` / `on:blur` (`focusin` / `focusout` bubble) |
| `gui_input(event)` | `on:mousedown`, `on:mouseup`, `on:keydown`, `on:wheel` ... |
| A custom signal on a child scene | A [component](HTML-CSS-UI-Manual-Components), or an event you make with `HtmlEvent.create()` and send with `dispatch_event()` |
| Connecting in the editor's Node dock | The editor's **Events** tab (see [Debugging](HTML-CSS-UI-Manual-Debugging#4-read-and-edit-attributes-and-events)): it writes the attribute and a stub |

## Code, side by side

Reading and writing a setting row, as Controls:

```gdscript
# Control UI
@onready var volume: HSlider = $Panel/VBox/Volume
@onready var label: Label = $Panel/VBox/VolumeLabel

func _ready() -> void:
	volume.value_changed.connect(_on_volume_changed)

func _on_volume_changed(value: float) -> void:
	label.text = "Volume %d" % value
```

and with an `HtmlView`:

```html
<label for="volume">Volume <output id="volume-out">80</output></label>
<input id="volume" type="range" min="0" max="100" value="80" on:input="_on_volume_input">
```

```gdscript
# HTML UI
func _on_volume_input(event: HtmlEvent) -> void:
	get_element_by_id("volume-out").text_content = event.current_target.value
```

The differences to notice: there is no node path (`$Panel/VBox/Volume`), because the element is found by id or selector, and there is no `connect()`, because the page names the handler. The handler takes an `HtmlEvent`, whose `current_target` is the element it was set on.

## Things that catch people out

- **Nothing is a node.** `get_node()`, `$`, groups and `@export` node references do not reach page elements. Use `get_element_by_id()`, `query_selector()` and `query_selector_all()`.
- **Handles go stale.** An `HtmlElement` becomes invalid when the element is removed. Check `is_valid()` if you keep one across a rebuild, and use `is_same()`, not `==`.
- **Text is `text_content`**, and it never parses HTML. Use it for anything a player typed.
- **There is no tree-order focus neighbour setup.** Focus moves by the position on screen. Set `tabindex` for what is not a button, and call `focus()` on the first thing when a screen opens.
- **Sizes are in CSS pixels and `rem`**, relative to the view, not to the window.
- **The view is a `Control`.** `mouse_filter`, `modulate`, `position`, `size`, `visible` and a `Tween` on any of them work on the whole screen. `mouse_filter = Ignore` is how a HUD never blocks the game.
- **Translation is automatic.** The text of a page, and its `placeholder`, `title`, `alt` and `aria-label` attributes, are looked up in Godot's translations as a `Control`'s text is. `translate="no"` leaves an element alone and `data-tr="KEY"` names a key, as in [Localisation](HTML-CSS-UI-Manual-Localisation). Text you write from script (`text_content`, `bind:text`) is yours to translate with `tr()`.
- **Layout is lazy.** A change is laid out at the end of the frame. Reading a position straight after needs `update_now()`.
- **Fonts and system fonts.** There are no theme fonts. Declare `@font-face`.

## What to keep as Controls

Keep a `Control` for what HTML is bad at and Godot is good at: a `GraphEdit`, a `Tree` or a `ColorPicker` you do not want to rebuild, a `VideoStreamPlayer`, a `SubViewportContainer` with a 3D scene, a custom `_draw()` control. Host it in a `<godot-slot>` and the page lays it out.

## See also

- [Your first HTML UI](HTML-CSS-UI-Manual-First-UI), for the whole flow once
- [Scripting](HTML-CSS-UI-Scripting), [CSS Support](HTML-CSS-UI-CSS-Support)
- Class reference: [HtmlView](HTML-CSS-UI-Class-HtmlView), [HtmlElement](HTML-CSS-UI-Class-HtmlElement), [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent)
- [Manual index](HTML-CSS-UI-Manual)

## Tabs, splitters, menus and trees

`TabContainer` and `TabBar` become `role="tablist"`/`tab`/`tabpanel`, `SplitContainer` a focusable `role="separator"`,
`MenuBar` and `PopupMenu` `role="menubar"` and `role="menu"` popovers, and `Tree` the UI kit's `<ui-tree>`. See
[Tabs, split panes, menus and trees](HTML-CSS-UI-Manual-Widgets).
