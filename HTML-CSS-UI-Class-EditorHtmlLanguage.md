**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The HTML and CSS language service of the editor: the project index of names that completion, navigation, and the color swatches read. Editor only, internal.

## Description

Reads every `.html`, `.htm`, `.css`, `.gd` and `.gdb` file the FileSystem dock knows on a worker thread and keeps the result as an index of the project's classes, IDs, custom properties, and similar names. It is used internally by the editor's HTML and CSS features, and is not meant to be used from scripts.

## Signals

<a id="signal-index-changed"></a>
### index_changed()

Emitted when the index changes: after a project scan finishes, and when the text of an open, unsaved code editor buffer is put into the index.

---
*Generated from `modules/html_ui/doc_classes/EditorHtmlLanguage.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
