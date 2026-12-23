**Inherits:** [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html)

**Experimental:** this class may be changed or removed in future versions.

The [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html) a `Theme.stylesheet` makes for a box that a [StyleBoxFlat](https://docs.godotengine.org/en/stable/classes/class_styleboxflat.html) cannot show.

## Description

A Theme style sheet makes a [StyleBoxFlat](https://docs.godotengine.org/en/stable/classes/class_styleboxflat.html) for a box with a color, a border, rounded corners and one shadow. When the rule asks for more, it makes a [StyleBoxCss](HTML-CSS-UI-Class-StyleBoxCss): an `inset` `box-shadow`, more than one `box-shadow`, and a `linear-gradient()`, `radial-gradient()` or `url()` background on a box that has a border, rounded corners or a shadow.

It draws, bottom first: the outer shadows (the last one in the rule first), the background color, the background layers, the inner shadows, the border. A shadow's blur is a Gaussian edge with a standard deviation of half the blur radius, as in CSS, approximated by eight rings of vertex colors. An outer shadow is cut out of the border box when the box is not opaque; an inner shadow is clipped to the padding box. It needs no material of its own, so any [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) can draw it.

It is made by the style sheet and is not saved with a theme: the sheet makes it again on load.

## Methods

| Returns | Method |
| --- | --- |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_layer_count](#method-get-layer-count)() const |
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [get_shadow_color](#method-get-shadow-color)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_shadow_count](#method-get-shadow-count)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_shadow_inset](#method-is-shadow-inset)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |

## Method Descriptions

<a id="method-get-layer-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_layer_count() const

How many background gradients or images the box draws.

<a id="method-get-shadow-color"></a>
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) get_shadow_color(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

The color of the shadow at `index` (in the order the rule lists them, the first being on top).

<a id="method-get-shadow-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_shadow_count() const

How many shadows the box draws, outer and inner.

<a id="method-is-shadow-inset"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_shadow_inset(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Whether the shadow at `index` is an `inset` one.

---
*Generated from `modules/html_ui/doc_classes/StyleBoxCss.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
