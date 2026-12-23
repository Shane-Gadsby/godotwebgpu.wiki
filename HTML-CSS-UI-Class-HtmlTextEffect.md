**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

**Experimental:** this class may be changed or removed in future versions.

A text effect written in a script, for `-godot-text-effect`.

## Description

The script hook of `-godot-text-effect`, in the manner of [RichTextEffect](https://docs.godotengine.org/en/stable/classes/class_richtexteffect.html). Register an effect on a view with [`HtmlView.register_text_effect`](HTML-CSS-UI-Class-HtmlView#method-register-text-effect) under a name, and `-godot-text-effect: name(1, 2)` runs [`_process_glyph`](#method--process-glyph) on every glyph of the element's text, every frame, with an [HtmlGlyphFx](HTML-CSS-UI-Class-HtmlGlyphFx) to change. The effect moves, scales, turns, colors or hides glyphs in paint; nothing it does reaches layout.

```
class Shimmer extends HtmlTextEffect:
    func _process_glyph(fx):
        var t = fx.elapsed * fx.args[0] + fx.index * 0.7
        fx.offset = Vector2(0, sin(t) * 2.5)
        fx.color = Color.from_hsv(0.55 + sin(t * 0.5) * 0.1, 0.45, 1.0)
        fx.replace_color = true
        return true

view.register_text_effect("shimmer", Shimmer.new())
# in the style sheet: .title { -godot-text-effect: shimmer(4) }
```

Under reduced motion an effect that moves things is not run (see [`motion`](#property-motion)); an effect that only changes color or opacity sets [`motion`](#property-motion) to `false` and is run with [`HtmlGlyphFx.reduced_motion`](HTML-CSS-UI-Class-HtmlGlyphFx#property-reduced-motion) `true`, where it should show its colors at rest.

Effects written as CSS (`wave()`, `transform(...)` with `calc()` and `char-index()`) are cheaper than a script call per glyph per frame; use a script for what CSS cannot say.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [motion](#property-motion) | `true` |

## Methods

| Returns | Method |
| --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [_process_glyph](#method--process-glyph)(fx: [HtmlGlyphFx](HTML-CSS-UI-Class-HtmlGlyphFx)) virtual |

## Property Descriptions

<a id="property-motion"></a>
### motion: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_motion(value)`, `is_motion()`

Whether the effect moves things. Under reduced motion ([`HtmlView.reduced_motion`](HTML-CSS-UI-Class-HtmlView#property-reduced-motion), `prefers-reduced-motion`) an effect with [`motion`](#property-motion) is not run at all.

## Method Descriptions

<a id="method--process-glyph"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) _process_glyph(fx: [HtmlGlyphFx](HTML-CSS-UI-Class-HtmlGlyphFx)) virtual

Called for every glyph. Change `fx` and return `true`; return `false` to leave the glyph as it was. `fx` is reused for the next glyph: keep nothing of it.

---
*Generated from `modules/html_ui/doc_classes/HtmlTextEffect.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
