Fly a thing to a target, play a short effect on it, or keep a page element on something in the world: one call each.

## translate_to()

On every `Node2D`, `Control` and `HtmlElement`. The target is any of those, a `Node3D` as the camera sees it, or a position.

```gdscript
$Card.translate_to($Slot, { "duration": 400, "easing": "ease-out-back" })
await $Apple.translate_to($HUD/Bag, { "clone": true, "arc": 60, "scale": 0.5 }).finished
$Chest.translate_to($HUD/Coins, { "count": 10, "stagger": 50, "spread": 40, "on_land": func(_i): coins += 1 })
```

| Option | Meaning |
|---|---|
| `duration`, `delay`, `stagger` | Milliseconds (the default duration is 500), or text such as `"0.5s"` |
| `easing` | A CSS easing, `"ease-out-back"` and the like, a Curve or a Callable |
| `arc` | How far the path bends, in pixels |
| `scale`, `rotation`, `opacity` | What it has changed to on arrival |
| `from` | Start somewhere else |
| `clone` | A picture moves, above everything, and the original stays |
| `count`, `spread` | Several pictures, and how far they stray |
| `on_land` | Called as each arrives |

It returns a handle with `finished`, `landed`, `finish()`, `cancel()` and `pause()`. A moving target is followed. If the target is freed, it lands where the target last was.

## play_effect()

`"bounce"`, `"pop"`, `"shake"`, `"pulse"`, `"flash"`, with `duration`, `delay`, `strength`, `direction` and `repeat`. Only the drawing changes, so nothing is ever left displaced.

```gdscript
CanvasItemMotion.register_effect("wobble", func(t, strength, _direction):
	return { "rotation": sin(t * TAU * 3) * 0.2 * strength * (1 - t) })
$Chest.play_effect("wobble")
```

## follow()

For page elements: name tags, speech bubbles, health bars, timers.

```gdscript
tag.follow(player, { "offset": Vector2(0, -40) })
quest.follow(goal, { "edge": "stay" }) # data-follow="edge" and --follow-angle are there for CSS
```

In 3D also `full_size_distance` (smaller further away) and `hidden_by` (a collision mask). It is never a frame behind the camera.

## shake() and hit_stop()

```gdscript
$Camera2D.shake(6)       # pixels; Camera3D.shake(1.0) is in degrees
get_tree().hit_stop()    # 80 ms at 5% speed, real time
```

Times are milliseconds, including the `duration` of `shake()` (400) and `hit_stop()` (80). Knocks add up, to at most twice the strongest, and stay on whole pixels when the project snaps 2D transforms to pixels. A hit-stop leaves `Engine.time_scale` alone, and sound, HTML pages and timers that ignore the time scale go on. Two that overlap each end in their own time. Players can turn shaking down with `PlayerSettings` (`video/camera_shake`).

## Less motion

If the player asked the system for less motion, things arrive in the next frame without flying, and the signals still come.

## Bursts of particles

```gdscript
element.burst("sparkle")
$Chest.burst("coins", { "count": 40 })
```

Looks are `sparkle`, `confetti`, `puff`, `coins`, or a particle scene of your own. Nothing is shown when the player asked for less motion.
