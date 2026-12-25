**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

**Experimental:** this class may be changed or removed in future versions.

One glyph of a text, as an [HtmlTextEffect](HTML-CSS-UI-Class-HtmlTextEffect) sees it.

## Description

What [`HtmlTextEffect._process_glyph`](HTML-CSS-UI-Class-HtmlTextEffect#method--process-glyph) is given: where the glyph is in the text, how long the text and the glyph have been there, and what to do to it. A glyph is a grapheme cluster: a letter with its combining marks, an emoji sequence. Indices count in reading order, so in right to left text the first glyph is at the right. The object is reused from glyph to glyph.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [age](#property-age) | `0.0` |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [args](#property-args) | `[]` |
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [color](#property-color) | `Color(1, 1, 1, 1)` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [count](#property-count) | `1` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [elapsed](#property-elapsed) | `0.0` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [index](#property-index) | `0` |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [offset](#property-offset) | `Vector2(0, 0)` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [reduced_motion](#property-reduced-motion) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [replace_color](#property-replace-color) | `false` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [rotation](#property-rotation) | `0.0` |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [scale](#property-scale) | `Vector2(1, 1)` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [visible](#property-visible) | `true` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [word_count](#property-word-count) | `1` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [word_index](#property-word-index) | `0` |

## Property Descriptions

<a id="property-age"></a>
### age: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `get_age()`

Milliseconds since the glyph was shown: the same as [`elapsed`](#property-elapsed) without a typewriter, and since the typewriter showed it with one.

<a id="property-args"></a>
### args: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) = `[]`

Accessors: `get_args()`

The numbers after the effect's name in the style sheet: for `-godot-text-effect: shimmer(4, 0.5)`, `[4.0, 0.5]`. Lengths are in px and times in milliseconds (`0.5s` and `500ms` both arrive as `500`); a bare number is as written.

<a id="property-color"></a>
### color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) = `Color(1, 1, 1, 1)`

Accessors: `set_color(value)`, `get_color()`

Multiplies the glyph's color, or replaces it with [`replace_color`](#property-replace-color). Its alpha always multiplies.

<a id="property-count"></a>
### count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `1`

Accessors: `get_count()`

How many glyphs the element's text has.

<a id="property-elapsed"></a>
### elapsed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `get_elapsed()`

Milliseconds since the element's text appeared (or [`HtmlElement.typewriter_restart`](HTML-CSS-UI-Class-HtmlElement#method-typewriter-restart) was called).

<a id="property-index"></a>
### index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_index()`

The glyph's place in the element's text, from 0.

<a id="property-offset"></a>
### offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = `Vector2(0, 0)`

Accessors: `set_offset(value)`, `get_offset()`

Moves the glyph, in px.

<a id="property-reduced-motion"></a>
### reduced_motion: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `is_reduced_motion()`

`true` under reduced motion, for an effect whose [`HtmlTextEffect.motion`](HTML-CSS-UI-Class-HtmlTextEffect#property-motion) is `false`.

<a id="property-replace-color"></a>
### replace_color: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_replace_color(value)`, `is_replace_color()`

Makes [`color`](#property-color)'s red, green and blue replace the glyph's color instead of multiplying it.

<a id="property-rotation"></a>
### rotation: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_rotation(value)`, `get_rotation()`

Turns the glyph about the middle of its cell, in radians.

<a id="property-scale"></a>
### scale: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = `Vector2(1, 1)`

Accessors: `set_scale(value)`, `get_scale()`

Scales the glyph about the middle of its cell.

<a id="property-visible"></a>
### visible: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_visible(value)`, `is_visible()`

`false` does not draw the glyph. It keeps its room.

<a id="property-word-count"></a>
### word_count: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `1`

Accessors: `get_word_count()`

How many words the element's text has.

<a id="property-word-index"></a>
### word_index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `0`

Accessors: `get_word_index()`

The word the glyph is in, from 0.

---
*Generated from `modules/html_ui/doc_classes/HtmlGlyphFx.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
