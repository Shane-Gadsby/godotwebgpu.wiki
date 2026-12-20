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

For a sprite's opaque pixels only, turn on **Pointer > Pixel Perfect** on the `Sprite2D` or `AnimatedSprite2D` (`pointer_pixel_perfect`). Flips, regions, frames and texture repeat are counted, and the animated sprite tests the frame it's showing. It reads the texture's pixels on the CPU, so a texture with no image data kept (a `ViewportTexture`, say) is never hit.

## Which node gets the event

The one drawn on top, `Node2D` or `Control`, compared the way the renderer draws them: canvas layer, then `z_index`, then the tree (children over parents unless `show_behind_parent`, later siblings over earlier ones, and lower nodes over higher ones under a y-sorted parent). So a `Node2D` over a `Panel` takes the click, and a `Button` inside a `Node2D` takes it from the `Node2D`. Among themselves, Controls follow `z_index` only with **Input Follows Z Index** on (`gui/common/input_follows_z_index`, **GUI > Common** in the Project Settings). New projects have it on, the editor always does, and a project brought over from official Godot keeps the tree order until you turn it on. Before you do, look for a `ColorRect` or `Panel` with a `z_index` drawn over buttons: their mouse filter is **Stop** by default, so they'd start taking the clicks. Set it to **Ignore**.

## Tooltips

Set `pointer_tooltip_text` (**Pointer > Tooltip Text**) and it shows after `gui/timers/tooltip_delay_sec`, in the same popup as a Control's tooltip, and goes when the pointer leaves or a button is pressed. A parent set to **Pass** shows its own over children without one. For text that depends on where the pointer is, override `_get_pointer_tooltip(at_position)`.

The delay is now read each time a tooltip starts, for Controls too, so changing the setting while the game runs takes effect.

## Drag and drop

The same three methods as a `Control`, and drags cross freely between the two:

- `_get_drag_data(at_position)`: called once the left button, pressed on the node, has moved a few pixels. Return the data to start a drag, or `null` to carry on with ordinary pointer input. `set_drag_preview(control)` shows a Control under the pointer.
- `_can_drop_data(at_position, data)`: whether the node takes what's dragged over it (the cursor says so).
- `_drop_data(at_position, data)`: the drop.

```gdscript
# Card.gd
func _get_drag_data(_at_position):
	return self

# Slot.gd
func _can_drop_data(_at_position, data):
	return data is Card

func _drop_data(_at_position, data):
	data.global_position = global_position
```

A parent set to **Pass** gets asked when the node under the pointer doesn't start or take a drag.

### Drop zones

`DropZone2D` is the short way to drop something from the UI onto a place in the world. It takes drags from a `Control`, a `Node2D` or an element of an `HtmlView`:

```gdscript
func _ready():
	$DropZone2D.accept_check = func(data): return data is HtmlDataTransfer and data.has_data("meal")
	$DropZone2D.dropped.connect(func(data, _position): cook(data.get_data("meal")))
```

- `shape`: any `Shape2D`, edited with the usual handles in the 2D editor. No physics involved.
- `accept_check`, or the virtual method `_can_drop(data)`: what it takes. Its answer may change during a drag.
- `highlight`: a child to show while something that fits is being dragged, or only while it's over the zone (`highlight_when`).
- `drag_started`, `drag_entered`, `drag_exited`, `drag_ended` and `dropped(data, position)`.

It follows the camera, works by touch and gamepad, and never blocks clicks.

## Keyboard and gamepad focus

`input_focus_mode` (**Input Focus > Mode**): **Click** takes the focus on a click, **All** also by `ui_left`/`ui_right`/`ui_up`/`ui_down` (the nearest such node that way) and `ui_focus_next`/`ui_focus_prev` (tree order). The focused node gets keys, gamepad buttons and actions first, through the `focused_input` signal or `_focused_input(event)`; handle the event to stop it moving the focus. There's `grab_input_focus()`, `release_input_focus()`, `has_input_focus()` and the `input_focus_entered` and `input_focus_exited` signals for drawing a highlight.

One focus per window: a Control grabbing it takes it from the `Node2D` and the other way round. The `ui_*` actions move it between `Node2D`s and focusable Controls both ways; from a Control, the GUI's own pick stands unless a focusable `Node2D` is nearer that way (or comes first in the tree).

On their own the actions stay on one canvas, so a HUD in a `CanvasLayer` never swaps the focus with the world under the camera, and a gamepad can't wander out of a pause menu into the level. To link them on purpose, set a neighbour: **Input Focus > Neighbor Left** and the rest, **Next** and **Previous** on a `Node2D` (`input_focus_neighbor_left`, `input_focus_next`, ...), or the usual **Focus** neighbours on a Control. Either can point at a `Node2D` or a Control, anywhere.

## Lots of nodes

From 64 nodes with pointer input in a viewport, the ones keeping still are found through a spatial index (a bounding volume tree per canvas, in canvas coordinates so a moving camera costs nothing), and an event only tests the nodes near it. A node that moves leaves the index and is tested directly until it has kept still for a few input events, so a scene where every clickable node moves costs about what it did without the index. Nodes with their own `_pointer_has_point()` are always tested directly.

## Physics picking

`CollisionObject2D` (and so `Area2D`) keeps its own `input_event`, `mouse_entered` and `mouse_exited` from physics picking. This is separate, hence the `pointer_` names. It needs no body, shape or project setting, and it follows the draw order rather than the physics shapes. Physics picking runs after it, so a node set to **Stop** keeps the event from an `Area2D` underneath.

## Where it lives

`Node2D` (`scene/2d/node_2d.*`) holds the properties and signals; `Viewport` (`scene/main/viewport.cpp`, the `_pointer2d_*` functions) keeps the list of nodes with pointer input on, the hover and the captured pointers, and compares them with the `Control` under the pointer by `Viewport::canvas_item_draws_above()`. The spatial index is `Viewport::Pointer2D` (a `DynamicBVH` per canvas); `CanvasItem::_pointer_bounds_changed()` tells it when a node moves or resizes. Clicks by `z_index` among Controls are `Viewport::_gui_find_control_by_z()`, with the raised items listed by `CanvasItem::_update_gui_z_raised()`; focus across both kinds is the `Viewport::_focus_*` functions. Unit tests: `--test --test-case="*Pointer input*,*Clicks follow z_index*,*Focus moves between*"`.
