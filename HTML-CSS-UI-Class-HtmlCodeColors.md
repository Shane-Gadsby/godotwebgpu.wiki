**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Color swatches at the end of the lines of an `.html` or `.css` text. Editor only, internal.

## Description

Draws a swatch at the end of each line for every color value on it, a swatch in the gutter for the first color of a line, and opens a color picker that writes the picked color back in the notation it replaces. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| void | [close_picker](#method-close-picker)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_color_count](#method-get-color-count)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_color_text](#method-get-color-text)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_gutter_swatch_rect](#method-get-gutter-swatch-rect)(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [ColorPicker](https://docs.godotengine.org/en/stable/classes/class_colorpicker.html) | [get_picker](#method-get-picker)() const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_swatch_rect](#method-get-swatch-rect)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_picking](#method-is-picking)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [open_picker](#method-open-picker)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |

## Signals

<a id="signal-colors-changed"></a>
### colors_changed()

Emitted when the list of colors or their swatches changed.

## Method Descriptions

<a id="method-close-picker"></a>
### void close_picker()

Closes the color picker, if it is open, and ends the undo step of everything picked since it opened.

<a id="method-get-color-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_color_count() const

Returns the number of color values found in the text.

<a id="method-get-color-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_color_text(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the source text of the color value at `index`. Returns an empty string and prints an error if `index` is out of range.

<a id="method-get-gutter-swatch-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_gutter_swatch_rect(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the rectangle of the gutter swatch of `line`. Returns a [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) with the position `(-1, -1)` and no size if the line has no color or the swatch is not visible.

<a id="method-get-picker"></a>
### [ColorPicker](https://docs.godotengine.org/en/stable/classes/class_colorpicker.html) get_picker() const

Returns the [ColorPicker](https://docs.godotengine.org/en/stable/classes/class_colorpicker.html) used by the color picker popup.

<a id="method-get-swatch-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_swatch_rect(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the rectangle of the swatch of the color at `index`. Returns a [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) with the position `(-1, -1)` and no size if that swatch is not shown.

<a id="method-is-picking"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_picking() const

Returns `true` if the color picker is open.

<a id="method-open-picker"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) open_picker(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Opens the color picker on the color at `index`, anchored under its swatch. Returns `false` and opens nothing if the editor is read-only, the swatch is not shown, or the color value spans several lines.

---
*Generated from `modules/html_ui/doc_classes/HtmlCodeColors.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
