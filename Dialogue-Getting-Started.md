A first conversation, from an empty `.talk` file to words on the screen. It takes about ten minutes and uses only what is in the engine: a `.talk` file, a `DialogueRunner`, and either the UI kit's ready-made box or a page of your own.

The story: a lighthouse keeper called Marra asks you to carry her failing lantern up the stairs. You can say yes, say not today, or buy oil if you have the coins.

## 1. Write the conversation

Make a folder `res://dialogue/` (the editor looks there by default) and a file in it called `lantern.talk`. Double-click it in the FileSystem dock: it opens on the **Dialogue** main screen, with the text on the left and a node graph on the right. Type this into the text side:

```text
// res://dialogue/lantern.talk
speaker keeper "Marra" color:#e6b450
speaker narrator ""

node start {
    narrator: The lighthouse stairs are steep and the air smells of oil.  #id:lan-0001
    keeper (tired): The lantern is failing.  #id:lan-0002
    keeper (hopeful): Will you carry it up for me?  #id:lan-0003
    - I will.  #id:lan-0004 {
        set Quest.lantern = "carried"
        keeper: Then take it, and mind the wick.  #id:lan-0005
        -> END
    }
    - Not today.  [once]  #id:lan-0006 {
        keeper (tired): Then it goes dark with me.  #id:lan-0007
        -> start
    }
    - I can buy oil.  [if Player.coins >= 3] [locked "Costs 3 coins"]  #id:lan-0008 {
        set Player.coins -= 3
        keeper: That will last the night.  #id:lan-0009
        -> start
    }
}
```

What each part does:

| Line | Meaning |
| --- | --- |
| `speaker keeper "Marra" color:#e6b450` | Declares who can speak: the id used in lines, the name shown, and any properties (`color`, `portrait`, `voice`, your own) |
| `node start {` | A named block of the conversation. A runner begins at `start` unless you name another |
| `keeper (tired): The lantern is failing.` | A line: speaker, an optional mood in brackets, the text. The mood reaches the UI (a portrait can follow it) |
| `- I will. {` | A choice, with its own block that plays when it is taken |
| `set Quest.lantern = "carried"` | Writes to the game: `Quest` is an object you hand to the conversation |
| `-> END` / `-> start` | Ends the conversation, or jumps to a node (jumping to `start` loops) |
| `[once]` | The choice disappears after it has been taken |
| `[if Player.coins >= 3]` | The choice only shows when the condition is true |
| `[locked "Costs 3 coins"]` | Shows the choice greyed, with that reason, when the `[if]` is false, instead of hiding it |
| `#id:lan-0004` | The line's permanent ID, used by translations and voice-over |

You can leave the IDs off while you write and let the editor add them: **Node > Add line IDs**. Every line and choice gets one, and an ID is never reused.

## 2. Check it

The **Problems** tab at the bottom of the Dialogue screen lists what is wrong with the file, with a **Fix** button for the common ones (a jump to a node that does not exist, an undeclared speaker, a missing line ID). The same check runs from the command line, so a build server can use it:

```bash
godot --headless --path . --dialogue-check res://dialogue/lantern.talk
```

It prints `file:line:column: severity: message [code]` and exits with 1 if there is an error. See [Testing Tools](Dialogue-Testing-Tools).

Press **Play** in the toolbar to try the conversation inside the editor, from the node under the text cursor. The panel on the right lists the variables the file reads (`Quest.lantern`, `Player.coins`): type a value, such as `5` for `Player.coins`, and the locked choice opens up.

## 3. Play it from code

A `DialogueRunner` is a node. Give it a `DialogueResource` (what `load()` returns for a `.talk` file), a node name and a **context**: the objects the file reads and writes by name.

```gdscript
extends Node

var quest := {"lantern": ""}
var player := {"coins": 1}
var runner := DialogueRunner.new()


func _ready() -> void:
	add_child(runner)
	runner.line_started.connect(_on_line_started)
	runner.choices_presented.connect(_on_choices_presented)
	runner.finished.connect(func(reason: String) -> void: print("The conversation ended: ", reason))
	var err := runner.start(preload("res://dialogue/lantern.talk"), "start", {"Quest": quest, "Player": player})
	if err != OK:
		push_error("The conversation did not start: %s" % error_string(err))


func _on_line_started(line: Dictionary) -> void:
	print(line["speaker_name"], ": ", line["plain"])


func _on_choices_presented(choices: Array) -> void:
	for choice in choices:
		var reason: String = choice["reason"]
		print("  ", choice["index"] + 1, ". ", choice["plain"], ("  (" + reason + ")") if choice["locked"] else "")


# The game decides how the player moves on. Here: accept goes on, the number keys choose.
func _unhandled_input(event: InputEvent) -> void:
	if not runner.active:
		return
	if event.is_action_pressed("ui_accept") and runner.can_advance:
		runner.advance()
	elif event is InputEventKey and event.pressed and event.keycode >= KEY_1 and event.keycode <= KEY_9:
		runner.choose(event.keycode - KEY_1)
```

Four things to notice:

- `start()` returns an `Error`. A file with syntax errors does not play (`ERR_PARSE_ERROR`), a missing node is `ERR_DOES_NOT_EXIST`. Always check it.
- The runner **waits**. At a line it stops until `advance()`, at choices until `choose(index)`. It never advances on its own, so the game controls the pace.
- The `context` is how the file reaches the game. `Quest.lantern` in the file is `context["Quest"]["lantern"]` here. A Dictionary context must hold every key the file reads, or reading a missing key is reported through `error_raised`. An Object works the same way through its properties and methods, and an Array of objects is searched in order. Names the context does not have fall through to autoloads and engine singletons, and then to `null`.
- `choose()` returns `false` and stays at the choices when the choice is locked or does not exist.

