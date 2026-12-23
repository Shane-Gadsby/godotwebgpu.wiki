**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

The problems found in an `.html` or `.css` text, underlined and listed. Editor only, internal.

## Description

Checks an `.html` or `.css` text on a worker thread and underlines what it finds, marks the lines in the gutter, shows the count in a badge, lists the problems in a panel, and offers quick fixes. Which problems are reported is set by the `html_ui/editor/problems/*` project settings. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) | [get_badge](#method-get-badge)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_gutter_severity](#method-get-gutter-severity)(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) | [get_list](#method-get-list)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_problem_count](#method-get-problem-count)() const |
| [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | [get_problem_position](#method-get-problem-position)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_problem_rect](#method-get-problem-rect)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_problem_tooltip](#method-get-problem-tooltip)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_list_visible](#method-is-list-visible)() const |
| void | [set_list_visible](#method-set-list-visible)(visible: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [show_quick_fixes](#method-show-quick-fixes)() |

## Signals

<a id="signal-problems-changed"></a>
### problems_changed()

Emitted when the list of problems changed.

## Method Descriptions

<a id="method-get-badge"></a>
### [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) get_badge() const

Returns the [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) that shows the number of problems and opens the list.

<a id="method-get-gutter-severity"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_gutter_severity(line: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the severity of the worst problem on `line` (counted from `0`) as a number, where a lower number is more severe, or `-1` if the line has no gutter mark.

<a id="method-get-list"></a>
### [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) get_list() const

Returns the [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) that lists the problems.

<a id="method-get-problem-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_problem_count() const

Returns the number of problems found.

<a id="method-get-problem-position"></a>
### [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) get_problem_position(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the line and the column of the problem at `index`, counted from `0`, as the `Vector2i.x` and `Vector2i.y` of the result. Returns `(-1, -1)` if the problem has no place in the text at the moment, or if `index` is out of range.

<a id="method-get-problem-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_problem_rect(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the rectangle where the underline of the problem at `index` was drawn last, in the coordinates of the code editor. Returns an empty [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) if it was not drawn yet, or if `index` is out of range.

<a id="method-get-problem-tooltip"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_problem_tooltip(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the tooltip text for the problem at `index`. Returns an empty string if `index` is out of range.

<a id="method-is-list-visible"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_list_visible() const

Returns `true` if the list of problems is open.

<a id="method-set-list-visible"></a>
### void set_list_visible(visible: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Opens or closes the list of problems. The list stays closed if there are no problems.

<a id="method-show-quick-fixes"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) show_quick_fixes()

Opens the menu of quick fixes for the problems at the caret. Returns `false` and opens nothing if the editor is read-only or there is no fix to offer.

---
*Generated from `modules/html_ui/doc_classes/HtmlCodeProblems.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
