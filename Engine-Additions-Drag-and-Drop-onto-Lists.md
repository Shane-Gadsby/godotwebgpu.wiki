Dropping several files, folders, resources or nodes onto any list-like property or panel in the editor.

## Overview

In upstream Godot, only some lists accept drops, and most accept a single item. In this fork every list-like UI in the editor uses the same rules: you can drag one or many files or folders from the FileSystem dock, a resource from a resource picker, or one or many nodes from the Scene dock, and each dragged item becomes one entry. A drop stores the same value that a single property of the slot's type would get. Each drop is one undo step.

## What a dropped item becomes

What gets inserted depends on the type of the slot (the array's element type, the dictionary's key or value type, or the element property of a property array):

| Slot type | Dragged files or resources | Dragged nodes |
|---|---|---|
| Object holding a resource | The loaded resource, if its class or script class is allowed by the slot's type hint. When the hint lists several classes, the resource needs to match any one of them. | Not accepted |
| Object holding a node | Not accepted | The node, if its type is allowed |
| `String` / `StringName` with a file hint (`@export_file`) | The file's `uid://` path | Not accepted |
| `String` / `StringName` with a directory hint | The folder's `res://` path | Not accepted |
| `String` / `StringName` with a global file or directory hint | The absolute path | Not accepted |
| `String` / `StringName` without a hint | The `res://` path | Not accepted |
| `NodePath` | Not accepted | The path relative to the edited node, if the node type is allowed |
| Untyped (`Variant`) | The loaded resource | A `NodePath` relative to the edited node |

File hints' extension filters are honoured: a file that does not match the filter is not accepted. The relative `NodePath` is computed from the node the inspector is editing, or from the edited scene's root.

## Where you can drop

| UI | Behaviour |
|---|---|
| Array properties (`EditorPropertyArray`) | Every array type in the table above, including untyped arrays, `Array[String]` and `PackedStringArray`. Drop on the header, the **Add** button, or the expanded list. |
| Dictionary properties | Each item becomes an entry. When the keys are untyped, `String`, `StringName` or `int` and the values accept the items, the items become values: keyed by the item's name (made unique as "Name 2", "Name 3", ...) or, for `int` keys, by the next free integer. When the values hold plain data (not objects, node paths or untyped values), the items become keys with default values instead. |
| Property arrays (`EditorInspectorArray`), such as `AudioStreamRandomizer` streams, `MultiplayerSpawner` scenes, and `ItemList`, `OptionButton` and `TabBar` items | One element per item, placed in the element property that accepts it. The element's `name` or `text` is set from the item. Works on an empty array. |
| Project Settings > Autoload | Scripts and scenes are added as autoloads. |
| Project Settings > Localization | Translations, remaps, remap options and POT generation sources accept files, added the same way as through their file dialogs. |
| Audio bus effects | `AudioEffect` files and resources are appended to the bus. |
| Animation Library dialog | Animation library files add libraries. Animation files dropped on a library are added to it. |

Reordering by drag in these lists works as before.

## See also

- [Editor Default Folders](Engine-Additions-Editor-Default-Folders)
- [Engine Additions](Engine-Additions)
