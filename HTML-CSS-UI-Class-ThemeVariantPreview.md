**Inherits:** [PopupMenu](https://docs.godotengine.org/en/stable/classes/class_popupmenu.html)

Project > Tools > Preview Theme Variant: shows the editor's running scenes in another theme variant or font scale without changing the project. Editor only, internal.

## Description

The menu of **Project > Tools > Preview Theme Variant**. It lists the theme variants the project offers and a few root font sizes. The choice changes `ThemeDB.theme_variant` and `ThemeDB.root_font_scale` of the editor only, so that the 2D canvas, the Controls of the edited scene, and [HtmlView](HTML-CSS-UI-Class-HtmlView) pages can be checked without running the project. Nothing is written into a scene or a theme, and a project run from the editor starts from the project settings. The choice is remembered for the project. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| void | [choose_scale](#method-choose-scale)(scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [choose_variant](#method-choose-variant)(variant: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |

## Method Descriptions

<a id="method-choose-scale"></a>
### void choose_scale(scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Sets the root font scale of the editor to `scale` and remembers it. A `scale` of `0.0` or less goes back to the project's scale.

<a id="method-choose-variant"></a>
### void choose_variant(variant: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets the theme variant of the editor to `variant` and remembers it. An empty `variant` goes back to the project's variant.

---
*Generated from `modules/html_ui/doc_classes/ThemeVariantPreview.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
