**Inherits:** [ConfirmationDialog](https://docs.godotengine.org/en/stable/classes/class_confirmationdialog.html)

The dialog that renames a name in the project's HTML and CSS, with a preview of every change. Editor only, internal.

## Description

Lists every place a name is used in the project, each with a check box, and renames the checked ones when confirmed. It reports why a new name is not valid, and when the rename also moves a file. It is used internally by the editor.

## Methods

| Returns | Method |
| --- | --- |
| void | [confirm](#method-confirm)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_checked_count](#method-get-checked-count)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_error](#method-get-error)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_new_name](#method-get-new-name)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_site_count](#method-get-site-count)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_summary](#method-get-summary)() const |
| [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) | [get_tree_control](#method-get-tree-control)() const |
| void | [set_new_name](#method-set-new-name)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |

## Method Descriptions

<a id="method-confirm"></a>
### void confirm()

Applies the rename to the checked places and closes the dialog, as pressing the Rename button does. Does nothing but close the dialog if the new name has an error.

<a id="method-get-checked-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_checked_count() const

Returns the number of places that are checked, and so would change.

<a id="method-get-error"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_error() const

Returns the text of the error label: why the new name cannot be used. Returns an empty string if the new name is valid.

<a id="method-get-new-name"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_new_name() const

Returns the new name in the name field.

<a id="method-get-site-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_site_count() const

Returns the number of places the rename would change, checked or not.

<a id="method-get-summary"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_summary() const

Returns the text of the summary line, such as how many changes in how many files the rename makes.

<a id="method-get-tree-control"></a>
### [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) get_tree_control() const

Returns the [Tree](https://docs.godotengine.org/en/stable/classes/class_tree.html) that lists the places.

<a id="method-set-new-name"></a>
### void set_new_name(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets the text of the name field to `name` and plans the rename again.

---
*Generated from `modules/html_ui/doc_classes/HtmlRenameDialog.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
