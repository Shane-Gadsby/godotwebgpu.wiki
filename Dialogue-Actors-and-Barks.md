A **bark** is one line a character says because something happened (you walked past, an alarm went, it started to rain), not a conversation. In the file a bark is a **pool** of lines. In the game it is a **trigger** by the pool's name, the **concept**. A `DialogueActor` node says "this node in the scene is that speaker", and shows the bubble and plays the voice over the character.

## A pool of barks

```text
// res://dialogue/harbour_barks.talk
use cast "res://dialogue/harbour.cast"

pool dockhand_passing  [cooldown 20s] {
    dockhand: Morning.  [if Clock.hour < 12]  #id:dok-0001
    dockhand: Evening.  [if Clock.hour >= 18]  #id:dok-0002
    dockhand: Mind the rope.  #id:dok-0003
    dockhand (annoyed): You again.  [if seen("dockhand_passing") > 5]  [priority 1]  #id:dok-0004
    dockhand (surprised): Is that a real lantern?  [once] [if Quest.lantern == "carried"]  #id:dok-0005
    dockhand: Rain by noon, they say.  [if Weather.raining == false]  #id:dok-0006
}
```

and the cast file it uses:

```text
// res://dialogue/harbour.cast
speaker dockhand "Dockhand" color:#7fb3d5
speaker skipper "Skipper" color:#d98c5f
```

Each line is a candidate. When something triggers `dockhand_passing`, the system works out which candidates are in, ranks them and says one.

## In the game

Add the file once, and trigger the concept every time something happens:

```gdscript
extends Node3D

@onready var player: Node3D = $Player


func _ready() -> void:
	DialogueBarks.add_resource(preload("res://dialogue/harbour_barks.talk"))
	# What every condition in the file can read, besides what a trigger passes.
	DialogueBarks.context = {"Clock": {"hour": 9}, "Weather": {"raining": false}, "Quest": {"lantern": ""}}
	var trace := DialogueBarks.trigger("dockhand_passing", {"listener": player})
	if not trace["played"]:
		print(DialogueBarks.why_not("dockhand_passing"))
```

`DialogueBarks` is an engine singleton, so there is nothing to add to a scene. `trigger()` finds the speaker and the actor for you. To ask one actor only, call the actor:

```gdscript
$Dockhand/DialogueActor.bark("dockhand_passing", {"listener": player})
```

