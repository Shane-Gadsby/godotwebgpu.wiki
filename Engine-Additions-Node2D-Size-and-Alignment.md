A width and a height on every `Node2D`, and one-click alignment inside the parent.

## Overview

In upstream Godot only `Control` nodes have a size and alignment presets. In this fork every `Node2D` has a **Layout** group in the inspector with a **Width** and a **Height**, and the 2D editor's toolbar has an align button for the selected 2D nodes and Controls. Aligning sets the position once: nothing follows the parent afterwards. For layout that follows, put `Control` nodes under the `Node2D`: they anchor to its size and follow it, as they would a `Control` parent.

## Width and height

The size is in the parent's pixels, with the node's scale included and its rotation left out.

| Node | Size | Changing it |
|---|---|---|
| `Sprite2D`, `AnimatedSprite2D`, `MeshInstance2D`, `MultiMeshInstance2D`, `Polygon2D`, `Line2D`, `PointLight2D`, `TouchScreenButton` | What the node draws | Changes `scale` |
| `CollisionShape2D`, `CollisionPolygon2D`, `BackBufferCopy`, `VisibleOnScreenNotifier2D` | The shape, polygon or rectangle | Read-only: change the shape, polygon or rectangle |
| Every other `Node2D` | A box, with no size until you set one | Resizes the box, never the children |

A box also has an **Origin**: the point of the box that sits at the node's position, from `(0, 0)` (top left, the default) to `(1, 1)` (bottom right). You can select the box and drag its handles in the 2D viewport, and `Control` children anchor to it.

## Control nodes inside a Node2D

A `Control` whose parent is a `Node2D` is laid out inside the node's layout rectangle (`get_layout_rect()`), the same way it is laid out inside a `Control` parent:

- Anchors, offsets, the anchor presets in the **Layout** menu, the anchor handles in the viewport and the grow directions all use it. For a box that is the box, origin included; for a node that draws something it is what it draws, so a `Label` set to **Full Rect** under a `Polygon2D` covers the polygon.
- When the size changes (the width, the box, the origin, the polygon, the points, the mesh, the texture or the shape), the `Control` children update straight away.
- Size flags (**Fill**, **Expand**, **Shrink**) only mean something inside a `Container`, under a `Node2D` just as under a plain `Control`. To arrange several `Control`s, give the `Node2D` a `Container` child set to **Full Rect**.
- A `Node2D` without a size is unchanged from upstream: stretched anchors take the viewport's size.

**Different from upstream:** there, a `Control` under a `Polygon2D`, `Line2D`, `MeshInstance2D`, `MultiMeshInstance2D`, `CollisionShape2D`, `CollisionPolygon2D` or `VisibleOnScreenNotifier2D` anchors to the viewport. Here it anchors to that node's content, so a scene with stretched anchors under one of them lays out differently. Anchors also start at the corner of the parent's rectangle, not at its origin: under a centred `Sprite2D`, a **Full Rect** `Control` sat half a sprite to the bottom right upstream and covers the sprite here.

## Aligning

Select 2D nodes or Controls and click the align button in the toolbar. There are nine positions, three horizontal-only and three vertical-only buttons, and a margin. Each click is one undo step, and locked nodes are skipped, as are Controls inside a `Container` (it places them itself). A `Control` keeps its anchors; its offsets change.

A node aligns inside its closest ancestor that has a size (a `Node2D` or a `Control`), or inside the viewport when there is none. Rotated and flipped nodes align by their outer edges.

## Scripting

| Member | What it does |
|---|---|
| `layout_width`, `layout_height`, `layout_size` | The size described above |
| `layout_origin` | The box's origin |
| `layout_box_size` | The box before the node's scale, which is what the scene file stores |
| `get_layout_rect()` | The rectangle in the node's own coordinates |
| `align_in_parent(horizontal, vertical, margin)` | Moves the node. Each axis takes `LAYOUT_ALIGN_KEEP`, `LAYOUT_ALIGN_BEGIN`, `LAYOUT_ALIGN_CENTER` or `LAYOUT_ALIGN_END` |
| `get_aligned_position(horizontal, vertical, margin)` | The position `align_in_parent()` would set, for a tween |

`Control` has `align_in_parent()` and `get_aligned_position()` too. The `LAYOUT_ALIGN_*` constants belong to `CanvasItem`, so `Node2D.LAYOUT_ALIGN_END`, `Control.LAYOUT_ALIGN_END` and a bare `LAYOUT_ALIGN_END` inside either script all work.

```gdscript
$Sprite2D.layout_width = 96
$Sprite2D.align_in_parent(Node2D.LAYOUT_ALIGN_END, Node2D.LAYOUT_ALIGN_END, Vector2(16, 16))
```

The names carry a `layout_` prefix because GDScript refuses a script variable that has the name of a native property. A plain `size` or `width` on `Node2D` would have stopped every existing 2D script that declares one from compiling.

A scene that uses these properties opens in official Godot, which ignores them. Scripts that use them do not run there.

## See also

- [Drag and Drop onto Lists](Engine-Additions-Drag-and-Drop-onto-Lists)
- [Editor Default Folders](Engine-Additions-Editor-Default-Folders)
