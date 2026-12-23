Line IDs, translations, recorded voice-over, recording scripts for a studio, and pseudo-localisation for testing layouts. All of it is keyed by the **line ID**, `#id:mar-0001`, so a line can be reworded, moved to another node or another file, and keep its translations and its recording.

## Line IDs

Every line and every choice gets an ID. An ID is unique in the whole project, not only the file. Ways to add the missing ones, all calling the same code:

- **Node > Add line IDs** (one file) and **Translate > Add line IDs to every conversation** (the project) in the Dialogue screen;
- `godot --headless --path <project> --dialogue-check --fill-ids` (any files, from a script or CI);
- `DialogueResource.assign_line_ids(prefix)` from code, and `DialogueLocalisation.fill_line_ids(files)` for many files.

A file keeps the prefix its IDs already have. A file with none gets three letters of its name, made different from every other file's. A number is never given twice: the file's `//@next-id` footer remembers the highest. The checker says `line.no_id` (warning) for a missing one and `line.id_duplicate` or `line.id_duplicate_file` (error) for one used twice in the file or in another file.

## Translating at run time

A runner asks the project's translations for a line by its ID (a CSV key), then by the text with the ID as context (a PO `msgctxt`), in the game's locale and then the fallback locale. With neither, the text in the file shows, so a gap is never an empty box. The same goes for:

| Thing | Translation key |
| --- | --- |
| A line | its ID, `mar-0001` |
| A choice | its ID |
| A locked choice's reason | `<choice id>.locked` |
| A speaker's name | `speaker.<id>` |

`{expression}` markers in a translation are replaced as in the file. `line["translated"]` says whether a translation was found. `runner.use_translations = false` shows the file's text. Nothing here changes `TranslationServer`'s own pseudolocalization setting.

```gdscript
extends SceneTree


func _initialize() -> void:
	var talk := DialogueResource.new()
	talk.source = "\n".join([
		"speaker marra \"Marra\"",
		"node start {",
		"    marra: The lantern is failing.  #id:mar-0001",
		"    marra: Will you carry it?  #id:mar-0002",
		"}",
	])
	var de := Translation.new()
	de.locale = "de"
	de.add_message("mar-0001", "Die Laterne erlischt.")
	TranslationServer.add_translation(de)
	TranslationServer.set_locale("de")

	var runner := DialogueRunner.new()
	root.add_child(runner)
	runner.start(talk)
	print(runner.plain)                   # Die Laterne erlischt.
	print(runner.get_line()["translated"])    # true
	runner.advance()
	print(runner.plain)                   # Will you carry it?  (no German for this one: the file's text)
	print(runner.get_line()["translated"])    # false
	quit()
```

## Making translation files

`DialogueLocalisation` builds the files translators work in. Both take the paths of `.talk` files or folders (none means the whole project).

```gdscript
var files := PackedStringArray(["res://dialogue"])
var pot := DialogueLocalisation.make_pot(files)
var csv := DialogueLocalisation.make_csv(files, PackedStringArray(["de", "fr"]))
```

- `make_pot` is a PO template. `msgctxt` is the ID and `msgid` the text. Comments say who speaks, in which node, what came before, the translator's `//:` note and the `#dir:` direction.
- `make_csv(files, locales, {"existing": old_csv})` is what Godot's CSV importer reads: a `keys` column and a column for each locale, plus `_kind _speaker _node _context _notes _source _status` columns the importer ignores. It **keeps what is already translated**, and `_status` says `new` or `changed` so a translator sees what to redo. Backslashes and line breaks are escaped the way the importer unescapes them.
- The editor writes both to `res://dialogue/translations/` from the **Translate** menu.

Notes for translators go in the file as `//:` lines above a line or choice:

```text
//: She means the lamp, not a person. Keep "lantern" in the translation.
marra (hopeful): Will you carry it?  #id:mar-0002
```

## Voice-over

A recording is a file named after the line ID, in a folder for each locale:

```text
res://dialogue/voice/de/mar-0001.ogg        (.wav and .mp3 work too)
res://dialogue/voice/en/mar-0001.ogg
```

The folder is the project setting `dialogue/voice/folder`. A `DialogueVoiceBank` finds a recording by trying, in order: the locale, then its language (`de_AT` becomes `de`), then the `fallback_locale` (`en`), then a file straight in the folder.

```gdscript
var runner := DialogueRunner.new()
runner.voice_bank = DialogueVoiceBank.new()       # all the runner needs
runner.voice_started.connect(func(id: String, stream: AudioStream) -> void: print("voice ", id))
runner.voice_missing.connect(func(id: String) -> void: print("no recording for ", id))
```

The runner plays the recording on its own `AudioStreamPlayer` (bus `voice_bus`, only while it is in the tree), cuts it when the line is advanced (`voice_cut_on_advance`), and emits `voice_started(line_id, stream)`, `voice_missing(line_id)` and `voice_finished(line_id)`. A line with no recording shows as text, and nothing is an error. Choices are not voiced by the runner.

