**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

The CSS properties of one [HtmlElement](HTML-CSS-UI-Class-HtmlElement) as Object properties, so a [Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html) or an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) can drive them.

## Description

`element.css` returns one. Any CSS property is a property of it, spelled `background-color`, `background_color` or `backgroundColor`. Reading gives the computed value as the type that fits it, writing sets the element's inline style:

```
element.css.opacity = 0.5
var tween = create_tween()
tween.tween_property(element, "css:opacity", 0.0, 0.3)
tween.parallel().tween_property(element, "css:translate", Vector2(120, 0), 0.3)
tween.parallel().tween_property(element, "css:background-color", Color.RED, 0.3)
```

**Types.** Numbers (`opacity`, `z-index`, `flex-grow`) and lengths (`width`, `left`, `font-size`) are [float] (px; `width` and `height` read as the size the element has on screen when they are `auto`); colors are [Color](https://docs.godotengine.org/en/stable/classes/class_color.html); `translate`, `scale`, `transform-origin` and `object-position` are [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) (`translate: none` reads as `(0, 0)`, `scale: none` as `(1, 1)`); `rotate` is a [float] in degrees; everything else is a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) (`transform`, `display`, percentages, `auto`). Writing a [float] to a property that takes lengths sets px (to `rotate` deg), a [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) sets `rgba()`, a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) a pair, and a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) is any CSS value, so strings reach what the types above do not. Writing `""` removes the declaration.

The same properties are on the element itself as `css/<property>` and `style/<property>`, and on the view as `css/<selector>/<property>` (the first element the selector matches; a `#id` is looked up directly), which is what an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) track path names: `HtmlView:css/#menu/opacity`. In the editor the view lists the elements that have an id with a short set of properties (opacity, translate, rotate, scale, left, top, width, height, colors, font-size) so the track picker and the inspector's key buttons find them. The document has to be loaded when the player starts.

## Methods

| Returns | Method |
| --- | --- |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_element](#method-get-element)() const |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [get_value](#method-get-value)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| void | [set_value](#method-set-value)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |

## Method Descriptions

<a id="method-get-element"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_element() const

The element this object reads and writes. The same handle as [`HtmlElement.css`](HTML-CSS-UI-Class-HtmlElement#property-css) was read from; it goes invalid (see [`HtmlElement.is_valid`](HTML-CSS-UI-Class-HtmlElement#method-is-valid)) when the element is removed, and every read or write after that pushes an error and does nothing.

<a id="method-get-value"></a>
### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) get_value(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Reads one property as the computed value, in the type described above (lengths in pixels, colors as [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), angles in degrees), after running a pending update. Custom properties (`--name`) are read as strings. Pushes an error and returns `null` for a name that is not a CSS property this view supports, or when the element has been removed.

<a id="method-set-value"></a>
### void set_value(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Writes one property to the element's inline style, as [`HtmlElement.set_style`](HTML-CSS-UI-Class-HtmlElement#method-set-style) does, converting `value` as described above (`""` removes the declaration). Pushes an error and changes nothing for a name that is not a CSS property this view supports, or when the element has been removed. A value that the property cannot parse (a string such as `"banana"` for `width`) is ignored without a warning, and the declaration keeps what it had.

A number, a [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) or a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) written to a property the element's own style already has in that form (written before from script, or in its `style` attribute as a number with the same unit, `rgba(r, g, b, a)` or a pair) goes into the style as the value it is: no CSS text is made of it and none is parsed, and the text of the `style` attribute is only made when something reads it ([`HtmlElement.get_attribute`](HTML-CSS-UI-Class-HtmlElement#method-get-attribute), [`HtmlElement.get_style`](HTML-CSS-UI-Class-HtmlElement#method-get-style), `outer_html`, a selector such as `[style*="..."]`). The first write of a property, or one that changes its form (a `0` after a length, a `rgb()` colour), goes through the text. What reads back is the same either way.

---
*Generated from `modules/html_ui/doc_classes/HtmlCss.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
