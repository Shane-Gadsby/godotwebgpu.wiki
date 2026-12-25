In this tutorial you will find out why an element looks the way it does, with the editor's **UI** screen, and then from a script in the running game.

You will learn:

- how to open a page in the UI screen and select an element;
- how to read the Styles panel to see which rule set a value, and which one lost;
- how to change a value and see the result, and how the change reaches your file;
- how to check a layout at phone size;
- what to look at in the Output panel;
- how to ask the page questions from GDScript.

![The UI main screen with the Options button selected](images/html-ui/debug-editor.png)

## 1. Open the page

1. In the FileSystem dock, double-click `menu.html` (the menu from [Your first HTML UI](HTML-CSS-UI-Manual-First-UI)). The **UI** tab at the top of the editor, next to 2D, 3D and Script, opens and shows the page.
2. The toolbar above the preview has a **device** menu (1920 x 1080, 1280 x 720, a 390 x 844 phone, or a custom size) and a **zoom** menu. **Fit** is the one to leave on.

The preview is the same code that runs in the game, so hover, `:active`, focus and animations all work in it. Try a state by using it.

## 2. Select an element

Click an element in the preview, or click its row in the **DOM** tree on the left. The preview draws a box-model overlay over it: the margin in orange, the border in yellow, the padding in green and the content in blue, with its tag, class and size in a label. In the screenshot, the **Options** button is `button.btn`, 256 by 48.

The box-model diagram at the bottom right shows the same numbers: this button has 2 px of border, 12 px of vertical padding and 24 px of horizontal padding, which is `padding: 0.75rem 1.5rem` at a 16 px root size. If a box is not the size you expected, this is where you find out whose padding or margin is in the way.

## 3. Read the Styles panel

The **Styles** tab on the right lists every rule that matches the selected element, from the most specific down. Each has its selector and where it came from:

- the element's own **style attribute**;
- a rule in a `<style>` block of the page;
- a rule in a **linked stylesheet** (shown by file name, here `menu.css`);
- the **user agent** defaults, which are read-only.

For the Options button the panel shows `.btn:hover` first, because the mouse is over it (it is also what turned the button orange in the preview), then `.btn`, then the user agent's `button` rules. A declaration that another rule overrides is shown in grey. That is the answer to the question "why is my padding not applying": the grey one lost, and the one above it won.

You can edit from here:

- **Double-click a value**, type, and press Enter. Clear the value to remove the declaration.
- Type a property and a value at the bottom and press **Add inline** to put it in the element's `style` attribute.

> **Warning:** Editing a declaration that comes from a linked `.css` file edits that file, so every element that uses the rule changes, permanently. That is the same as a browser's developer tools, except that these are your files. Each change is one step on the editor's undo history (Ctrl+Z).

## 4. Read and edit attributes and events

The **Attributes** tab lists the attributes of the selected element:

![The Attributes tab: class btn and on:click _on_options](images/html-ui/debug-editor-attributes.png)

`on:click` is there, naming `_on_options`. If a button does nothing, check here first that the handler is named, and spelled the same as the method in the script. The **Events** tab has a **Connect** button for every event type. It writes the `on:<type>` attribute and adds a method stub to the script of the `HtmlView` that shows the document, the way the Signals dock does.

## 5. The source stays the truth

Nothing the UI screen does keeps a hidden copy of the page. Each edit is a text patch of your `.html` or `.css` file, which is saved, and the preview is reloaded. A patch changes only the bytes it needs to: comments, blank lines, quote style and attribute order survive. So it is safe to use on pages you also edit by hand, and the diff is only what you changed. The **Source** toggle in the toolbar shows the file's text; typing there reparses the page after a short pause.

Full details are on the [Editor](HTML-CSS-UI-Editor) page.

## 6. Check a phone

