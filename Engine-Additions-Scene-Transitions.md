`transition_to_scene()` covers the screen, changes the scene behind the cover, and uncovers it again.

```gdscript
get_tree().transition_to_scene("res://shop.tscn", { "effect": "circle", "center": $Door })
```

Effects are `fade`, `wipe`, `circle` or a `shader` of your own with a `progress` uniform. On the web, the first transition with your own shader can hitch while the browser compiles it; the built-in ones do not need to compile one. The scene loads in the background, its first frames are drawn behind the cover, input is blocked, and it works while paused. `"show_progress": true` shows a bar on long loads.
