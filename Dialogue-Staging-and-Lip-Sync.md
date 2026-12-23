Two opt-in nodes that make a conversation look alive without writing code for it. `DialogueStaging` answers the cues nearly every game wants (two characters facing each other, the camera on whoever talks). `DialogueLipSync` moves a mouth to what a line says. Neither adds syntax to the `.talk` file: they listen to ordinary `cue` lines and to the runner's signals.

## Cues are how a file talks to the game

```text
speaker marra "Marra"
speaker hero "Hero"

node meeting {
    cue face_each_other marra hero
    cue camera two_shot marra hero cut
    marra: You came.  #id:mee-0001
    cue camera close_up hero marra 0.6
    hero: I said I would.  #id:mee-0002
}
```

`cue camera close_up marra` is a `cue` signal on the runner with the name `camera` and the arguments `["close_up", "marra"]`. With nothing listening it does nothing, and a cue nobody handles is silent. The text, the graph editor's cue row, the writer and the checker already know it, so nothing about staging is special to the file format.

## DialogueStaging

**Nothing happens until the node is in the scene**, and each part can be replaced. Point it at a runner and the camera it may move:

```gdscript
var staging := DialogueStaging.new()
add_child(staging)
staging.runner = runner.get_path()
staging.camera_3d = camera.get_path()     # or camera_2d for a 2D game; empty uses the viewport's current camera
staging.auto_face = true                  # everyone who has spoken turns to whoever speaks
staging.auto_camera = true                # and the camera goes to the speaker, in the framing auto_framing
staging.shots = {"goodbye": [
	{"preset": "wide", "actor": "marra", "other": "hero", "time": 0.8, "hold": 2.5},
	{"preset": "close_up", "actor": "hero", "other": "marra", "cut": true, "hold": 1.5}]}
```

### The built-in cues

| Cue | What it does |
| --- | --- |
| `cue face_each_other marra hero` | Both turn to the other. With three or more names, everyone turns to the first |
| `cue look_at hero camera` | An actor turns to another actor, or to the camera |
| `cue camera close_up hero marra 0.6` | The camera goes to `hero` in a framing, with `marra` as the other party. A number is the seconds it takes, `cut` is at once |
| `cue shot goodbye` | Plays the shot named `goodbye` from `shots` |
| `cue camera auto` | Follow the speaker again |
| `cue camera_reset` | Puts the camera back where it was |

Names are `DialogueActor.speaker_id`s, and the actor must be in the tree. A name with no actor is a warning, and the cue does nothing. `speaker` and `listener` stand for the person talking now and the one who spoke before. A `cue` that comes before a line sees the speaker of the line *before*, so name the actor.

### Framings

`wide`, `medium`, `close_up`, `over_shoulder` (behind the other party, looking past them) and `two_shot` (beside both). The camera stands on the line from the speaker to the other party. The `framings` dictionary changes one by name or adds one:

```gdscript
staging.framings = {"close_up": {"distance": 0.8}, "tower": {"distance": 20, "height": 30}}
```

Keys are `mode`, `distance`, `height`, `side`, `look_height` and `fov`; for 2D, `zoom` and `offset`. `get_framing_transform(framing, actor, other)` says where the camera would stand without moving it, and `get_framing_names()` lists them.

### The camera

The camera moves with an ease over `camera_time` (a cut is `0`), remembers where it was, and goes back when the conversation ends (`restore_camera`). A 2D game uses a `Camera2D`, centred on the actor and zoomed by the framing. An explicit `cue camera` or `cue shot` stops `auto_camera` until `cue camera auto`, so a file can mix both. The camera is moved with `set_global_transform`: a camera under a rig that moves itself every frame will fight it.

### Facing

