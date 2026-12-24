Six ready-made dialogue screens in the UI kit, written in HTML and CSS and bound to a `DialogueRunner`. Pick one by the kind of game, theme it, or copy it and make it yours. A conversation does not care which one is on screen.

A template is three plain text files: a **page** (HTML), a **sheet** (CSS, with every look a `--dlg-*` custom property) and a small **script** for what a page cannot do. Nothing is compiled. The UI kit is the `ui_kit/` folder of `modules/html_ui/kits/game_ui`: use **Project > Tools > Add UI Kit**, or copy the folder into your project. See [HTML and CSS UI](HTML-CSS-UI) for the page language.

## The six templates

| Template | Script (in `res://ui_kit/screens/`) | Made for | What it adds |
| --- | --- | --- | --- |
| Classic box with a portrait | `talk.gd` | RPGs and adventures: the safe default | Typewriter, portrait follows the mood |
| Speech bubbles | `talk_bubbles.gd` | Chatter in the world, 2D and 3D | `anchor_speaker(id, node)`, `reply_anchor`: the bubble follows the speaker |
| Visual novel | `talk_novel.gd` | Sprites, a name plate | A stage from the speaker's `side`, `sprite` and `sprite_<mood>`; cues `stage enter`, `exit`, `clear`; Auto, Skip, a backlog |
| Choice wheel | `talk_wheel.gd` | Radial replies for a pad or a mouse | 1 to 8 replies on a ring; the stick points at one (`point_toward()`) |
| Subtitles and cinematic bar | `talk_subtitles.gd` | Barks, cutscenes, a timed choice | `auto` on, letterbox bars, a row of replies |
| Chat log | `talk_chat.gd` | A messenger | Typing dots, a scrolling history that follows the newest message |

## Play one

```gdscript
extends Control


func _ready() -> void:
	var box := preload("res://ui_kit/screens/talk_novel.gd").new()   # or talk.gd, talk_bubbles.gd, talk_wheel.gd, talk_subtitles.gd, talk_chat.gd
	box.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
	add_child(box)
	box.dialogue_theme = "parchment"                                  # light, dark, parchment, scifi, or the path of your own sheet
	box.finished.connect(func(reason: String) -> void: print("finished: ", reason))
	box.cue.connect(func(cue_name: String, args: Array) -> void: print("cue ", cue_name, " ", args))
	box.play(preload("res://dialogue/marra.talk"), "start", {"Quest": {"lantern": "", "met_keeper": false}, "Player": {"coins": 5}, "Lighthouse": null})
```

All six extend `screens/talk_base.gd`, which gives them:

| Member | Meaning |
| --- | --- |
| `play(resource, node, context)`, `play_file(path, node, context)` | Start a conversation. Returns an `Error` |
| `stop()`, `is_playing()` | |
| `advance()`, `pick(index)` | What the page's handlers call |
| signals `finished(reason)`, `line_started(line)`, `choice_made(choice)`, `cue(name, args)`, `history_changed` | |
| `dialogue` | The `DialogueRunner` inside it. Everything in [Getting Started](Dialogue-Getting-Started) applies to it |
| `history` | Every line and reply so far |
| `dialogue_theme` | `light`, `dark`, `parchment`, `scifi`, or the path of your own sheet |
| `auto`, `skip` | Go on by themselves; skip stops at replies |
| `choice_timeout`, `timeout_choice` | The time to answer. When it runs out: the `[fallback]` reply, or the first that can be taken |
| `pseudo_localisation`, `voice_bank` | Test long text; play recordings |

A page needs no script to show a conversation: `view.model = runner` and the page's own `advance()` and `choose(c.index)` handlers do it. The visual novel needs its script for the stage, Auto, Skip and the backlog, and the chat for its typing and history.

## What the player gets

- **Mouse and touch:** click or tap the line to finish it, then to go on; click or tap a reply.
- **Keyboard:** the accept action finishes and goes on; `1` to `9` take a reply; Tab and the arrows move between replies. **Pad:** the D-pad moves the focus, accept takes it. The wheel also follows the left stick.
- **Text speed** is the player's `gameplay/text_speed` setting (slow, normal, fast, instant), which sets `--dlg-cps`. `[pause=500]` and `[wait]` in a line work.
- **Reduced motion** (the kit's Accessibility setting or the system's) shows the whole line at once and stops every slide and fade.
- **Screen readers:** the box is a dialog. A line is read whole, once, from a `.dlg-sr` element, while the visible copy types itself out. A locked reply stays focusable with `aria-disabled="true"` and its reason in the button, so a pad and a screen reader can read why. The runner refuses it. The chat log is a `role="log"`.
- **Localisation:** static words on a page ("Continue", "Auto", "Skip", "Log") are messages the HTML UI translates. The lines are the file's, translated by line ID ([Localisation and Voice](Dialogue-Localisation-and-Voice)). Right to left works as in any page.

## The parts

