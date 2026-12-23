**Inherits:** [EditorDock](https://docs.godotengine.org/en/stable/classes/class_editordock.html)

The bottom panel that lists where a name is used in the project's HTML and CSS, grouped by file. Editor only, internal.

## Description

Shows the places that use a name, found by Find Usages, in a [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) with one branch per file. Selecting a place opens its file at that position. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_count_text](#method-get-count-text)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_heading](#method-get-heading)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_place_count](#method-get-place-count)() const |
| [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) | [get_tree_control](#method-get-tree-control)() const |
| void | [select_place](#method-select-place)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |

## Method Descriptions

<a id="method-get-count-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_count_text() const

Returns the text of the label that says how many places were found.

<a id="method-get-heading"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_heading() const

Returns the text of the heading label, which names what was searched for.

<a id="method-get-place-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_place_count() const

Returns the number of places listed.

<a id="method-get-tree-control"></a>
### [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) get_tree_control() const

Returns the [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) that lists the places.

<a id="method-select-place"></a>
### void select_place(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Opens the file of the place at `index` at that position, as clicking its row does. Prints an error if `index` is out of range.

---
*Generated from `modules/html_ui/doc_classes/HtmlUsagesPanel.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
