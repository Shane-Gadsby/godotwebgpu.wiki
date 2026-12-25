`FloatingText.pop()` shows a few words at a place, which rise and fade. No scene, no nodes to pool.

```gdscript
FloatingText.pop("+$5", $Register)

FloatingText.set_style("damage", { "color": Color.RED, "motion": "fall" })
FloatingText.pop(str(damage), enemy, { "style": "damage" })
```

The `duration` option is milliseconds (900), or text such as `"0.9s"`. The place is a position, a 2D or 3D node, a Control or an element of a page. Motions are `rise`, `pop`, `fall` and `still`. Words at the same place stack instead of covering each other, and one node draws them all.
