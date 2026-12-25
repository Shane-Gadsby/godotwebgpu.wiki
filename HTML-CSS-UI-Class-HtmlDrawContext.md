**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

**Experimental:** this class may be changed or removed in future versions.

The drawing calls of the callback given to [`HtmlElement.on_draw`](HTML-CSS-UI-Class-HtmlElement#method-on-draw): [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html)'s `draw_*` methods, drawing inside an element of a page.

## Description

A graph, a radial meter or a minimap draws with the calls of a Control's `_draw()`. [`HtmlElement.on_draw`](HTML-CSS-UI-Class-HtmlElement#method-on-draw) gives the callback one of these for the element; what it draws is part of the page. It sits where the element's background does: over the background and the `-godot-stylebox`, under the border, the text and the children, in the element's stacking context, so its `z-index` and the elements that overlap it apply. It is clipped by the clips of the elements around it and by the element's own `overflow` (a rounded `overflow: hidden` too: a minimap in a pill-shaped box) and moves, fades and filters with the layers it is in. A `<godot-slot>` cannot do that: its Control is drawn over the page.

```
func _ready():
	var meter = view.get_element_by_id("meter")
	meter.on_draw(func(d: HtmlDrawContext):
		var c = d.get_size() / 2.0
		d.draw_arc(c, 40.0, 0.0, TAU * value, 48, Color.ORANGE, 6.0, true))

func set_value(v):
	value = v
	meter.queue_draw()
```

The origin is the top left corner of the element's border box, whatever the page scroll or the element's transform. The callback is called when the element's chunk of the page is painted, which is the first time, after [`HtmlElement.queue_draw`](HTML-CSS-UI-Class-HtmlElement#method-queue-draw), and whenever the page paints that chunk again (the element moved or resized, its style changed). It must draw the same picture for the same state, as `_draw()` does, and must not change the page.

The object is valid inside the callback only. A call made on it later prints an error.

## Methods

| Returns | Method |
| --- | --- |
| void | [draw_arc](#method-draw-arc)(center: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), start_angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), end_angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), point_count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_circle](#method-draw-circle)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), filled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_colored_polygon](#method-draw-colored-polygon)(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), uvs: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html) = PackedVector2Array(), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) = null) |
| void | [draw_dashed_line](#method-draw-dashed-line)(from: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), to: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, dash: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 2.0, aligned: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_ellipse](#method-draw-ellipse)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), major: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), minor: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), filled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_line](#method-draw-line)(from: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), to: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_multiline](#method-draw-multiline)(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_multiline_colors](#method-draw-multiline-colors)(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_multiline_string](#method-draw-multiline-string)(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), alignment: `HorizontalAlignment` = 0, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, font_size: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 16, max_lines: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), brk_flags: [LineBreakFlag](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-linebreakflag) = 3, justification_flags: [JustificationFlag](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-justificationflag) = 3, direction: [Direction](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-direction) = 0, orientation: [Orientation](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-orientation) = 0) |
| void | [draw_polygon](#method-draw-polygon)(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), uvs: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html) = PackedVector2Array(), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) = null) |
| void | [draw_polyline](#method-draw-polyline)(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_polyline_colors](#method-draw-polyline-colors)(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_primitive](#method-draw-primitive)(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), uvs: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html) = PackedVector2Array(), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) = null) |
| void | [draw_rect](#method-draw-rect)(rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), filled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_set_transform](#method-draw-set-transform)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(0, 0), rotation: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, scale: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(1, 1)) |
| void | [draw_set_transform_matrix](#method-draw-set-transform-matrix)(xform: [Transform2D](https://docs.godotengine.org/en/stable/classes/class_transform2d.html)) |
| void | [draw_string](#method-draw-string)(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), alignment: `HorizontalAlignment` = 0, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, font_size: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 16, modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), justification_flags: [JustificationFlag](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-justificationflag) = 3, direction: [Direction](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-direction) = 0, orientation: [Orientation](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-orientation) = 0) |
| void | [draw_style_box](#method-draw-style-box)(style_box: [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html), rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html)) |
| void | [draw_texture](#method-draw-texture)(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1)) |
| void | [draw_texture_rect](#method-draw-texture-rect)(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), tile: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), transpose: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [draw_texture_rect_region](#method-draw-texture-rect-region)(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), src_rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), transpose: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, clip_uv: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_size](#method-get-size)() const |

## Method Descriptions

<a id="method-draw-arc"></a>
### void draw_arc(center: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), start_angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), end_angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), point_count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws an unfilled arc of a circle of `radius` around `center`, from `start_angle` to `end_angle` (radians, clockwise on the screen, 0 pointing right), as a polyline of `point_count` points. A difference of more than a full turn is cut to one. A `width` of `-1.0` is the thinnest line. Like `CanvasItem.draw_arc`.

<a id="method-draw-circle"></a>
### void draw_circle(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), filled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws a circle, filled or as an outline of `width`. Like `CanvasItem.draw_circle`.

<a id="method-draw-colored-polygon"></a>
### void draw_colored_polygon(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), uvs: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html) = PackedVector2Array(), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) = null)

**Experimental:** this method may be changed or removed in future versions.

Draws a filled polygon of one colour, split into triangles for you. `points` may be concave but must not cross itself. Like `CanvasItem.draw_colored_polygon`.

<a id="method-draw-dashed-line"></a>
### void draw_dashed_line(from: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), to: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, dash: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 2.0, aligned: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws a dashed line, each dash `dash` long. With `aligned` the first and last dash are whole and sit on the end points. Like `CanvasItem.draw_dashed_line`.

<a id="method-draw-ellipse"></a>
### void draw_ellipse(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), major: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), minor: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), filled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws an ellipse with the radius `major` along x and `minor` along y, filled or as an outline of `width`. Like `CanvasItem.draw_ellipse`.

<a id="method-draw-line"></a>
### void draw_line(from: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), to: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws a line from `from` to `to`. A `width` of `-1.0` is the thinnest line. Like `CanvasItem.draw_line`.

<a id="method-draw-multiline"></a>
### void draw_multiline(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws many separate lines in one call: each pair of `points` is one line. Like `CanvasItem.draw_multiline`.

<a id="method-draw-multiline-colors"></a>
### void draw_multiline_colors(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Like [`draw_multiline`](#method-draw-multiline), with a colour for each line. Like `CanvasItem.draw_multiline_colors`.

<a id="method-draw-multiline-string"></a>
### void draw_multiline_string(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), alignment: `HorizontalAlignment` = 0, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, font_size: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 16, max_lines: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), brk_flags: [LineBreakFlag](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-linebreakflag) = 3, justification_flags: [JustificationFlag](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-justificationflag) = 3, direction: [Direction](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-direction) = 0, orientation: [Orientation](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-orientation) = 0)

**Experimental:** this method may be changed or removed in future versions.

Draws text wrapped to `width`, from the baseline of the first line at `position`. A `null` `font` is the project's fallback font. `alignment` is a `HorizontalAlignment`. Like `CanvasItem.draw_multiline_string`.

<a id="method-draw-polygon"></a>
### void draw_polygon(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), uvs: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html) = PackedVector2Array(), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) = null)

**Experimental:** this method may be changed or removed in future versions.

Draws a filled polygon with a colour for each point and, optionally, a texture. Like `CanvasItem.draw_polygon`.

<a id="method-draw-polyline"></a>
### void draw_polyline(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws a line through `points`, joined at each point: a graph's curve. Like `CanvasItem.draw_polyline`.

<a id="method-draw-polyline-colors"></a>
### void draw_polyline_colors(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Like [`draw_polyline`](#method-draw-polyline), with a colour for each point. Like `CanvasItem.draw_polyline_colors`.

<a id="method-draw-primitive"></a>
### void draw_primitive(points: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), colors: [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html), uvs: [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html) = PackedVector2Array(), texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) = null)

**Experimental:** this method may be changed or removed in future versions.

Draws a point, a line or a triangle, by the number of `points` (1 to 4). Like `CanvasItem.draw_primitive`.

<a id="method-draw-rect"></a>
### void draw_rect(rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), filled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, antialiased: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws a rectangle, filled or as an outline of `width`. Like `CanvasItem.draw_rect`.

<a id="method-draw-set-transform"></a>
### void draw_set_transform(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(0, 0), rotation: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, scale: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = Vector2(1, 1))

**Experimental:** this method may be changed or removed in future versions.

Sets the transform of what is drawn after it, from the element's corner: a rotated gauge needle, a scaled plot. Call it again with no arguments to go back. Like `CanvasItem.draw_set_transform`.

<a id="method-draw-set-transform-matrix"></a>
### void draw_set_transform_matrix(xform: [Transform2D](https://docs.godotengine.org/en/stable/classes/class_transform2d.html))

**Experimental:** this method may be changed or removed in future versions.

Like [`draw_set_transform`](#method-draw-set-transform), from a [Transform2D](https://docs.godotengine.org/en/stable/classes/class_transform2d.html).

<a id="method-draw-string"></a>
### void draw_string(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), text: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), alignment: `HorizontalAlignment` = 0, width: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = -1.0, font_size: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 16, modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), justification_flags: [JustificationFlag](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-justificationflag) = 3, direction: [Direction](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-direction) = 0, orientation: [Orientation](https://docs.godotengine.org/en/stable/classes/class_textserver.html#enum-textserver-orientation) = 0)

**Experimental:** this method may be changed or removed in future versions.

Draws one line of text with its baseline at `position`. A `null` `font` is the project's fallback font. `alignment` is a `HorizontalAlignment`. Like `CanvasItem.draw_string`. For text that is part of the page, use an element and CSS instead.

<a id="method-draw-style-box"></a>
### void draw_style_box(style_box: [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html), rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html))

**Experimental:** this method may be changed or removed in future versions.

Draws a [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html) into `rect`. Like `CanvasItem.draw_style_box`.

<a id="method-draw-texture"></a>
### void draw_texture(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1))

**Experimental:** this method may be changed or removed in future versions.

Draws a texture at its own size with its top left corner at `position`. Like `CanvasItem.draw_texture`.

<a id="method-draw-texture-rect"></a>
### void draw_texture_rect(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), tile: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), transpose: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Draws a texture stretched (or tiled) over `rect`. Like `CanvasItem.draw_texture_rect`.

<a id="method-draw-texture-rect-region"></a>
### void draw_texture_rect_region(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), src_rect: [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html), modulate: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = Color(1, 1, 1, 1), transpose: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false, clip_uv: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true)

**Experimental:** this method may be changed or removed in future versions.

Draws the part `src_rect` of a texture over `rect`. Like `CanvasItem.draw_texture_rect_region`.

<a id="method-get-size"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_size() const

**Experimental:** this method may be changed or removed in future versions.

The size of the element's border box in pixels: what a graph is scaled to. It is the size at the last layout, so a callback draws the right size after a resize without being asked.

---
*Generated from `modules/html_ui/doc_classes/HtmlDrawContext.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
