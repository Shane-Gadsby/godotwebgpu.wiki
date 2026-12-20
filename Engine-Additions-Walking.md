`Node2D.walk_to()` sends a character to a place in one awaitable line.

```gdscript
if await customer.walk_to($Register, { "speed": 60, "route": grid }).finished:
	customer.order()
```

| Option | Meaning |
|---|---|
| `speed` | Pixels per second, 100 by default |
| `route` | An `AStarGrid2D`, a list of points, or `"straight"`. Without it: the navigation map when the scene has a `NavigationRegion2D`, else a straight line |
| `stop_distance` | Stop this far before the target |
| `partial` | Go as near as possible when there is no way there |
| `navigation_layers` | Which layers of the navigation map it may use |

It returns a `Walk2D`: `finished(arrived)`, `direction_changed(direction)`, `get_status()`, `cancel()` and a `speed` that can change on the way. A target node that moves is followed, and a new walk replaces the old one.

It moves the node directly, without collisions. For crowds and avoidance, use `NavigationAgent2D`.
