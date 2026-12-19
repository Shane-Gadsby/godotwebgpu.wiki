A width and a height on every `Node2D`, one-click alignment inside the parent, and anchors (**Full Rect** and the other presets) that keep a 2D node in place when its parent or the window is resized.

## Overview

In upstream Godot only `Control` nodes have a size and alignment presets. In this fork every `Node2D` has a **Layout** group in the inspector with a **Width** and a **Height**, and the 2D editor's toolbar has an align button for the selected 2D nodes and Controls. Aligning sets the position once. For layout that follows, anchor the `Node2D` with the same presets a `Control` has (see [Anchoring a Node2D](#anchoring-a-node2d)), or put `Control` nodes under it: they anchor to its size and follow it, as they would a `Control` parent.

## Width and height

The size is in the parent's pixels, with the node's scale included and its rotation left out.

| Node | Size | Changing it |
|---|---|---|
| `Sprite2D`, `AnimatedSprite2D`, `MeshInstance2D`, `MultiMeshInstance2D`, `Polygon2D`, `Line2D`, `PointLight2D`, `TouchScreenButton` | What the node draws | Changes `scale` |
| `CollisionShape2D`, `CollisionPolygon2D`, `BackBufferCopy`, `VisibleOnScreenNotifier2D` | The shape, polygon or rectangle | Read-only: change the shape, polygon or rectangle |
| Every other `Node2D` | A box, with no size until you set one | Resizes the box, never the children |

A box also has an **Origin**: the point of the box that sits at the node's position, from `(0, 0)` (top left, the default) to `(1, 1)` (bottom right). You can select the box and drag its handles in the 2D viewport, and `Control` children anchor to it.

## Sizing a node from its children

Enable **Layout > Fit Children** (`layout_fit_children`) on a node with a box and the box becomes the extent of its
children: every visible child that has a size, followed as they move, resize, appear or disappear. **Width** and
**Height** turn read-only. Handy for treating a group of sprites and labels as one block to align, anchor or click
([Node2D Pointer Input](Engine-Additions-Node2D-Pointer-Input)).

| Child | Counted? |
|---|---|
| `Node2D` placed by its position | Yes, with its own size (a child that fits its children counts with that) |
| `Control` with all anchors at the top left | Yes. It's placed from the parent's origin rather than the box's corner, so measuring it can't move it |
| Anchored `Node2D` or `Control` (any other preset) | No: it fills the measured box, so a **Full Rect** `Panel` is a background that grows with the content |
| `Node2D` without a size of its own | With what is inside it, so sprites grouped under plain nodes are covered |
| Hidden, top-level, or with nothing in it | No |

The children's rectangles are measured, transparent borders included. Tick **Fit Pixel Perfect**
(`layout_fit_pixel_perfect`), just below **Fit Children**, to fit only the sprite pixels you can see. The box is then tight
around rotated children too. With an `AnimatedSprite2D` it follows each frame, so its size can change as the animation
plays.

Only a box can fit its children: a `Sprite2D` or `Polygon2D` keeps the size of what it draws.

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

## Anchoring a Node2D

The anchor button in the 2D toolbar, next to the align button, gives the selected `Node2D`s the same presets as a `Control`'s **Layout** menu, with a margin. The node then follows the rectangle it is anchored to: its closest ancestor that has a size, or the viewport when there is none (the blue rectangle in the editor). Typical uses: a background that covers the whole window, a bar along one edge, a minimap in a corner.

- **Full Rect** and the **Wide** presets stretch the node; the corner, edge and **Center** presets keep its size.
- How it follows a new size depends on the node, as for the width: a `Sprite2D` or a `Polygon2D` is scaled (and stays scaled to fit when its texture changes), a plain `Node2D` resizes its box, and a `CollisionShape2D` keeps its size and sits at the top left.
- The inspector's **Layout** group gets a **Mode** (**Position** or **Anchors**), an **Anchors Preset**, and the **Anchor Points** and **Anchor Offsets**, which work as on a `Control`, measured on the node's layout rectangle with its scale and without its rotation. Moving or resizing an anchored node changes its offsets and keeps its anchors. **Position** stops following.
- An ancestor without a size that moves is followed too, so a node anchored to the viewport stays on it. A `Camera2D` does not move the viewport's rectangle: use a `CanvasLayer` for things fixed to the screen.
- Each preset is one undo step, from the toolbar or the inspector.