| Property | Meaning |
| --- | --- |
| `voice_bank` | Where recordings are found |
| `voice_locale` | The voice's locale, separate from the text's: the original voice under translated text |
| `voice_bus` | The audio bus |
| `voice_auto_play` | `false` leaves playing to the game (a positional player, say); `voice_started` is still emitted |
| `voice_cut_on_advance` | Stop the recording when the line is advanced |
| `voice_from_actors` | On by default: hand the recording to the speaker's `DialogueActor` (below) |

### From the actor

With `voice_from_actors` on, the runner hands a line's recording to the `DialogueActor` whose `speaker_id` is the line's speaker, and the actor plays it from its `voice_anchor`: an `AudioStreamPlayer3D` under a `Node3D` anchor, an `AudioStreamPlayer2D` under a `Node2D`, a plain `AudioStreamPlayer` with no anchor (the actor's parent is the anchor when `voice_anchor` is empty). A speaker with no actor in the scene is played by the runner's own player. A [bark](Dialogue-Actors-and-Barks) does the same by itself.

### Voice banks in code

A bank does not have to read the file system, which suits tests and downloadable content:

```gdscript
var bank := DialogueVoiceBank.new()
bank.folder = ""                                          # no folder: only what you set
bank.set_stream("de", "mar-0001", preload("res://voice/de_mar_0001.wav"))
print(bank.has_stream("mar-0001", "de"))                  # true
```

## Recording scripts and pickups

A studio needs a sheet of what to record. `make_recording_script(files, options)` and `save_recording_scripts(files, folder, options)` write one CSV or HTML sheet for each actor (the speaker's `actor:` property, else the speaker) with: the ID, the file name the recording should have, speaker, listener (a `#to:` tag), the line, context, direction (a `#dir:` tag), mood, node, and a status (`none`, `placeholder`, `recorded`, `final`, `needs_pickup`; a `#vo:` tag sets it).

```gdscript
# A script for Marra, as a web page, with what has been recorded already marked:
var options := {"actor": "marra", "format": "html", "voice_bank": DialogueVoiceBank.new()}
var page := DialogueLocalisation.make_recording_script(PackedStringArray(["res://dialogue"]), options)
```

Options: `actor`, `format` (`csv` or `html`), `locale`, `extension`, `choices`, `voice_bank`, `since`.

**Pickups.** After the first session the script changes. `make_snapshot(files, label)` is JSON of what every line says today. Hand the script to the studio and keep the snapshot. Later, `make_recording_script(files, {"since": snapshot})` lists only the lines that are new or whose text changed, with the old text. The editor does both from the **Translate** menu, into `res://dialogue/recordings/`, and writes a `.csv.import` file with `importer="keep"` beside each CSV, so Godot does not import a recording sheet as a translation.

## Finding the gaps

- `get_missing_translations(files, locales)` and `get_missing_voice(files, locales, bank, include_choices)` return one row for each line and locale. A fallback recording does not hide a gap: German is missing when only English exists. `#vo:none` marks a line that has no voice on purpose.
- The command line prints the same as warnings, one for each line, naming the locales (`translation.missing`, `voice.missing`):

```bash
godot --headless --path <project> --dialogue-check --missing-translations --missing-audio --locales de,fr
```

`--voice-folder <dir>` points at another recording folder, `--include-choices` adds choices, and `--strict` fails the run on them. The editor's Problems list shows them as information only when the project has translations or a voice folder.

## Pseudo-localisation

Translations are longer than English, and accented. To see how a box copes before you have a translation, set the runner (or a kit template) to a pseudo mode:

```gdscript
runner.pseudo_localisation = DialogueLocalisation.PSEUDO_BOTH
print(DialogueLocalisation.pseudo_localise("Hello [b]you[/b], {Player.name}", DialogueLocalisation.PSEUDO_ACCENTS))
```

| Mode | Effect |
| --- | --- |
| `PSEUDO_OFF` | The text as written |
| `PSEUDO_ACCENTS` | Accented letters |
| `PSEUDO_LONG` | About 40% longer, wrapped in `«` and `»` |
| `PSEUDO_BOTH` | Both |

BBCode and `{expressions}` are left intact. If the closing mark is missing on screen, the box clips a long translation. The Dialogue screen's preview has the same four modes in its text menu.

## See also

- [Talk Syntax](Dialogue-Talk-Syntax) for `#id` and `//:` notes
- [Actors and Barks](Dialogue-Actors-and-Barks) for positional voice
- [Staging and Lip Sync](Dialogue-Staging-and-Lip-Sync) for mouths that follow a recording
- [Testing Tools](Dialogue-Testing-Tools) for `--dialogue-check`
