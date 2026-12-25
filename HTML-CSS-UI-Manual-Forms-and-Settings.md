In this tutorial you will build a settings screen with a text field, a slider, a select, radio buttons and a check box, read what the player chose, and keep it in a `ConfigFile`.

You will learn:

- how to put a value into a form control and read it back;
- the difference between the `input`, `change` and `submit` events;
- how to keep the player's choices in a `ConfigFile`, and a default in a project setting;
- how to disable a button until the form makes sense.

![The settings screen after the player typed a name, moved the slider and chose Hard](images/html-ui/forms.png)

## 1. The page

The form controls are ordinary HTML: `input` (text, range, checkbox, radio and more), `textarea`, `select`, `progress` and `meter`. The view draws them and you style them with CSS.

`forms/forms.html`:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="forms.css">
</head>
<body>
	<form id="form" class="panel" on:submit="_on_submit">
		<h1>Settings</h1>

		<div class="field">
			<label for="name">Player name</label>
			<input id="name" type="text" placeholder="Enter a name" on:input="_on_name_input">
		</div>

		<div class="field">
			<label for="volume">Volume <output id="volume-out">80</output></label>
			<input id="volume" type="range" min="0" max="100" step="1" value="80" on:input="_on_volume_input">
		</div>

		<div class="field">
			<label for="quality">Quality</label>
			<select id="quality">
				<option value="low">Low</option>
				<option value="medium">Medium</option>
				<option value="high">High</option>
			</select>
		</div>

		<div class="field">
			<span class="label">Difficulty</span>
			<div class="choices">
				<label><input type="radio" name="difficulty" value="0"> Easy</label>
				<label><input type="radio" name="difficulty" value="1"> Normal</label>
				<label><input type="radio" name="difficulty" value="2"> Hard</label>
			</div>
		</div>

		<div class="field">
			<label><input id="shake" type="checkbox"> Screen shake</label>
		</div>

		<div class="actions">
			<button id="reset" type="button" class="btn" on:click="_on_reset">Reset</button>
			<button id="apply" type="submit" class="btn primary">Apply</button>
		</div>
		<p id="message" class="message"></p>
	</form>
</body>
</html>
```

Notes on the page:

- `on:input` on the name and the slider calls a method on every edit. `on:submit` on the **form** is the one that runs when the form is submitted: by the submit button, or by Enter in a text field.
- The two radio buttons that share `name="difficulty"` are one group: checking one unchecks the others.
- `<label>` around an input, or `for="id"` on it, links the two. Clicking the text of a radio button chooses it.

## 2. The style

`forms/forms.css`:

```css
html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
body { display: grid; place-items: center; }