Run it and the lines appear in the Output panel. With `Player.coins` at 1 the third choice is shown as locked, with its reason, and taking the first choice ends the conversation:

```text
Narrator: The lighthouse stairs are steep and the air smells of oil.
Marra: The lantern is failing.
Marra: Will you carry it up for me?
  1. I will.
  2. Not today.
  3. I can buy oil.  (Costs 3 coins)
Marra: Then take it, and mind the wick.
The conversation ended: end
```

## 4. Show it with the UI kit

The UI kit (**Project > Tools > Add UI Kit**, or copy `ui_kit/` from `modules/html_ui/kits/game_ui` into your project) has six ready-made dialogue screens. The classic box needs no page of yours:

```gdscript
extends Control


func _ready() -> void:
	var box := preload("res://ui_kit/screens/talk.gd").new()
	box.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
	add_child(box)
	box.dialogue_theme = "parchment"
	box.finished.connect(func(reason: String) -> void: print("The conversation ended: ", reason))
	box.play(preload("res://dialogue/lantern.talk"), "start", {"Quest": {"lantern": ""}, "Player": {"coins": 5}})
```

The box types the text out, follows the mood, shows a locked choice greyed with its reason, and answers the accept action, a click or tap, the number keys `1` to `9` and the D-pad. `box.dialogue` is the `DialogueRunner` inside it, so everything in this page applies: connect to its signals, read its properties, save it. Five more templates (speech bubbles, a visual novel, a choice wheel, subtitles and a chat log) work the same way and are covered in [UI Templates](Dialogue-UI-Templates).

## 5. Or write your own page

A `DialogueRunner` is made to be the **model** of an `HtmlView`. Its properties are read-only and it emits `changed` whenever they change, so a page needs only bindings:

```html
<main bind:show="active">
    <h1 bind:text="speaker"></h1>
    <p bind:html="html" on:click="advance()"></p>
    <button bind:show="can_advance" on:click="advance()">Continue</button>
    <ul>
        <template bind:for="c in choices" bind:key="c.index">
            <li>
                <button bind:attr.aria-disabled="'true' if c.locked else false" on:click="choose(c.index)">
                    <span bind:html="c.html"></span>
                    <small bind:if="c.reason != ''" bind:text="c.reason"></small>
                </button>
            </li>
        </template>
    </ul>
</main>
```

Save that as `res://ui/talk.html` and show it:

```gdscript
extends Control


func _ready() -> void:
	var view := HtmlView.new()
	view.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
	view.document = preload("res://ui/talk.html")
	add_child(view)
	var runner := DialogueRunner.new()
	add_child(runner)
	view.model = runner
	runner.start(preload("res://dialogue/lantern.talk"), "start", {"Quest": {"lantern": ""}, "Player": {"coins": 5}})
```

The names a page can bind are the runner's properties: `active`, `speaker`, `speaker_id`, `text`, `html`, `plain`, `mood`, `portrait`, `color`, `choices`, `has_choices`, `can_advance`, `node_name`. Each choice in `choices` has `text`, `html`, `plain`, `index`, `enabled`, `locked`, `reason` and `tags`. The handlers are the runner's own methods, `advance()` and `choose(index)`. HTML and CSS UI is described in [HTML and CSS UI](HTML-CSS-UI).

## 6. React to cues

A `cue` line is how the file talks to the game without code in the file. Add one to the node:

```text
node start {
    cue camera close_up keeper
    narrator: The lighthouse stairs are steep and the air smells of oil.  #id:lan-0001
    // ...the rest of the node as before.
}
```

and listen for it:

```gdscript
runner.cue.connect(func(cue_name: String, args: Array) -> void:
	print("cue ", cue_name, " ", args))   # cue camera ["close_up", "keeper"]
```

A cue is a name and a list of words. What it means is up to the game: play an animation, change the music, move the camera. A [DialogueStaging](Dialogue-Staging-and-Lip-Sync) node answers the common ones (`face_each_other`, `look_at`, `camera`, `shot`) for you.

## 7. Save and load

A runner's whole state is plain data: where it is, the variables, and what it has seen (visit counts, taken `[once]` choices, bark cooldowns).

```gdscript
var state := runner.get_save_state()          # numbers, strings, arrays and dictionaries only
FileAccess.open("user://talk.save", FileAccess.WRITE).store_var(state)

# Later:
var loaded: Dictionary = FileAccess.open("user://talk.save", FileAccess.READ).get_var()
var err := runner.set_save_state(loaded, preload("res://dialogue/lantern.talk"), {"Quest": quest, "Player": player})
```

`set_save_state()` puts the player back at the line or the choices they were at, without counting them twice. A save is only good for the file it was made from: it returns `ERR_INVALID_DATA` (and restores nothing) when the file you pass is not the one the save was made from, and also when the file changed so that the saved place is gone. Keep the `.talk` path with the save, pass `load(path)` with it, and fall back to `start()` on an error.

## Where next

- Every construct of the language: [Talk Syntax](Dialogue-Talk-Syntax).
- Building the same thing without typing text: [Graph Editor](Dialogue-Graph-Editor).
- One-off lines a character says because of what happens around them: [Actors and Barks](Dialogue-Actors-and-Barks).
- Several languages and recorded voices: [Localisation and Voice](Dialogue-Localisation-and-Voice).