Every template is made of the same parts, named alike, so a sheet written for one carries over to the others.

| Part (class) | What it is | Bound to |
| --- | --- | --- |
| `.dlg` | The root: `data-mood`, `data-speaker`, class `has-choices`, `data-timed` while a reply is timed | `mood`, `speaker_id`, `has_choices` |
| `.dlg-panel` | A styled box | none |
| `.dlg-name` | The speaker's name, in the speaker's `color` when the file gives one | `speaker`, `color` |
| `.dlg-text` | The line, typed out at the player's text speed | `html` |
| `.dlg-portrait` | The speaker's picture, or their first letter | `portrait` |
| `.dlg-advance` | The continue prompt, with the key or button of the device in use | `can_advance` |
| `.dlg-choices` > `.dlg-choice` | The replies: `.dlg-n` (number), `.dlg-choice-text`, `.dlg-reason`; `.locked` on one that cannot be taken | `choices` |
| `.dlg-timer` > `.dlg-timer-fill` | The time left to answer | the script |
| `.dlg-sr` | The line for a screen reader | `plain` |
| `.dlg-tool` | A small button (Auto, Skip, Log, Close) | the script |

Each template adds its own: `.dlg-bubble` and `.dlg-tail` (bubbles); `.dlg-stage`, `.dlg-sprite`, `.dlg-band` and `#backlog` (visual novel); `.dlg-wheel-ring` and `.dlg-hub` (wheel); `.dlg-bar` and `.dlg-caption` (subtitles); `.dlg-window`, `.dlg-log`, `.dlg-msg` and `.dlg-typing` (chat). Each sheet's first comment lists its parts.

## Restyle it

Three levels, from cheapest to most work.

**1. A variable.** Every look is a `--dlg-*` custom property that falls back to the kit's own tokens, so a dialogue with no theme follows the kit's style. Set them in a theme file (`:root { --dlg-text-size: 1.4rem; }`) or on `.dlg`:

