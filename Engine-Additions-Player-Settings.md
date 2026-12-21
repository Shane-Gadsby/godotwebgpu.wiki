Volumes, full screen, the language and your game's own settings: applied, saved and loaded by the engine, and bound to an options menu in one line each.

## From Controls

```gdscript
func _ready():
	PlayerSettings.bind_control($MusicSlider, "audio/music")
	PlayerSettings.bind_control($FullscreenCheckBox, "video/fullscreen")
```

## From an HTML page

```html
<input type="range" min="0" max="1" step="0.01" bind:value="PlayerSettings.audio_music">
<input type="checkbox" bind:checked="PlayerSettings.video_fullscreen">
```

## Ready-made settings

| Setting | Value |
|---|---|
| `audio/<bus>` | 0 to 1, one for every bus, its name in snake_case (`audio/sound_effects` for "Sound Effects"). The default is its volume in the bus layout |
| `video/window_mode` | `"windowed"`, `"maximized"`, `"fullscreen"` or `"exclusive_fullscreen"` |
| `video/fullscreen` | The same as a `bool` |
| `video/vsync` | `bool` |
| `video/camera_shake` | 0 to 1: how much `shake()` shakes the cameras |
| `language` | A locale, or `""` for the system's |

## Your own

```gdscript
PlayerSettings.add("gameplay/screen_shake", 1.0)
PlayerSettings.add("video/fps_limit", 0, func(fps): Engine.max_fps = fps) # called now and on every change
PlayerSettings.get_value("gameplay/screen_shake")
```

## Defaults

- Only what the player changed is saved, to `user://player_settings.cfg`. Change a default in an update and everyone who never touched that setting gets it.
- When you run from the editor and have changed a default, your own saved value for it is dropped with a message, so you see the new default. Players keep theirs.
- A game that never uses `PlayerSettings` has no file, and nothing changes for it.

## On the web

Browsers only allow full screen after a click or key press, so it isn't applied at start.

The [HTML and CSS UI](HTML-CSS-UI) game kit has a whole settings screen with a store of its own, for more than this covers (resolutions, key bindings, accessibility).

## If your game already has a `PlayerSettings`

Your own name wins. An autoload called `PlayerSettings` in your project hides the engine's one in scripts, with a warning when the project loads, and nothing has to be renamed. The engine's is still there as `Engine.get_singleton("PlayerSettings")`. See [Engine Additions](Engine-Additions).
