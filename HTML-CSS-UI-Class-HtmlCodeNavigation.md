**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Go to declaration, find usages, and rename in the code of an `.html` or `.css` text. Editor only, internal.

## Description

Resolves the name under the caret or the mouse (a class, ID, custom property, component, and so on) against the project index, and opens its declaration, lists its usages, or starts a rename across the project. It also underlines a name that has somewhere to go when the mouse is over it with <kbd>Ctrl</kbd> (<kbd>Cmd</kbd> on macOS) held. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| void | [choose](#method-choose)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [find_usages](#method-find-usages)(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, column: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1) |
| [PopupMenu](https://docs.godotengine.org/en/stable/classes/class_popupmenu.html) | [get_chooser](#method-get-chooser)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_chooser_count](#method-get-chooser-count)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_file_path](#method-get-file-path)() const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_hover_rect](#method-get-hover-rect)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_hover_text](#method-get-hover-text)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [go_to_declaration](#method-go-to-declaration)(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, column: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_choosing](#method-is-choosing)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_hover_active](#method-is-hover-active)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [rename](#method-rename)(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, column: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1) |
| void | [update_hover_at](#method-update-hover-at)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |

## Method Descriptions

<a id="method-choose"></a>
### void choose(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Opens the place at `index` of the chooser, the menu that lists several places. Does nothing if `index` is out of range.

<a id="method-find-usages"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) find_usages(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, column: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1)

Lists the usages of the name at (`line`, `column`), or at the caret if `line` is negative. Returns `true` if there was a name there, and `false` otherwise.

<a id="method-get-chooser"></a>
### [PopupMenu](https://docs.godotengine.org/en/stable/classes/class_popupmenu.html) get_chooser() const

Returns the [PopupMenu](https://docs.godotengine.org/en/stable/classes/class_popupmenu.html) that lets you choose between several places when a name has more than one place to go.

<a id="method-get-chooser-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_chooser_count() const

Returns the number of places in the chooser.

<a id="method-get-file-path"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_file_path() const

Returns the path of the file being edited.

<a id="method-get-hover-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_hover_rect() const

Returns the rectangle of the underlined name under the mouse, in the coordinates of the code editor. Returns an empty [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) if no name is underlined.

<a id="method-get-hover-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_hover_text() const

Returns the text of the underlined name under the mouse. Returns an empty string if no name is underlined.

<a id="method-go-to-declaration"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) go_to_declaration(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, column: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1)

Goes to the declaration of the name at (`line`, `column`), or at the caret if `line` is negative. On a declaration, it goes to a place that uses the name instead. Returns `true` if there was a name there, and `false` otherwise.

<a id="method-is-choosing"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_choosing() const

Returns `true` if the chooser menu is open.

<a id="method-is-hover-active"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_hover_active() const

Returns `true` if a name under the mouse is underlined.

<a id="method-rename"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) rename(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, column: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1)

Starts renaming the name at (`line`, `column`), or at the caret if `line` is negative. A tag with no declaration is renamed as a pair, its start tag and its end tag together. Returns `true` if there was a name there to rename, and `false` otherwise.

<a id="method-update-hover-at"></a>
### void update_hover_at(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Updates the underline for a mouse at `position`, in the coordinates of the code editor. A name is only underlined if it has somewhere to go: a declaration that is used, or a usage that has a declaration.

---
*Generated from `modules/html_ui/doc_classes/HtmlCodeNavigation.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