Facing is `DialogueActor.face_toward`. A 3D actor turns about Y at its `face_speed` (ticked by the bark system's host node; `0` is at once). A 2D game hears `DialogueActor.facing_changed(direction)` and flips a sprite.

### Taking over

| To | Do |
| --- | --- |
| Replace one cue | `staging.set_cue_handler("camera", callable)`. The callable gets the arguments as an `Array` of `String`s. `handle_builtin_cue(name, args)` still runs the built-in one from inside it |
| Handle cues in a script | Add `func _handle_cue(name: String, args: Array) -> bool` to a script on the node; it is asked first, and `true` means handled |
| Turn it all off | `builtin_cues = false` turns every built-in cue and the automatic staging off |
| Know what ran | the `cue_handled(name, args, builtin)` signal |

```gdscript
staging.set_cue_handler("camera", func(args: Array) -> void:
	print("my own camera move: ", args)
	staging.handle_builtin_cue("camera", args))      # and then the built-in one too
```

Signals: `camera_moved(framing, speaker_id)`, `camera_arrived`, `shot_started(name)`, `shot_finished(name)`.

## Lip sync

`DialogueLipSync` reads a **track** of mouth shapes made by [Rhubarb Lip Sync](https://github.com/DanielSWolf/rhubarb-lip-sync) (the engine does not bundle or run it) or, when there is none, follows the loudness of the recording. The shapes are Rhubarb's:

| Shape | Mouth |
| --- | --- |
| `A` | Closed (P, B, M) |
| `B` | Slightly open |
| `C` | Open |
| `D` | Wide open |
| `E` | Rounded |
| `F` | Puckered |
| `G` | Teeth on the lip |
| `H` | Tongue up |
| `X` | Rest |

### 1. Make the tracks

Run Rhubarb on each recording once, outside the engine, and keep its output beside the audio, named after the line ID:

```text
res://dialogue/voice/en/mar-0001.ogg
res://dialogue/voice/en/mar-0001.tsv        (.json and .xml work too)
```

A `DialogueVoiceBank` finds the track the way it finds the audio: the locale, then its language, then the fallback locale, then the folder (`get_lipsync(line_id, locale)`).

### 2. Say what moves

Put a `DialogueLipSync` under the `DialogueActor`, or point it at a runner, and say what it moves:

```gdscript
var lip := DialogueLipSync.new()
actor.add_child(lip)                              # it follows the actor's voice
lip.mesh = lip.get_path_to(face)                  # a MeshInstance3D with blend shapes
lip.blend_shapes = {"D": "viseme_aa", "C": {"viseme_E": 0.8}, "A": "viseme_PP"}
lip.open_blend_shape = "viseme_aa"                # or one jaw shape that follows `open`
```

| Moves | How |
| --- | --- |
| Blend shapes | `mesh` and `blend_shapes`: each letter to a name, or to `{name: weight}`. `open_blend_shape` is one jaw shape that follows `open` |
| A sprite | `sprite` and `frames`. The default is a sheet laid out `A B C D E F G H X` |
| HTML or CSS | `mouth_class` is `mouth-a` to `mouth-x`. On the node under a `DialogueActor` it is the actor's `mouth_class` (a bubble page binds `bind:class="mouth_class"`). On one with `runner` set it is the runner's (a box's portrait binds `dialogue.mouth_class`) |
| Anything else | The `shape_changed(shape)` signal, and `shape`, `open` (0 to 1) |

### 3. Where it listens

- A lip sync under a `DialogueActor` follows its voice (`voice_started`), so barks and conversation lines the actor plays move it.
- One with `runner` set follows that runner's lines (`voice_started`, `voice_missing`, `choices_presented`, `finished`).
- It ends when the voice does, when a bark is interrupted, or when the conversation ends.

By hand: `play(line_id, stream, track)`, `play_track(track, from)`, `stop()`, `advance(delta)`.

### Tracks

`DialogueLipSyncTrack` is the track resource.

```gdscript
var track := DialogueLipSyncTrack.new()
var err := track.parse("0.00\tX\n0.37\tC\n0.60\tD\n1.10\tX\n")    # Rhubarb's TSV
if err == OK:
	print(track.get_shape_at(0.5))        # C
	print(track.get_length())             # 1.1
```

`parse(text)` reads TSV, JSON (`mouthCues`) and XML, and returns `ERR_PARSE_ERROR` with `get_error_message()` (the line) rather than a half track. `add_cue(start, shape)` makes one by hand. `DialogueLipSyncTrack.from_stream(stream)` makes a loudness track.

### Loudness

A line with no track and a recording follows the **loudness**: 40 ms windows, quiet is `X`, then `B`, `C` and `D` against the loudest part of the line. `loudness_fallback = false` turns it off. A line with no recording keeps the mouth shut. The loudness of an `ogg` or `mp3` is measured by playing it into a buffer, which needs the audio server (a running game, not a headless test), and costs a few milliseconds a second of audio when the line starts. WAV data is read directly.

### Export

Save a track as a `.tres` to avoid export filters. `*.tsv` and `*.xml` are not imported, so add them to the export's non-resource files; `.json` is a resource of its own.

### Smoothing and traps

`smoothing` (24 a second by default) eases blend shapes only: the shape letter, the class and the sprite frame step. The mouth keeps its own clock from the moment the audio is handed over, a few frames off the sound at worst. It never reads the playing sound, so it behaves the same where audio is a web sample.

## See also

- [Actors and Barks](Dialogue-Actors-and-Barks) for the actor
- [Localisation and Voice](Dialogue-Localisation-and-Voice) for voice banks
- [UI Templates](Dialogue-UI-Templates) for the visual novel's stage cues