| Group | Variables |
| --- | --- |
| Colour | `--dlg-bg` (a colour or a gradient), `--dlg-fg`, `--dlg-muted`, `--dlg-accent`, `--dlg-border`, `--dlg-scrim`, `--dlg-name-fg`, `--dlg-focus` |
| Replies | `--dlg-choice-bg`, `--dlg-choice-fg`, `--dlg-choice-hover-bg`, `--dlg-choice-border`, `--dlg-choice-radius`, `--dlg-choice-gap`, `--dlg-locked-opacity` |
| Shape | `--dlg-radius`, `--dlg-border-width`, `--dlg-shadow`, `--dlg-clip` (a `clip-path`: cut corners), `--dlg-pad`, `--dlg-gap`, `--dlg-max-width`, `--dlg-margin`, `--dlg-margin-narrow` |
| Type | `--dlg-font`, `--dlg-name-font`, `--dlg-text-size`, `--dlg-name-size`, `--dlg-name-transform`, `--dlg-line-height` |
| Portrait | `--dlg-portrait-size`, `--dlg-portrait-shape` |
| Motion | `--dlg-cps` (set from the player's text speed), `--dlg-speed` (transitions) |
| Box | `--dlg-box-width`, `--dlg-box-gap`, `--dlg-box-align` |
| Bubbles | `--dlg-bubble-bg`, `--dlg-bubble-fg`, `--dlg-bubble-radius`, `--dlg-bubble-max-width`, `--dlg-bubble-tail`, `--dlg-bubble-reply-bg`, `--dlg-bubble-reply-fg`, `--dlg-reply-width` |
| Visual novel | `--dlg-vn-band-bg`, `--dlg-vn-band-height`, `--dlg-vn-sprite-height`, `--dlg-vn-dim`, `--dlg-vn-name-skew`, `--dlg-vn-text-size`, `--dlg-vn-choice-radius`, `--dlg-vn-name-fg` |
| Wheel | `--dlg-wheel-radius`, `--dlg-wheel-squash`, `--dlg-wheel-item-width`, `--dlg-wheel-hub-size`, `--dlg-wheel-item-radius` |
| Subtitles | `--dlg-sub-bar-height` (0 for no bars), `--dlg-sub-bar-bg`, `--dlg-sub-size`, `--dlg-sub-fg`, `--dlg-sub-bg`, `--dlg-sub-outline` |
| Chat | `--dlg-chat-width`, `--dlg-chat-height`, `--dlg-chat-me-bg`, `--dlg-chat-me-fg`, `--dlg-chat-them-bg`, `--dlg-chat-them-fg`, `--dlg-chat-radius`, `--dlg-avatar-size` |

**Themes.** `ui_kit/dialogue/themes/light.css`, `dark.css`, `parchment.css` and `scifi.css` are style sheets of `--dlg-*` variables on `:root` and nothing else. `dialogue_theme = "scifi"` picks one, or `dialogue_theme = "res://ui/my_theme.css"` your own. A theme goes on top of the kit's sheets and stays when the kit's style changes (`UiKit.set_style()`). To make one, copy a theme file and change values: a theme need not set them all.

```css
/* res://ui/my_theme.css */
:root {
    --dlg-bg: #101820;
    --dlg-fg: #e8f0f8;
    --dlg-accent: #e6b450;
    --dlg-radius: 2px;
    --dlg-text-size: 1.3rem;
}
```

**2. A rule for who speaks, or how.** The root carries `data-speaker` and `data-mood`, so a style can follow them:

```css
.dlg[data-speaker="marra"] { --dlg-name-fg: #e6b450; }
.dlg[data-mood="afraid"] .dlg-text { color: #ff9a9a; }
```

**3. A rule for a part.** Add a sheet after the template's, or put a `<link>` in your copy of the page, and write `.dlg-box .dlg-portrait { border-radius: 0; }`. `stylesheets` is an array property and its getter returns a copy, so `box.stylesheets.append(sheet)` changes nothing. Take the array, add to it and assign it back:

```gdscript
func add_sheet(box, sheet: CssStyleSheet) -> void:
    var sheets: Array[CssStyleSheet] = box.stylesheets
    if not sheets.has(sheet):
        sheets.append(sheet)
        box.stylesheets = sheets

add_sheet(box, preload("res://ui/my.css"))
box.kit.style_changed.connect(func(_s): add_sheet(box, preload("res://ui/my.css")))
```

The template rebuilds `stylesheets` (the kit's sheets and the `dialogue_theme` sheet) when it enters the tree, when `dialogue_theme` is set and when the kit's style changes, and that drops a sheet you added. So add yours after the node is in the tree and after `dialogue_theme` is set, and again from `kit.style_changed` (the template's own handler is connected first, so yours runs after it).

A sheet a page links beats the view's stylesheets, so a `--dlg-*` set on `:root` in such a sheet hides a theme. Themes and variables go in `dialogue_theme` sheets, or in a rule for `.dlg`.

## Replace a part

Copy the template's page next to your game (and its script, if it has one), and change the markup. The names a page can bind are the runner's:

`active`, `speaker`, `speaker_id`, `html`, `plain`, `text`, `portrait`, `mood`, `color`, `choices`, `has_choices`, `can_advance`

and its handlers are `advance()` and `choose(c.index)`. Keep those and a part works wherever you put it. To show the portrait big beside the box instead of inside it, move the `.dlg-portrait` element out of `.dlg-panel` and give it its own rule. To drop a part, delete its element. A reply list you do not want is replaced by your own buttons that call `choose(i)`.

Choices are a list: `<template bind:for="c in choices" bind:key="c.index">`, with `c.text`, `c.html` (BBCode as markup), `c.plain`, `c.index`, `c.enabled`, `c.locked`, `c.reason`, `c.fallback` and `c.tags`. A locked reply stays in the list, greyed, with its reason, and keeps the focus so that a pad and a screen reader can read why.

A speaker's own properties reach the page too: `speaker marra "Marra" side:left sprite:res://a.png sprite_afraid:res://b.png` puts `side`, `sprite` and `sprite_afraid` in `line_started`'s dictionary and `get_line()` (the visual novel reads them), and `portrait_<mood>` replaces `portrait` while a line has that mood.

## Build your own

`ui_kit/dialogue/starter/` holds the least page that works (`starter.html`, `starter.css`, `starter.gd`), each part with a note. Copy the three files, rename them and grow it. Its script is `extends "../../screens/talk_base.gd"` and one line naming the page, and play, stop, accept, the number keys, themes, Auto, Skip, a timed reply and the history all come from `talk_base.gd`.

```gdscript
extends "res://ui_kit/screens/talk_base.gd"


func _init() -> void:
	super()
	_use_page(preload("my_talk.html"))
```

A script that extends `talk_base.gd` must not name a member after a `Control` one: `set_anchor()` is `Control`'s, which is why the bubbles' method is `anchor_speaker()`.

Not using the kit? A page of your own bound to a runner is all a dialogue needs: see [Getting Started](Dialogue-Getting-Started#5-or-write-your-own-page). A template is a screen, not a node you place, and it needs the kit's tokens and `kit.css`. A project that does not use the kit copies a page and `ui_kit/dialogue/base.css` and styles them itself.

## Bubbles over characters

Two things draw a bubble over a character in the world, and they are different:

- The **speech bubbles template** (`talk_bubbles.gd`) plays *conversations*: `box.anchor_speaker("marra", $Marra)` makes the bubble follow that node.
- A `DialogueActor` with `bubble_mode = BUBBLE_HTML` shows *barks* ([Actors and Barks](Dialogue-Actors-and-Barks)). The kit's `talk_bubbles` template does not play barks.

## See also

- [Getting Started](Dialogue-Getting-Started)
- [Staging and Lip Sync](Dialogue-Staging-and-Lip-Sync) for a portrait that follows the mouth
- [HTML and CSS UI](HTML-CSS-UI)
