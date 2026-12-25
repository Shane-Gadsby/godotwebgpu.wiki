**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

**Experimental:** this class may be changed or removed in future versions.

Records what a player does to an [HtmlView](HTML-CSS-UI-Class-HtmlView) or an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack) and writes it as an [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) script.

## Description

Listens to the input that reaches a view (or a stack of screens) while it records: clicks, double clicks, right and middle clicks, drags from one element to another, wheel turns, typed text, keys, and the actions of a pad or an input map. [`stop`](#method-stop) gives a GDScript that plays the session back with an [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) on its virtual clock, so a play session becomes a test that runs in continuous integration.

```
var rec := HtmlUIRecorder.create($HtmlView)
rec.start()
# ... play the game, or let a script drive it ...
var script: String = rec.stop()
rec.save("res://tests/recordings/shop_flow.gd")

# Later, in a test:
var ok: bool = load("res://tests/recordings/shop_flow.gd").run(HtmlUITester.create(view))
```

An element is named the way a test would name it, by what stays true when the page is edited, never by coordinates: its `id`, then a `data-test` (or `data-testid`, `data-cy`, `data-qa`) attribute, then its role and accessible name as a `{"role": "button", "name": "Buy"}` target, then a tag with a class, and only last its place in the page (`body > ul > li:nth-of-type(2)`); a line that has to use the place ends with a `# fragile` comment and is listed in [`get_warnings`](#method-get-warnings). An id or a class with a run of four digits is taken for a tool's and passed over. A click on the text inside a button is a click on the button.

The script waits where the player did. Before a step aimed at an element that was not on the page when the step before it began (a dialog that opened, a list that filled, a screen that came in), it writes `t.wait_for(...)`; before a step aimed at an element that was disabled then, `t.wait_for("#go:not(:disabled)")`. Recording an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack) also writes `t.wait_for_screen("res://ui/options.html")` before a step that began on another screen, and one at the end for the screen the last step opened, and the script is played with [`HtmlUITester.create_for_stack`](HTML-CSS-UI-Class-HtmlUITester#method-create-for-stack). A screen of a stack is recorded with its stack.

Text typed into a text field is one `type_text` step; other keys are `press_key` steps; a pad button or an [InputEventAction](https://docs.godotengine.org/en/stable/classes/class_inputeventaction.html) is a `press_action` step (the first `ui_*` action the button makes, or the first action; a pad that belongs to another player, see [`HtmlView.set_player_device`](HTML-CSS-UI-Class-HtmlView#method-set-player-device), is written with its player: `t.press_action(&"ui_accept", 0.0, 1)`). Turns of one mouse wheel become one `scroll` step. A click lands on the center of its element when played back: a slider or a map is not clicked at the point the player chose.

In the editor, the HTML UI tab of the debugger has a Record button: it records the view selected there in the running game, and when stopped writes the script to `res://tests/recordings/` and opens it.

The script is `extends RefCounted` with `static func run(t: HtmlUITester) -> bool`. It returns `false` when a step could not be done (a selector matched nothing, a wait timed out) and the reason is in [`HtmlUITester.get_failures`](HTML-CSS-UI-Class-HtmlUITester#method-get-failures). Not built in an export template made with `html_ui_tester=no`.

## Methods

| Returns | Method |
| --- | --- |
| void | [clear](#method-clear)() |
| [HtmlUIRecorder](HTML-CSS-UI-Class-HtmlUIRecorder) | [create](#method-create)(target: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)) static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_gdscript](#method-get-gdscript)() const |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [get_steps](#method-get-steps)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_warnings](#method-get-warnings)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_recording](#method-is-recording)() const |
| `Error` | [save](#method-save)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [start](#method-start)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [steps_to_script](#method-steps-to-script)(steps: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), source: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [stop](#method-stop)() |

## Signals

<a id="signal-step-recorded"></a>
### step_recorded(step: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))

Emitted for each step as it is recorded (a wait that comes before a step is its own step).

## Method Descriptions

<a id="method-clear"></a>
### void clear()

Forgets the steps recorded so far. [`start`](#method-start) does this too.

<a id="method-create"></a>
### [HtmlUIRecorder](HTML-CSS-UI-Class-HtmlUIRecorder) create(target: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)) static

Makes a recorder for `target`, an [HtmlView](HTML-CSS-UI-Class-HtmlView) or an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack). A view that is a screen of a stack records its stack. Nothing is recorded until [`start`](#method-start). Null, with an error, for any other node.

<a id="method-get-gdscript"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_gdscript() const

The script for the steps recorded so far.

<a id="method-get-steps"></a>
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) get_steps() const

The steps recorded so far, as the script is made of them. Each is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with a `type` (`click`, `double_click`, `drag`, `type`, `key`, `action`, `scroll`, `wait_for` or `wait_for_screen`) and what the type needs: `target` (a selector, or a `{"role", "name"}` Dictionary), `to`, `text`, `key`, `shift`, `ctrl`, `alt`, `action`, `button`, `dx`, `dy`, `document`, and `fragile`. A script can be made again from edited steps with [`steps_to_script`](#method-steps-to-script).

<a id="method-get-warnings"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_warnings() const

One line for each step that names its element by its place in the page, which breaks when the page is rearranged: give the element an `id` or a `data-test` attribute.

<a id="method-is-recording"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_recording() const

Whether [`start`](#method-start) was called and [`stop`](#method-stop) was not.

<a id="method-save"></a>
### `Error` save(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Writes [`get_gdscript`](#method-get-gdscript) to `path`, making the folder if it is missing.

<a id="method-start"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) start()

Starts recording from the page as it is now (what is on it then is what the first step does not wait for). Forgets earlier steps. `false` when it is already recording or the view is gone. Any number of recorders may record at once.

<a id="method-steps-to-script"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) steps_to_script(steps: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), source: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

The script for a list of steps as [`get_steps`](#method-get-steps) gives them, with `source` named in its first comment.

<a id="method-stop"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) stop()

Stops recording and returns the script. A stack's last screen change is written as a final wait.

---
*Generated from `modules/html_ui/doc_classes/HtmlUIRecorder.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