`trigger()` and `bark()` both return a **trace**, a Dictionary that says whether a bark played and why not. See [Why nothing was said](#why-nothing-was-said).

## Actors

A `DialogueActor` is a node you put under a character (a `Node3D` or `Node2D`):

```gdscript
var actor := DialogueActor.new()
actor.speaker_id = "dockhand"                               # matches the file's `speaker`
actor.barks = [preload("res://dialogue/harbour_barks.talk")]    # added to DialogueBarks when the actor enters the tree
actor.bubble_mode = DialogueActor.BUBBLE_FLOATING_TEXT
$Dockhand.add_child(actor)
```

| Group | Properties |
| --- | --- |
| Identity | `speaker_id`, `mood` (what a bark's `mood` condition reads), `barks`, `bark_cooldown` (how long this actor stays quiet after a bark) |
| Bubble | `bubble_mode`, `bubble_anchor`, `bubble_offset` (3D, metres above the anchor), `bubble_offset_2d` (pixels), `bubble_time`, `bubble_style`, `bubble_page`, `bubble_size`, `bubble_resolution`, `bubble_billboard` |
| Voice | `voice_anchor`, `voice_bank`, `voice_locale`, `voice_bus`, `voice_enabled`, `voice_auto_play` |
| Facing | `face_listener`, `face_node` (the `Node3D` that turns; the parent when empty), `face_speed` (degrees a second, 0 is at once) |

Signals: `bark_started(line)`, `bark_ended(line, interrupted)`, `facing_changed(direction)` (a 2D game flips its sprite), `voice_started`, `voice_finished`, `changed`.

### The bubble

`bubble_mode` decides what the player sees:

| Mode | What is shown |
| --- | --- |
| `BUBBLE_FLOATING_TEXT` (default) | The line as plain text rising from the `bubble_anchor` (the parent by default), through the engine's [Floating Text](Engine-Additions-Floating-Text). One line, no wrap, cheap |
| `BUBBLE_HTML` | A built-in page in an `HtmlView3D` child of the anchor, bottom edge on the offset, tail down, always facing the camera. Over a 3D anchor only. `bubble_page` replaces it with your own `.html` |
| `BUBBLE_NONE` | Nothing. Listen to `bark_started(line)` and show it your own way: a kit bubble, a subtitle, a sound |

With `BUBBLE_HTML` the actor is the page's model, so your own page can bind `bubble_html`, `speaker_name`, `bubble_color`, `bubble_mood` and `barking`:

```html
<div class="bubble" bind:show="barking" bind:style.color="bubble_color">
    <b bind:text="speaker_name"></b>
    <span bind:html="bubble_html"></span>
</div>
```

A `FloatingText` bubble cannot be taken back, so an interrupted bark's words still fade out.

## Bark rules

Six more bracket modifiers work on a pool and on the lines in it. They mean nothing on a node, a choice, or a line outside a pool: the checker warns (`bark.misplaced`).

| Rule | Meaning |
| --- | --- |
| `[cooldown 20s]` | On a line: that line is not said again for this long, by anyone. On a pool: the whole pool is closed for this long. Durations are `500ms`, `20s` or `2m` |
| `[actor_cooldown 8s]` | The same, but each actor on its own |
| `[priority 2]` | A higher priority is picked first and cuts off a lower bark that is showing |
| `[weight 3]` | Among lines that match equally well, how likely this one is to be picked (default 1) |
| `[interrupt]` | May cut off a bark of the same priority |
| `[hold]` | Nothing cuts this bark off while it shows |

Plus `[if ...]` and `[once]`, as in a conversation.

### Which line wins

The lines that are still in are ranked:

1. the highest `[priority]`;
2. then the most specific: the parts of its `[if]` joined by `and` or `&&`, plus one for `[once]`. `[if a and b]` beats `[if a]` beats no condition;
3. then the one said longest ago;
4. then a roll weighted by `[weight]`.

The line said last is skipped when another could be said. A line is **out** when its `[if]` is false, when it is `[once]` and was said, when its `[cooldown]` has not run out, when its `[actor_cooldown]` has not for this actor, when its pool's `when`, `[cooldown]` or `[actor_cooldown]` closes the pool, or when it belongs to another speaker than the one asked.

### What a condition can read

What the trigger passed (a Dictionary, an object or an array of them), then `DialogueBarks.context`, then autoloads. Plus these facts of the moment:

| Name | Value |
| --- | --- |
| `concept` | The pool's name |
| `speaker` | The speaker's id |
| `actor` | The `DialogueActor`, or `null` |
| `mood` | The actor's `mood` |
| `time` | The bark system's clock |
| `distance` | From the actor to the trigger's `"listener"` (a `Node3D`, `Node2D`, `Vector3` or `Vector2`) |
| `seen("pool_name")` | How many times that pool has played |

`trigger()` weighs each speaker the pool has lines for with the actor of that id nearest the listener (or the first), so `distance` and `mood` are that actor's.

### Cooldowns and time

All cooldowns run on `DialogueBarks`'s own clock, which the scene tree advances (a paused tree stops it). In a test you move it by hand:

```gdscript
DialogueBarks.tick(25.0)    # twenty-five seconds pass
```

A bark cooldown is kept per **file path and line ID**, so an unsaved resource (no path) shares keys with another unsaved one: give it a path, or IDs that differ.

### Interruption

A bark shows for `DialogueActor.get_bark_duration()` milliseconds (`bubble_time`, or 1200 plus 45 a character, at most 12000). An actor that is showing one is cut off by a bark of a higher priority, or an equal one from a pool or line with `[interrupt]`. Nothing cuts off a `[hold]` bark. A bark that cannot interrupt says nothing, and `trigger()` tries the next best line first when it could go to another actor. `stop_bark()` and `DialogueBarks.stop_all()` end one as an interruption.

## Why nothing was said

Every trigger returns a **trace** and `get_trace(concept)` keeps the last of each:

| Key | Meaning |
| --- | --- |
| `played` | Whether a bark was said |
| `reason` | `""` when it played, else `disabled`, `no_pool`, `pool_blocked`, `no_match`, `busy`, `hold` or `quiet` |
| `message` | The reason in words |
| `actor`, `line` | Who said it and the line (`id`, `speaker`, `speaker_name`, `text`, `html`, `plain`, `mood`, `color`, `tags`, `concept`, `pool`, `priority`) |
| `pools` | Each pool of that name, with a `verdict` and `detail` |
| `candidates` | Each line with a `verdict`: `ok`, `condition`, `once`, `cooldown`, `actor_cooldown`, `speaker`, `just_said`, `pool`, `actor_busy`, `actor_hold`, `actor_quiet`. `failed` lists the parts of its condition that were false, and `wait` the time left |
| `errors` | Expressions that failed |

`DialogueBarks.why_not("dockhand_passing")` writes the trace as text. Read it before guessing why a bark is silent. A bark that plays with no actor in the scene still fires `bark_started` with a `null` actor, so a game can show it itself.

## Signals and saving

`DialogueBarks` has `bark_started(actor, line)`, `bark_finished(actor, line, interrupted)` and `bark_blocked(concept, reason)`. Its cooldowns and once-lines are part of `get_save_state()` and `set_save_state()`; `reset()` forgets them. `enabled = false` silences every bark and the trace says `disabled`. Added files stay added until `remove_resource()`.

## Making them without text

The graph editor's pool card has **Bark rules...** in its menu, and every line's **[ ]** button opens the same fields. From code:

```gdscript
talk.update_statement(line_id, {"priority": 2, "weight": 3.0, "hold": true})
```

`has_priority` is set by giving `priority`.

## Voice for barks

Give the actor a `voice_bank` (or set `DialogueBarks.voice_bank` once) and a line with an `#id` and a recording plays from the actor's `voice_anchor`: an `AudioStreamPlayer3D` under a `Node3D` anchor, an `AudioStreamPlayer2D` under a `Node2D`, a plain `AudioStreamPlayer` with no anchor. The bubble stays up as long as the recording. See [Localisation and Voice](Dialogue-Localisation-and-Voice).

## See also

- [Talk Syntax](Dialogue-Talk-Syntax) for pools and modifiers in the file
- [Staging and Lip Sync](Dialogue-Staging-and-Lip-Sync) for facing and mouths
- [Localisation and Voice](Dialogue-Localisation-and-Voice)