Switch the device menu to **390 x 844**. The viewport of the page changes, which is what `@media (width ...)`, `vw` and `vh` read, so a layout with a media query shows its phone rules at once. Container queries follow the size of their box. See [Layout recipes](HTML-CSS-UI-Manual-Layout-Recipes#recipe-5-a-screen-that-adapts).

## 7. The Output panel

The page tells you when something is wrong:

```
WARNING: HtmlView: on:click="_on_credtis": no such method on the view's script or its scene owner.
```

That is a typo in a handler name. It is printed the first time the event fires, not when the page loads. Other problems are plain CSS ones: a rule or a declaration the parser does not understand is skipped, as in a browser, and the rest of the stylesheet still applies. If a style does nothing, look at the Styles panel for it: a skipped declaration is not listed.

### The same page in Chrome DevTools

Chrome's DevTools can attach to the page open on the UI screen. Turn on **Editor Settings > Network > Html Ui Devtools > Enable** (off by default; a one-shot command-line run such as `--import` or `--export-release` never opens the listener), open `chrome://inspect` in Chrome, choose **Configure...**, add `localhost:9333`, and click **inspect** on the page.

- **Elements and Styles** read and edit the page; **Computed** reads it. Selection, hover and the pick tool are shared with the UI screen, and every edit goes into your file as one undo step.
- **Layout** draws grid and flex overlays. **Rendering** tries light or dark, reduced motion and more contrast, and puts your settings back when it closes.
- **Console** lists style warnings, bindings that cannot be read, and missing files and fonts. It answers `$0`, `$('selector')` and `$$('selector')`; there is no JavaScript.
- **Accessibility** gives the name, role and states a screen reader would get.
- **Event Listeners** lists an element's handlers, each linked to its line.
- **Sources** and **Application** list the files the page loads, and mark the ones that are missing. **Rendered Fonts**, in Computed, says which font draws the text.
- **Animations** plays, pauses, scrubs and slows the page's CSS animations and transitions. Drag a bar to change its delay or duration, and it goes into your style sheet as one undo step. Styles edits the `@keyframes` too.
- **Performance** records each update with its style, layout and paint work. **Show paint flashing**, in Rendering, flashes whatever an update paints again: the quickest way to see a change that repaints more than it should.

If a click does nothing, select the element and type `$0.pointer` in the console. It says whether a click at the middle of the element reaches it, and what is in the way if not. `$0.bindings` does the same for data bindings: what each one reads from the sample model, or why it cannot.

The preview does not run your scripts, so a handler can only fail in the running game. Only this PC can connect.

**The running game is in the same list.** Press **Run Project**, and `chrome://inspect` shows one entry for each `HtmlView`, such as `Game: hud.html (/root/Main/Hud)`. Here your scripts run: Elements follows what they change, Console lists handlers that fail, and the pick tool works on the game's window. It keeps answering while the game is paused or stopped at a breakpoint.

- A change to a rule in **Styles** shows in the game and is written to your style sheet.
- A change to an element, an attribute, text or `element.style` stays in the game, and is gone when the page loads again.

**See the page inside DevTools.** The screencast button at the top of DevTools shows the page as a live picture, for the UI screen's page and for a running game. Hover, clicks, the wheel and keys in the picture go to the page, and the pick tool works on it. Nothing is captured while the picture is closed. It needs something to show: there is no picture of a hidden view or a minimised window. On the UI screen, the picture includes the editor's own highlight, and a click also selects the element, as it does in the preview.

**An exported game on a device** can be inspected too, only when the export asks for it: see [DevTools on a device](#devtools-on-a-device) below.

### DevTools on a device

You tune a screen best on the screen it is for. An exported game on a phone, a handheld or another PC can show its pages in the same DevTools list, with the same editing, and a change to a rule is written into your style sheet by the editor. The game never writes a file, and it listens on nothing: it connects *out* to the editor, so there is no port to open on the device. Turn on **Editor Settings > Network > Html Ui Devtools > Enable** first.

- **A debug export** carries it by default. The export option **Html Ui > Devtools > Enable** is on (the export dialog warns while it is), and the game connects to the editor's remote debugger: `--remote-debug tcp://<editor>:6007`, **Deploy with Remote Debug**, or with a cable `adb reverse tcp:6007 tcp:6007`. Untick it to leave it out.
- **A release export** has no remote debugger, so it carries DevTools **only when you ask**. On that export preset turn on **Html Ui > Devtools > Enable In Release** and set **Release Editor Address** (`host:port`, by default `127.0.0.1:9334`, which a cable reaches with `adb reverse tcp:9334 tcp:9334`; on a network, your PC's address). Then turn on **Editor Settings > Network > Html Ui Devtools > Device Link Enable**; the editor then listens on **Device Link Bind Address** and **Device Link Port** (`127.0.0.1` and 9334; give it the PC's own address, or `*`, for a device on your network). Until you do both, nothing in a release export or in the editor listens or connects, and a release export made with the option off opens no network connection at all. The release template has to have been built with the scons option `html_ui_release_devtools`, which is on by default. The release template must also be built with `html_ui_release_devtools=yes`: the SCons option is off by default, unlike earlier builds of this fork.

Each export carries a token that the editor of the project remembers. A game is listed only when it has proved it holds one of your project's tokens, and the editor proves the same to the game, so a wrong token on either side gets nothing and a wrong proof ends the connection. An export takes one DevTools client at a time, and the Layout panel's overlays are not drawn on the device. The connection is not encrypted: use a cable or a network you trust, and **never give players a build that was exported with DevTools on**, because whoever holds it holds the token.

On the web, a release export can reach `ws://127.0.0.1` from any page, but a page loaded over `https` cannot connect to another address: load it over `http`, or use the loopback.

DevTools and binding warnings use the source position each view keeps for its elements and attributes. A game that never opens these tools can turn off `html_ui/debug/keep_source_spans` (see [Performance](HTML-CSS-UI-Performance)).

## 8. Ask the page from a script

The Styles panel is for a page you can open. For a page in a running game, the same questions are methods. This script prints what the page knows about the focused element when you press **F9**:

```gdscript
extends HtmlView


func _ready() -> void:
	update_now()
	get_element_by_id("play").focus()


func _on_play() -> void:
	pass


# F9 prints what the page knows about the focused element: where it is, what it resolved to, and which rules set it.
func _unhandled_key_input(event: InputEvent) -> void:
	if event is InputEventKey and event.pressed and event.keycode == KEY_F9:
		var element := get_focused_element()
		if element == null:
			print("nothing is focused")
			return
		print("<%s id=%s class=%s>" % [element.get_tag_name(), element.get_id(), element.get_attribute("class")])
		print("  box: ", element.get_bounding_rect())
		print("  display: ", element.get_computed_style("display"), ", color: ", element.get_computed_style("color"))
		for d in element.get_matched_declarations():
			if d.kind != "ua" and not d.overridden:
				print("  %s { %s: %s }  (%s)" % [d.selector, d.property, d.value, d.kind])
```

Pressing F9 with the Play button focused prints:

```
<button id=play class=btn primary>
  box: [P: (352.0, 189.0), S: (256.0, 48.0)]
  display: block, color: rgb(234, 240, 255)
  .btn.primary { border-color: var(--accent) }  (link)
  .btn { transition: background-color 0.15s ease-out, transform 0.12s ease-out }  (link)
  .btn { border-radius: 0.5rem }  (link)
  ...
```

- `get_bounding_rect()` is the border box in the view's space. Call `update_now()` first if you have only just changed the page.
- `get_computed_style(property)` is what the cascade resolved to.
- `HtmlElement.get_matched_declarations()` lists, for one element, every declaration that matches it, as dictionaries with `kind` (`"style"`, `"link"`, `"ua"`), `selector`, `property`, `value`, `important` and `overridden`. It is what the Styles panel is made from.
- `HtmlView._dump_layout()` is a dictionary of every box in the page (position, size, tag, path and text fragments). It is what the module's own tests compare with Chrome.
- `get_focused_element()` says where the focus is, which answers "why did Enter do that".

> **Tip:** Hide the debug key in a build you ship: wrap the block in `if OS.is_debug_build():`.

## Checking every page from the command line

`godot --headless --path <project> --html-check` checks every `.html` and `.css` of a project: syntax, missing files,
unknown handlers, components and variables, and each page loaded at each `--size` and `--check-locale`. Name files to
check only them.

## A checklist for "it does not look right"

1. Select it in the UI screen. Is the box the size you meant? (Box model.)
2. Is the declaration you wrote in the list, or is it grey? (Specificity: a class beats a tag, an id beats a class, and a later rule beats an earlier one of the same weight.)
3. Is it in the list at all? If not, the selector does not match: check the class, the nesting, and that the stylesheet is linked.
4. Is the stylesheet one the page links? A relative `href` is resolved against the page's own path.
5. Does the value parse? Properties this module does not support are skipped: see [CSS Support](HTML-CSS-UI-CSS-Support#not-supported).

## What you learned

- The UI screen shows the same boxes as the game, the rules that matched and which lost, and writes edits back to your files as minimal patches.
- The Output panel names a handler that does not exist.
- `get_matched_declarations()`, `get_computed_style()` and `get_bounding_rect()` give a running page the same answers.

## See also

- [Editor](HTML-CSS-UI-Editor), the whole UI screen
- Class reference: [HtmlElement.get_matched_declarations()](HTML-CSS-UI-Class-HtmlElement#method-get-matched-declarations), [HtmlView._dump_layout()](HTML-CSS-UI-Class-HtmlView#method-dump-layout), [HtmlElement.get_bounding_rect()](HTML-CSS-UI-Class-HtmlElement#method-get-bounding-rect)
- [Manual index](HTML-CSS-UI-Manual)
