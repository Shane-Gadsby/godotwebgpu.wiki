Hover, clicks, touches and drags on any `Node2D`, without an `Area2D`, a collision shape or physics picking, in one hit order with `Control` nodes.

## Overview

In upstream Godot only a `Control` knows when the mouse is over it or when it's clicked. A sprite gets clicks through an `Area2D` with a collision shape and `physics_object_picking`, or through a script that checks every event in `_unhandled_input()`.

In this fork any `Node2D` can take pointer input itself. It's off by default and costs nothing while off. Turn it on with **Pointer > Filter** in the inspector (`pointer_filter`), which takes the same values as a Control's **Mouse > Filter**:

| Filter | What happens |
|---|---|
| **Ignore** (default) | The node isn't hit. Events go to whatever is under it. |
| **Stop** | The node gets the events over it and marks them handled, so its parents, `_unhandled_input()` and physics picking don't. |
| **Pass** | The node gets the events, then its parent nodes with pointer input get them too, up to the first one set to **Stop**. |

**Pointer > Cursor Shape** (`pointer_cursor_shape`) picks the cursor over the node, such as **Pointing Hand** on something clickable.

## Receiving events

```gdscript
extends Sprite2D

func _ready():
	pointer_filter = Control.MOUSE_FILTER_STOP
	pointer_cursor_shape = Control.CURSOR_POINTING_HAND
	pointer_entered.connect(func(): modulate = Color(1.2, 1.2, 1.2))
	pointer_exited.connect(func(): modulate = Color.WHITE)

func _pointer_input(event):
	if event is InputEventMouseButton and event.pressed and event.button_index == MOUSE_BUTTON_LEFT:
		print("Clicked at ", event.position)
```

- `pointer_input(event)` (signal) and `_pointer_input(event)` (virtual) get mouse buttons and motion, touches, drags and gestures, with the position in the node's local coordinates, as `_gui_input()` does for a `Control`.
- `pointer_entered` and `pointer_exited` fire as the mouse moves on and off. `is_pointer_hovered()` says whether it's over the node now. A parent set to **Pass** or **Stop** counts as hovered while the mouse is over a child that passes to it.
- A button or touch pressed on the node keeps sending that pointer's events to it until release, even outside it, so drags just work.
- The events come after `_input()` and before `_unhandled_input()`.

## The area that's hit

The node's layout rectangle, the one its **Width** and **Height** describe (see [Node2D Size and Alignment](Engine-Additions-Node2D-Size-and-Alignment)): a sprite's texture, a polygon's or line's bounds, or the box of a plain `Node2D`, which needs a size before it can be hit. Rotation, scale and skew are included, hidden nodes are never hit, and a `Control` parent that clips its contents clips the node too.

For another shape, override `_pointer_has_point(point)`:

```gdscript
func _pointer_has_point(point):
	return point.length() < 32.0 # A circle round the origin.
```

## Which node gets the event

The one drawn on top, `Node2D` or `Control`, compared the way the renderer draws them: canvas layer, then `z_index`, then the tree (children over parents unless `show_behind_parent`, later siblings over earlier ones, and lower nodes over higher ones under a y-sorted parent). So a `Node2D` over a `Panel` takes the click, and a `Button` inside a `Node2D` takes it from the `Node2D`. Controls keep the GUI's own order among themselves, which leaves `z_index` out.

## Physics picking

`CollisionObject2D` (and so `Area2D`) keeps its own `input_event`, `mouse_entered` and `mouse_exited` from physics picking. This is separate, hence the `pointer_` names. It needs no body, shape or project setting, and it follows the draw order rather than the physics shapes. Physics picking runs after it, so a node set to **Stop** keeps the event from an `Area2D` underneath.

## Limitations

- Rectangles (or your `_pointer_has_point()`), not a texture's opaque pixels.
- No gamepad or keyboard focus on a `Node2D`: use Controls for menus that need focus navigation.
- No tooltips, and no drag and drop through `_get_drag_data()`.
- Every pointer event tests each node with pointer input on: fine for hundreds, not meant for tens of thousands.

## Where it lives

`Node2D` (`scene/2d/node_2d.*`) holds the properties and signals; `Viewport` (`scene/main/viewport.cpp`, the `_pointer2d_*` functions) keeps the list of nodes with pointer input on, the hover and the captured pointers, and compares them with the `Control` under the pointer by `Viewport::canvas_item_draws_above()`. Unit tests: `--test --test-case="*Pointer input*"`.