### Keeping the aspect ratio

**Full Rect** stretches each axis on its own, so a sprite is distorted when the window has another shape. The **Aspect** choice in the same popup (and `layout_aspect` in the inspector) keeps the ratio: **Fit** (as large as fits, letterboxed), **Cover** (covers the whole area, reaching past it on one axis), **Width Controls Height** and **Height Controls Width**. The ratio is the content's (a sprite's texture, so the scale stays uniform) or the box's, unless `layout_aspect_ratio` is set; `layout_aspect_alignment` places the node in the space left over (centred by default). The anchors and offsets keep describing the area, so **Stretch** brings the old result back.

`Control` has the same three properties and the same **Aspect** choice in its anchor menu. There the ratio defaults to the minimum size's (a `TextureRect`'s texture); a child of a `Container` is placed by the container, so use an `AspectRatioContainer` there. Upstream Godot has no equivalent: anchors there always stretch.

## Scripting

| Member | What it does |
|---|---|
| `layout_width`, `layout_height`, `layout_size` | The size described above |
| `layout_origin` | The box's origin |
| `layout_box_size` | The box before the node's scale, which is what the scene file stores |
| `get_layout_rect()` | The rectangle in the node's own coordinates |
| `align_in_parent(horizontal, vertical, margin)` | Moves the node. Each axis takes `LAYOUT_ALIGN_KEEP`, `LAYOUT_ALIGN_BEGIN`, `LAYOUT_ALIGN_CENTER` or `LAYOUT_ALIGN_END` |
| `get_aligned_position(horizontal, vertical, margin)` | The position `align_in_parent()` would set, for a tween |
| `layout_mode` | `LAYOUT_MODE_POSITION` (the default) or `LAYOUT_MODE_ANCHORS` |
| `set_layout_anchors_and_offsets_preset(preset, margin)` | Anchors the node with a `Control.PRESET_*` preset and follows from then on; works before the node is in the tree |
| `set_layout_anchors_preset(preset, keep_offsets)`, `set_layout_offsets_preset(preset, margin)` | The two halves of it, as on `Control` |
| `layout_anchor_left` (and top, right, bottom), `set_layout_anchor(side, anchor, keep_offset)` | The anchors, saved only in anchors mode |
| `layout_offset_left` (and top, right, bottom), `set_layout_offset(side, offset)` | The offsets, saved only in anchors mode |
| `layout_aspect`, `layout_aspect_ratio`, `layout_aspect_alignment` | Keeping the aspect ratio inside the anchored area; `LAYOUT_ASPECT_*` constants on `CanvasItem` (`Control` has the same properties) |
| `update_layout_anchors()` | Applies the anchors now; rarely needed, since they follow on their own |

`Control` has `align_in_parent()` and `get_aligned_position()` too. The `LAYOUT_ALIGN_*` constants belong to `CanvasItem`, so `Node2D.LAYOUT_ALIGN_END`, `Control.LAYOUT_ALIGN_END` and a bare `LAYOUT_ALIGN_END` inside either script all work.

```gdscript
$Sprite2D.layout_width = 96
$Sprite2D.align_in_parent(Node2D.LAYOUT_ALIGN_END, Node2D.LAYOUT_ALIGN_END, Vector2(16, 16))

# Always cover the window, and keep a badge 16 pixels from the bottom-right corner.
$Background.set_layout_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
$Badge.set_layout_anchors_and_offsets_preset(Control.PRESET_BOTTOM_RIGHT, 16)
```

The names carry a `layout_` prefix because GDScript refuses a script variable that has the name of a native property. A plain `size` or `width` on `Node2D` would have stopped every existing 2D script that declares one from compiling.

A scene that uses these properties opens in official Godot, which ignores them, so anchored nodes stay where they were saved and do not follow. Scripts that use them do not run there.

## See also

- [Drag and Drop onto Lists](Engine-Additions-Drag-and-Drop-onto-Lists)
- [Editor Default Folders](Engine-Additions-Editor-Default-Folders)
