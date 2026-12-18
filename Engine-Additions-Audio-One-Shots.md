Play a sound once from any node, without adding a player to the scene: `play_audio_one_shot()` on any `Node2D` or `Control` (it's on `CanvasItem`) and on any `Node3D`. It makes an `AudioStreamPlayer2D` or `AudioStreamPlayer3D`, plays the clip, and frees the player when the sound finishes.

```gdscript
# The clip alone: from this node, on the Master bus.
play_audio_one_shot(preload("res://sfx/coin.ogg"))

# A bus by name, somewhere else, with settings.
var settings := AudioOneShotSettings.new()
settings.volume_db = -6.0
settings.random_pitch = 1.1 # up to 10% higher or lower each time
play_audio_one_shot(preload("res://sfx/explosion.ogg"), &"Effects", Vector2(400, 200), settings)
```

## The arguments

`play_audio_one_shot(stream, bus = &"Master", position = null, settings = null)`. Only the clip is required.

- **stream**: the clip.
- **bus**: the bus by name. One that doesn't exist plays on Master, as with any player.
- **position**: a `Vector2` (2D) or `Vector3` (3D) in world coordinates. `null` means the node's own position. For something in a `CanvasLayer`, like a HUD button, that's the point of the world showing where the node is on screen, so it pans the way you'd expect.
- **settings**: an `AudioOneShotSettings` resource. Every value has the player's own default, so `null` plays it as a fresh player would. Make one per kind of sound and reuse it, or save it as a `.tres` and export it.

It returns the player, so you can stop it early.

## AudioOneShotSettings

| Property | Default | What it does |
|---|---|---|
| `volume_db` | 0 | Volume. |
| `random_volume_offset_db` | 0 | Up to this many dB louder or quieter each play. |
| `pitch_scale` | 1 | Pitch and speed. |
| `random_pitch` | 1 | Up to this many times higher or lower each play, evenly in octaves (as `AudioStreamRandomizer`). 1 means none. |
| `from_position` | 0 | Where in the clip to start, in seconds. |
| `follow` | false | Add the player under the node, so the sound moves with it (and stops if the node goes). |
| `playback_type` | Default | Stream or sample, as on the players. |
| `max_distance` | 0 | Past this it isn't heard. 0 keeps the player's default: 2000 px in 2D, no limit in 3D. |
| `attenuation` | 1 | 2D only: how fast it fades with distance. |
| `unit_size`, `max_db`, `attenuation_model` | 10, 3, Inverse | 3D only, as on `AudioStreamPlayer3D`. |
| `panning_strength` | 1 | How much it pans by position. |
| `area_mask` | 1 | Which areas' bus overrides apply. |

## Where the player goes

Under the node's viewport, not the node, so the sound stays where it started and carries on when the node is freed: an enemy's death sound outlives the enemy. Turn on `follow` for a sound that should travel with the node.

If the node runs while the game is paused (a pause menu, say), so does its sound. Called from a `_ready()` while the scene is still being added, when its parent can't take new children yet, the player is added and started at the end of the frame rather than failing.

A looping clip never finishes, so its player is never freed: keep the returned player and stop it yourself.

## Where it lives

`CanvasItem::play_audio_one_shot()` (`scene/main/canvas_item.cpp`), `Node3D::play_audio_one_shot()` (`scene/3d/node_3d.cpp`), and `AudioOneShotSettings` (`scene/audio/audio_one_shot_settings.*`), which also holds the shared parts: the random volume and pitch, where the player goes, and the deferred start. Unit tests: `--test --test-case="*AudioOneShot*"`.
