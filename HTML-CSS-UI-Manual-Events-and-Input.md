In this tutorial you will make a hotbar that answers to the mouse, the number keys, the arrow keys and a gamepad, and that writes what it hears into an event log.

You will learn:

- the three ways to hear an event: the `on:` attribute, `add_event_listener()` and the `html_event` signal;
- how one listener on a container serves every item in it (event delegation);
- what an `HtmlEvent` holds;
- how the keyboard and a gamepad move focus, and how to style it;
- what changes for touch, and how to let a player select and copy text.

![A hotbar with slot 5 selected, the focus on slot 2 and an event log](images/html-ui/events.png)

## 1. The page and the style

`events/events.html`:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="events.css">
</head>
<body>
	<main class="screen">
		<h1>Hotbar</h1>
		<p class="hint">Click a slot, press 1 to 6, or move with the arrow keys and press Enter.</p>

		<div id="hotbar" class="hotbar">
			<button class="slot" data-index="1">1</button>
			<button class="slot" data-index="2">2</button>
			<button class="slot" data-index="3">3</button>
			<button class="slot" data-index="4">4</button>
			<button class="slot" data-index="5">5</button>
			<button class="slot" data-index="6">6</button>
		</div>

		<button id="clear" class="clear" on:click="_on_clear">Clear log</button>

		<h2>Event log</h2>
		<div id="log" class="log"></div>
	</main>
