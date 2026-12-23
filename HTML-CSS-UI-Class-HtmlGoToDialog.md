**Inherits:** [ConfirmationDialog](https://docs.godotengine.org/en/stable/classes/class_confirmationdialog.html)

The dialog that searches the symbols or the files of the project's HTML and CSS and goes to the one you choose. Editor only, internal.

## Description

Lists the classes, IDs, custom properties, keyframes, components, handlers, and rules of the project's `.html` and `.css` files, or the files themselves, and filters them as you type. At most 200 results are shown. Confirming opens the file at the chosen place. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| void | [confirm](#method-confirm)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_entry_count](#method-get-entry-count)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_shown](#method-get-shown)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_shown_count](#method-get-shown-count)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_status](#method-get-status)() const |
| void | [select_shown](#method-select-shown)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| void | [set_query](#method-set-query)(query: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |

## Method Descriptions

<a id="method-confirm"></a>
### void confirm()

Goes to the selected result and closes the dialog, as pressing the OK button does. Does nothing but close the dialog if no result is selected.

<a id="method-get-entry-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_entry_count() const

Returns the number of symbols or files the dialog can search, before the query filters them.

<a id="method-get-shown"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_shown(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns the result at `index` of the list as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the keys `display` (the text shown), `kind` (the name of the kind of symbol), `file`, `line`, and `column`. Returns an empty dictionary and prints an error if `index` is out of range.

<a id="method-get-shown-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_shown_count() const

Returns the number of results the current query shows.

<a id="method-get-status"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_status() const

Returns the text of the status line under the list, such as how many results match the query.

<a id="method-select-shown"></a>
### void select_shown(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Selects the result at `index` of the list. Does nothing if `index` is out of range.

<a id="method-set-query"></a>
### void set_query(query: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets the text of the search field to `query` and filters the list with it.

---
*Generated from `modules/html_ui/doc_classes/HtmlGoToDialog.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
