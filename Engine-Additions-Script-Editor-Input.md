Mouse-button shortcuts and a configurable multiple-caret modifier for the script editor.

## Mouse-button shortcuts

In **Editor Settings > Shortcuts**, editor shortcuts can be bound to mouse buttons as well as keys, for example a mouse's side buttons. Built-in input actions (the `ui_*` actions in the same dialog) stay keyboard-only.

The script editor responds to mouse-button shortcuts wherever the click lands: its own shortcuts (zoom, move line, delete line, duplicate, find next and previous, and so on) and the items of its **Edit**, **Search** and **Go To** menus.

## Multiple-caret modifier

In upstream Godot, Alt+click adds a caret. This fork makes the modifier configurable.

| Setting | Type | Default | Effect |
|---|---|---|---|
| `text_editor/behavior/navigation/multiple_carets_modifier` (Editor Settings) | Enum: Alt, Cmd or Ctrl | Alt | The modifier that adds a new caret when left-clicking in the script editor. Choosing **Cmd or Ctrl** turns off Ctrl/Cmd+click symbol lookup, which uses the same modifier. |

The same choice is available on any `TextEdit` through the `caret_multiple_modifier` property (`TextEdit.MULTIPLE_CARETS_MODIFIER_ALT` or `TextEdit.MULTIPLE_CARETS_MODIFIER_CMD_OR_CTRL`, default Alt). It applies when `caret_multiple` is `true`.

## See also

- [Engine Additions](Engine-Additions)