</body>
</html>
```

`events/events.css`:

```css
html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
.screen { width: 36rem; margin: 0 auto; padding-top: 1.5rem; }
h1 { margin: 0; font-size: 1.6rem; }
h2 { margin: 1.25rem 0 0.5rem; font-size: 0.85rem; letter-spacing: 0.15em; text-transform: uppercase; color: #8d9ac4; }
.hint { color: #8d9ac4; }

.hotbar { display: flex; gap: 0.5rem; }
.slot {
	width: 4rem;
	height: 4rem;
	font-size: 1.2rem;
	color: #eaf0ff;
	background: #1a2036;
	border: 2px solid #36426e;
	border-radius: 0.5rem;
	transition: border-color 0.12s, transform 0.12s;
}
.slot:hover { border-color: #8d9ac4; }
.slot.selected { background: #ffb02e; border-color: #ffb02e; color: #261a00; }

/* Keyboard and gamepad focus get a ring. A mouse click does not. */
.slot:focus-visible { outline: 3px solid #fff; outline-offset: 3px; }
.slot:-godot-gamepad { outline-color: #38bdf8; }

.clear { margin-top: 1rem; padding: 0.4rem 0.9rem; color: #eaf0ff; background: transparent; border: 2px solid #36426e; border-radius: 0.4rem; }

.log { padding: 0.6rem 0.8rem; min-height: 8rem; background: #0b1024; border: 2px solid #2a3560; border-radius: 0.5rem; font-family: monospace; font-size: 0.85rem; line-height: 1.5; }
.log .line { color: #b8c3e6; }
.log .line:last-child { color: #ffb02e; }

/* Bigger targets while a controller is connected. */
@media (input: gamepad) {
	.slot { width: 5rem; height: 5rem; }
}
```

Two buttons use different tools to say the same thing. `Clear log` says `on:click` in the page, and the six slots say nothing: the script will listen on the container that holds them.

## 2. The script

`events/events.gd`:

```gdscript
extends HtmlView

const MAX_LINES := 7

var log_box: HtmlElement
var selected: HtmlElement


func _ready() -> void:
	log_box = get_element_by_id("log")

	# One listener on the container serves every slot, including ones added later.
	get_element_by_id("hotbar").add_event_listener("click", _on_hotbar_click)

	# Keys go to the focused element, or to <body> when nothing is focused, and bubble up from there.
	get_body().add_event_listener("keydown", _on_key)

	# A hover message on the container, using mouseover (which bubbles) and the related target.
	get_element_by_id("hotbar").add_event_listener("mouseover", _on_hover)

	# focusin bubbles (focus does not), so the container hears focus arriving on any slot, from keyboard or gamepad too.
	get_element_by_id("hotbar").add_event_listener("focusin", _on_focus)

	# The catch-all: every event, after the page has handled it.
	html_event.connect(_on_any_event)

	update_now()
	get_element_by_id("hotbar").get_first_child().focus()


func _on_hotbar_click(event: HtmlEvent) -> void:
	var slot := event.target.closest(".slot")
	if slot:
		_select(slot)
		_log("click on slot %s at %s" % [slot.get_attribute("data-index"), event.position.round()])


func _on_key(event: HtmlEvent) -> void:
	if event.key.length() == 1 and event.key >= "1" and event.key <= "6":
		_select(query_selector('.slot[data-index="%s"]' % event.key))
		_log("keydown %s" % event.key)


func _on_hover(event: HtmlEvent) -> void:
	var slot := event.target.closest(".slot")
	if slot:
		_log("hover slot %s" % slot.get_attribute("data-index"))


func _on_focus(event: HtmlEvent) -> void:
	var slot := event.target.closest(".slot")
	if slot:
		_log("focus slot %s" % slot.get_attribute("data-index"))


func _on_clear() -> void:
	log_box.inner_html = ""


func _on_any_event(event: HtmlEvent) -> void:
	if event.type == "click" and event.target.closest("#clear"):
		print("the clear button was clicked")


func _select(slot: HtmlElement) -> void:
	if selected and selected.is_valid():
		selected.remove_class("selected")
	selected = slot
	selected.add_class("selected")


func _log(text: String) -> void:
	var line := create_element("div")
	line.add_class("line")
	line.text_content = text
	log_box.append_child(line)
	while log_box.get_child_count() > MAX_LINES:
		log_box.get_first_child().remove()
```

Run it, click a slot, press **5**, press an arrow key. The log in the screenshot above is what that produces.

## How the three ways work

### The `on:<event>` attribute

`<button on:click="_on_clear">` calls `_on_clear` on the script of the view, or if that has no such method, on the owner of the scene. It works for every event type: `on:mouseover`, `on:keydown`, `on:input`, `on:submit`. The method can take the event, or no arguments at all.

The attribute holds a method name or a call with arguments: `on:click="buy"`, `on:click="select(3)"`, `on:click="key($event.key)"`.
`$event` is the event, and inside a `bind:for` the row's own names can be used: `on:click="select(item.id)"`.

```html
<button on:click="_on_level(3)">Level 3</button>
```

```gdscript
func _on_level(level: int) -> void:
	print(level)
```

In debug builds a bare method named by `on:` is looked up when the page loads; a missing one is reported with its file
and line and the nearest name (`Did you mean 'buy_item'?`), as in the editor's problems and `--html-check`.


A link to anything but a `#fragment` is not followed: the view emits `link_clicked(href, element)`, and you decide
(check the address before `OS.shell_open()`).


### `add_event_listener()`

```gdscript
element.add_event_listener("click", callable)
element.add_event_listener("click", _on_slot.bind(index))  # called as _on_slot(event, index)
element.remove_event_listener("click", callable)           # needs the same Callable
```

Use it for elements that you create from script, and when you will remove the listener later. The callable receives the event first, then anything you `bind()`. A callable that takes no arguments is called without the event.

### The `html_event` signal

`HtmlView.html_event` fires for every event after the page has dealt with it, unless something stopped it. Use it for what is true for the whole screen: a click sound, a debug overlay. The script above uses it only to print when the clear button is pressed.

## Event delegation

The hotbar does not have six listeners. It has one, on `#hotbar`. A click on a slot bubbles from the slot up to its container, and the container's listener finds out which slot with `event.target.closest(".slot")`:

```gdscript
func _on_hotbar_click(event: HtmlEvent) -> void:
	var slot := event.target.closest(".slot")
	if slot:
		_select(slot)
```

`closest()` is there because `target` is the deepest element under the pointer. If a slot had an icon inside it, `target` would be the icon. `closest(".slot")` walks up to the slot (or returns `null` when the click was between slots).

Delegation matters for lists you build from data: the one listener is there before the rows exist and stays correct as they come and go.

## The event object

An `HtmlEvent` is passed to every handler. The ones you will use most:

| Member | Holds |
| --- | --- |
| `type` | `"click"`, `"keydown"`, `"focusin"`, ... |
| `target` | The element it happened to |
| `current_target` | The element whose listener is running now. Use this, not `target`, in a handler on a container |
| `position` | Where the pointer was, in the view's space |
| `key`, `code`, `keycode` | The key as a DOM string (`"5"`, `"Enter"`), the physical key (`"KeyA"`) and Godot's `Key` |
| `shift_key`, `ctrl_key`, `alt_key`, `meta_key` | Modifiers |
| `delta` | Wheel movement |
| `stop_propagation()`, `prevent_default()` | Stop it reaching the parents; cancel the built-in action |

The event types are `click`, `dblclick`, `contextmenu`, `mousedown`, `mouseup`, `mousemove`, `mouseover`, `mouseout`, `mouseenter`, `mouseleave`, `pointerdown`, `pointerup`, `pointermove`, `wheel`, `keydown`, `keyup`, `focus`, `blur`, `focusin`, `focusout`, `input`, `change`, `submit`, `scroll`, `transitionend` and `animationend`.

> **Note:** `focus` and `blur` do not bubble, and neither do `mouseenter` and `mouseleave`. Listen for `focusin`, `focusout` and `mouseover` on a container, as the script does, to hear them for everything inside.

## Capture and bubble

An event goes down from the document to the target (capture), runs at the target, then goes back up (bubble). Ordinary listeners run on the way up. Pass `true` as the third argument to `add_event_listener()` to listen on the way down instead, which is the way to step in before the target sees an event. This blocks clicks outside a dialog:

```gdscript
get_body().add_event_listener("click", func(e: HtmlEvent) -> void:
	if modal_open and not e.target.closest("#dialog"):
		e.stop_propagation()
		e.prevent_default(), true)
```

## Gamepad and keyboard focus

The first thing the script does is give the screen a starting point:

```gdscript
update_now()
get_element_by_id("hotbar").get_first_child().focus()
```

After that, you write no navigation code:

- **Tab** and **Shift+Tab** move through the focusable elements in document order.
- The **arrow keys** and the gamepad **D-pad** (the `ui_up`, `ui_down`, `ui_left` and `ui_right` actions) move to the nearest focusable element in that direction. The arrangement on the screen decides where the focus goes, so a grid navigates as a grid. In the screenshot, pressing the left arrow moved the focus from slot 3 to slot 2.
- **Enter** and **Space** on a focused button, and the gamepad's bottom face button (A, Cross), send a `click`. That is why `on:click` is enough for all three.
- A button, a link, an input and anything with a `tabindex` are focus targets. A `div` is not, unless it has `tabindex="0"`. `display: none`, `visibility: hidden` and `disabled` elements are skipped.
- When nothing lies further in a direction the event is not used, so Godot's own focus navigation may take over, which lets a page hand the focus to a `Control` beside it.

Two bits of CSS in `events.css` are for the gamepad:

```css
.slot:focus-visible { outline: 3px solid #fff; outline-offset: 3px; }
.slot:-godot-gamepad { outline-color: #38bdf8; }

@media (input: gamepad) {
	.slot { width: 5rem; height: 5rem; }
}
```

- `:-godot-gamepad` matches the focused element when the focus was moved by the gamepad, so you can make the ring bolder for a player with no pointer.
- `@media (input: gamepad)` is true while a joypad is connected, and the page restyles itself when one is plugged in or out. Use it for larger targets and button prompts.

> **Warning:** Godot's `ui_cancel` action has no gamepad button in this engine, so a gamepad "Back" is yours to add. Test for `InputEventJoypadButton` with `JOY_BUTTON_B` in `_unhandled_input()`. Escape and hotkeys also go through `_unhandled_input()`, which is the usual Godot way: the view does not consume keys it has no use for.

> **Tip:** `focus_next_element()` and `move_focus()` on `HtmlView` move the focus from script, and `get_focused_element()` says where it is.

## Local co-op and split screen

`view.set_player_device(1, device_id)` gives a gamepad to player 1 (the `device` of its input events). Player 0 is the
keyboard, mouse, touch and every other pad. Players 1 to 7 each have a focused element of their own, moved by their pad
only, with their own `:focus`, `:focus-visible`, `focus`/`blur`, accept, `data-shortcut` and held-direction repeat.
A new player starts with nothing focused (the first push focuses one, or call `set_player_focus(1, el)`).

- `event.player` says whose an event is; `move_focus(dir, player)`, `focus_next_element(backward, player)` and
  `route_action(..., player)` act for one player; `clear_players()` returns to one focus.
- Style with `[data-focus-player~="1"]:focus-visible { outline-color: orange }` (players 1 to 7 are already ringed in a
  colour each). `data-player="1 2"` on a panel lets only those players in. `<godot-input action="accept" player="1">`
  shows that player's buttons.
- Not per player: an open `<select>` list or context menu, the virtual cursor, stick scrolling, drag and drop, text
  input. A modal dialog takes every player's focus. A second keyboard cannot be a player.

### Directions and shortcuts

- `nav-up`, `nav-down`, `nav-left`, `nav-right` (`auto` or `#id`) name where a direction goes from an element:
  `#play { nav-down: #quit }`. A missing, hidden, disabled or inert target is ignored.
- `accesskey="k"` acts on Alt+K (Ctrl+Alt+K on macOS). `data-shortcut="action"` clicks the element when that InputMap
  action is pressed, while the view has focus or is the top screen (like `BaseButton.shortcut`). A focused text field
  keeps the keys it types with.

## Touch

On a touch screen:

- a tap is a `click`;
- a drag scrolls a scrolling element, with inertia;
- a text field opens the platform's virtual keyboard.

A tap makes its `mousedown`, `mouseup` and `click` whether or not the project has `emulate_mouse_from_touch` on, as a browser does for one finger that did not travel, scroll, drag, pinch or long press. A drag scrolls the container that the finger's first movement past the touch slop points at, as in a browser: a carousel that is at its end in that direction hands the scroll to the one around it. A fling coasts at the speed of the finger's travel over its last 100 milliseconds, and a finger that rested before it lifted does not fling. On the web the on-screen keyboard also opens when the game is full screen.

`:hover` never matches on a touch screen, so a tap is the only way in: do not hide anything behind a hover. Give targets enough room for a finger: `min-height: 3rem` on a button costs nothing on a desktop.

### Selecting text by touch

A long press on plain page text selects nothing by default: the long press belongs to the page (`-godot-long-press`, `contextmenu`, a drag that picks up). A reader, a log or a help page wants what a phone browser does, so it is an option on the view, off until you turn it on:

```gdscript
$HtmlView.touch_text_selection = true   # or the project setting html_ui/gestures/touch_text_selection
```

With it on, a long press on text selects the word under the finger. Two drag handles appear at its ends (their touch targets are 48 px square), and a small bar offers **Copy** and **Select All**. Dragging a handle moves that end by character inside the word the press began on, then word by word. Hold a handle near the top or bottom edge of the scrolling area it is in and the area scrolls. The finger that made the selection keeps extending it until it lifts. Copy puts the text on the clipboard (each block of text on its own line) and ends the selection, as does a tap anywhere else. The strings are translatable, and `::selection { background-color: ... }` styles the highlight.

What the page sees: `-godot-long-press` first, as always. Cancel it (`prevent_default()`) and nothing is selected, so a page keeps any long press it wants. When text is selected, no `contextmenu` follows, no click, and the pointer ends with `pointercancel`. A finger on a handle or on the bar never reaches the page. Text that is not selected by a long press, and so keeps its long press: fields (they select their own text), buttons, links, draggable elements and anything with `user-select: none`. Put `user-select: none` on game chrome and leave it off body text.

From script, `get_selected_text()`, `clear_selection()` and `select_all_text()` do the same without a finger. Text inside a rotated or scaled element is not hit by a long press (text moved only by scrolling is).

## Logs, chats and selecting text

- Scroll anchoring is on, as in a browser (`overflow-anchor: auto`): content arriving above what you read does not
  move it. `overflow-anchor: none` turns it off.
- `-godot-scroll-follow: end` keeps a scroll container at its end as lines are added. Scroll up and it stays put;
  scroll back to the end and it follows again.
- Append with `element.insert_adjacent_html("beforeend", "<div>...</div>")`, which parses only the fragment.
  `inner_html` rebuilds the whole log. Escape what a player typed, or build the line with `create_element()` and
  `text_content`.
- Selecting page text with the mouse is off by default. Set `mouse_text_selection = true` on the view (project setting
  `html_ui/gestures/mouse_text_selection`): drag by character, double click a word, triple click a block, Shift+click
  to extend, Ctrl+C to copy. `user-select: none` is honoured and `user-select: all` selects an element in one click.

## What you learned

- `on:` for the common case, `add_event_listener()` for elements you create, `html_event` for everything.
- Put one listener on a container, and find the item with `closest()`.
- Focus and navigation work with no code, and are styled with `:focus-visible` and `:-godot-gamepad`.

## See also

- [Scripting](HTML-CSS-UI-Scripting#handling-events) and [Keyboard and gamepad](HTML-CSS-UI-Scripting#keyboard-and-gamepad)
- [CSS Support](HTML-CSS-UI-CSS-Support#godot-extensions), the Godot extensions
- Class reference: [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent), [HtmlElement.add_event_listener()](HTML-CSS-UI-Class-HtmlElement#method-add-event-listener), [HtmlView.move_focus()](HTML-CSS-UI-Class-HtmlView#method-move-focus)
- [Manual index](HTML-CSS-UI-Manual)