.panel { width: 26rem; padding: 1.25rem 1.5rem; background: #1a2036; border: 2px solid #36426e; border-radius: 0.75rem; }
h1 { margin: 0 0 1rem; font-size: 1.4rem; }

.field { margin-bottom: 0.9rem; }
.field > label, .label { display: block; margin-bottom: 0.3rem; color: #b8c3e6; }
output { color: #ffb02e; font-weight: bold; margin-left: 0.4rem; }

input[type=text], select {
	box-sizing: border-box;
	width: 100%;
	padding: 0.45rem 0.6rem;
	color: #eaf0ff;
	background: #0b1024;
	border: 2px solid #36426e;
	border-radius: 0.4rem;
}
input[type=text]:focus, select:focus { border-color: #ffb02e; }
input[type=text]::placeholder { color: #5b6794; }
input[type=range] { width: 100%; }

.choices { display: flex; gap: 1.25rem; }

.actions { display: flex; justify-content: flex-end; gap: 0.75rem; margin-top: 1.25rem; }
.btn { padding: 0.5rem 1.1rem; font-size: 1rem; color: #eaf0ff; background: transparent; border: 2px solid #36426e; border-radius: 0.4rem; }
.btn:hover, .btn:focus-visible { border-color: #ffb02e; }
.btn.primary { color: #261a00; background: #ffb02e; border-color: #ffb02e; font-weight: bold; }
.btn:disabled { opacity: 0.4; }

.message { min-height: 1.2em; margin: 0.75rem 0 0; color: #22c55e; font-size: 0.9rem; }
```

The controls take most of the properties a `div` does: `padding`, `border`, `border-radius`, `background` and `color`. States are selectors as before (`input[type=text]:focus`), and `::placeholder` styles the hint text. Not every browser styling hook exists here, see [CSS Support](HTML-CSS-UI-CSS-Support#not-supported).

## 3. The script

`forms/forms.gd`:

```gdscript
extends HtmlView

const SETTINGS_PATH := "user://settings.cfg"

var config := ConfigFile.new()


func _ready() -> void:
	config.load(SETTINGS_PATH)  # a missing file is fine: every get_value below has a default
	_fill_form()


# Settings file (or defaults) -> page.
func _fill_form() -> void:
	get_element_by_id("name").value = config.get_value("player", "name", "")
	get_element_by_id("volume").value = str(config.get_value("audio", "volume", 80))
	get_element_by_id("volume-out").text_content = get_element_by_id("volume").value
	get_element_by_id("quality").value = config.get_value("video", "quality", "medium")
	get_element_by_id("shake").checked = config.get_value("game", "shake", true)

	# The default difficulty is a project setting, so a designer can change it in Project Settings.
	var default_difficulty: int = ProjectSettings.get_setting("game/difficulty", 1)
	var difficulty: int = config.get_value("game", "difficulty", default_difficulty)
	for radio in query_selector_all("input[name=difficulty]"):
		radio.checked = int(radio.value) == difficulty

	_update_apply_button()


# Page -> settings file.
func _on_submit(event: HtmlEvent) -> void:
	event.prevent_default()  # the page decides what submitting does
	config.set_value("player", "name", get_element_by_id("name").value.strip_edges())
	config.set_value("audio", "volume", int(get_element_by_id("volume").value))
	config.set_value("video", "quality", get_element_by_id("quality").value)
	config.set_value("game", "shake", get_element_by_id("shake").checked)
	for radio in query_selector_all("input[name=difficulty]"):
		if radio.checked:
			config.set_value("game", "difficulty", int(radio.value))
	config.save(SETTINGS_PATH)

	AudioServer.set_bus_volume_db(0, linear_to_db(int(get_element_by_id("volume").value) / 100.0))
	get_element_by_id("message").text_content = "Saved to %s" % SETTINGS_PATH


func _on_reset() -> void:
	config.clear()
	_fill_form()
	get_element_by_id("message").text_content = "Back to the defaults"


# "input" fires on every edit and every slider step, "change" only when the field is done.
func _on_volume_input(event: HtmlEvent) -> void:
	get_element_by_id("volume-out").text_content = event.current_target.value


func _on_name_input() -> void:
	_update_apply_button()


func _update_apply_button() -> void:
	var apply := get_element_by_id("apply")
	if get_element_by_id("name").value.strip_edges().is_empty():
		apply.set_attribute("disabled", "")
	else:
		apply.remove_attribute("disabled")
```

### Reading and writing values

| Control | Read | Write |
| --- | --- | --- |
| Text, number, range, password | `element.value` (a `String`) | `element.value = "..."` |
| `select` | `element.value`, the `value` of the chosen option | `element.value = "high"` |
| Check box, radio button | `element.checked` (a `bool`) | `element.checked = true` |

Setting `value` or `checked` fires no event, so filling the form in `_ready()` does not look like the player editing it. `value` is always a string: convert it with `int()` or `float()`.

A check box or radio button is drawn as in a browser: the tick or dot is a share of the box, so it grows with `width` and `height`, and a box that is not square gets a square of its shorter side, centred in it. A `<button>` whose height comes from `min-height` keeps its text centred in that height.

For a group of radio buttons, loop over them with `query_selector_all("input[name=difficulty]")` and find the checked one, as `_on_submit()` does.

> **Note:** A field's value also lives in the document: the `value` attribute, or a `textarea`'s text. That is why `:placeholder-shown` and `input[value=""]` selectors, and `inner_html`, see it.

### Which event?

| Event | Fires | Use it for |
| --- | --- | --- |
| `input` | On every edit and every step of a slider | A live label (the volume number next to the slider), enabling a button |
| `change` | When a field loses focus, or Enter is pressed, and the value is different from before | Applying a setting |
| `submit` | On the form, by its submit button or Enter in a text field | Saving everything |

A page decides what submitting does, so a `submit` handler calls `event.prevent_default()`, as `_on_submit()` does.

### Keeping settings in a `ConfigFile`

The player's choices belong in a file in `user://`, not in the project. `ConfigFile` is the right size for it:

```gdscript
config.load(SETTINGS_PATH)                       # a missing file is fine
var volume = config.get_value("audio", "volume", 80)   # the default is the third argument
config.set_value("audio", "volume", 50)
config.save(SETTINGS_PATH)
```

The sample loads in `_ready()`, copies every value into the page (`_fill_form()`), and writes the page back into the file on submit. Reset clears the config object (not the file) and fills the form from the defaults again.

### Defaults in a project setting

A default the designer should be able to change goes in a project setting, so it does not live in a script. Add it to `project.godot`:

```ini
[game]

difficulty=1
```

or add a setting named `game/difficulty` in the Project Settings dialog. The script reads it with `ProjectSettings.get_setting("game/difficulty", 1)`, and the player's own choice in the `ConfigFile` wins over it.

> **Warning:** Use `ProjectSettings` for defaults and `ConfigFile` for what the player chooses. `ProjectSettings.set_setting()` followed by `save()` writes `project.godot`, which is read-only in an exported game.

### Disabling a button

`_update_apply_button()` sets and removes the `disabled` attribute. A disabled button takes no clicks, is skipped by the Tab key and the gamepad, and matches `:disabled`. Here is the screen when the name is empty:

![The same screen with an empty name: Apply is disabled](images/html-ui/forms-empty.png)

> **Note:** The form validation attributes (`required`, `pattern`, `minlength`, `min`, `max`, `step`) and the `:valid` and `:invalid` selectors work too, with `check_validity()` and `get_validation_message()` for script. The Apply button above does its own check so that a name of nothing but spaces counts as empty.

## The context menu of a text field

A text field opens its own menu (Cut, Copy, Paste, Undo, Redo, Select All) on a right click, the Menu key or
Shift+F10, the pad's Y button and a long press. Turn it off for one field with `data-godot-context-menu="off"`, or
call `prevent_default()` on its `contextmenu` event. Style it with `::-godot-context-menu`, `::-godot-context-item`
and `::-godot-context-separator`. On the web the browser asks for permission the first time the menu pastes.

## Colours and files

- `<input type="color" alpha value="#ff000080">` adds an opacity bar (`::-godot-color-alpha` and
  `::-godot-color-alpha-handle`) and gives `#rrggbbaa`. `colorspace="display-p3"` writes `color(display-p3 r g b)`
  (with `/ a` under `alpha`); the picker itself is drawn in sRGB. There is no eyedropper.
- `<input type="file" file-mode="save">` opens a save dialog and `file-mode="folder"` (or `webkitdirectory`) a folder
  dialog; the field holds the folder's path. A `file_dialog_requested` handler reads the attribute, and on the web only
  such a handler can answer a save or a folder. A sandboxed page is given only paths inside its `allowed_roots`.

## What you learned

- Fill a form with `value` and `checked`, and read them back as strings and bools.
- `input` is for live feedback, `submit` on the form is for saving.
- `ConfigFile` for what the player chose, a project setting for what the designer decides.

## See also

- [Scripting](HTML-CSS-UI-Scripting#form-controls)
- Class reference: [HtmlElement.value](HTML-CSS-UI-Class-HtmlElement#property-value), [HtmlElement.checked](HTML-CSS-UI-Class-HtmlElement#property-checked), [HtmlEvent.prevent_default()](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default)
- [Layout recipes](HTML-CSS-UI-Manual-Layout-Recipes#recipe-3-a-settings-list), the same controls in a list
- [Manual index](HTML-CSS-UI-Manual)
