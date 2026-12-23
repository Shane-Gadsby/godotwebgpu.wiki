**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

The HTML and CSS language support of one code editor: it holds the analyzed document the other helpers read. Editor only, internal.

## Description

Analyzes the text of an `.html` or `.css` file as it is typed and gives the code editor fold regions, bracket and tag matching, comment toggling, and smart typing rules. Helpers such as [HtmlCodeColors](HTML-CSS-UI-Class-HtmlCodeColors), [HtmlCodeProblems](HTML-CSS-UI-Class-HtmlCodeProblems), and [HtmlCodeNavigation](HTML-CSS-UI-Class-HtmlCodeNavigation) read its document and listen for [`document_changed`](#signal-document-changed). It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_match_info](#method-get-match-info)() const |
| void | [jump_to_match](#method-jump-to-match)() |
| void | [toggle_comment](#method-toggle-comment)() |

## Signals

<a id="signal-document-changed"></a>
### document_changed()

Emitted when the analyzed document was replaced after the text changed.

## Method Descriptions

<a id="method-get-match-info"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_match_info() const

Returns what the caret is next to, as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the keys `kind` (`"none"`, `"bracket"`, `"tag"`, or `"quote"`), `from` and `to` (a [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) each with the begin and end offsets in the text; `to` is `(-1, -1)` if there is no partner), and `matched` (`true` if there is a partner).

<a id="method-jump-to-match"></a>
### void jump_to_match()

Moves the caret to the bracket, quote, or tag that matches the one next to it. Does nothing if there is no match.

<a id="method-toggle-comment"></a>
### void toggle_comment()

Comments or uncomments the selected lines, or the line of the caret. Does nothing if the editor is read-only.

---
*Generated from `modules/html_ui/doc_classes/HtmlCodeEditor.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
