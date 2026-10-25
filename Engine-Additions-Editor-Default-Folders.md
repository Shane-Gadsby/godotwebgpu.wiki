Per-project default folders for files created in the editor.

## Overview

Each project can set a default folder for each kind of file it creates. Create and save dialogs that are not tied to a particular folder propose the default folder of the file's category. Each of these dialogs has a **Make this the default folder for ...** check box, unticked by default. Ticking it and confirming the dialog makes the folder you saved to the new default: the project setting is written, `project.godot` is saved, and a toast confirms the change. The check box's tooltip shows the current default.

A default folder is ignored when it is empty, when the folder does not exist, and when the file is created from a specific folder in the FileSystem dock.

## Project settings

All settings are under **Project Settings > Editor > Default Folders**.

| Setting | Type | Default | Effect |
|---|---|---|---|
| `editor/default_folders/scripts` | String (folder) | `""` | Folder for new scripts. When empty, a new script is proposed next to the scene or resource it is created for. |
| `editor/default_folders/shaders` | String (folder) | `""` | Folder for new shaders and shader includes. When empty, a new shader is proposed next to the material or scene it is created for. |
| `editor/default_folders/materials` | String (folder) | `""` | Folder for new `Material` files. |
| `editor/default_folders/scenes` | String (folder) | `""` | Folder for scenes saved for the first time. |
| `editor/default_folders/settings` | String (folder) | `""` | Folder for configuration resources: `Environment`, `CameraAttributes`, `Compositor`, `Theme`, `AudioBusLayout`, `Shortcut`, `InputEvent` and `PhysicsMaterial`. |
| `editor/default_folders/resources` | String (folder) | `""` | Folder for every other resource type. |

When a setting is empty, the dialog opens where it was last used, as in upstream Godot.

A resource whose script defines a custom class falls in the category of its built-in base type.

Projects that set the older `editor/script/default_script_folder` setting have it moved to `editor/default_folders/scripts` when the project is opened. The move is saved with the next project settings save.

## Dialogs

| Dialog | Proposes the default folder | Check box |
|---|---|---|
| Create Script | Yes, unless opened from a FileSystem dock folder | Under **Path**. Hidden for built-in scripts. |
| Create Shader | Yes, unless opened from a FileSystem dock folder | Under **Path**. Hidden for built-in shaders. |
| Create New Scene (FileSystem dock) | No, it creates in the dock's folder | Yes |
| Save Scene As | For a scene saved for the first time | Yes |
| Save Resource As (inspector, resource picker, script, shader and theme editors, FileSystem dock **New Resource**) | For a resource that is not yet saved to a file, unless a folder was given | Yes, for the resource's category |

Models and audio are imported rather than created in the editor, so they have no default folder.

## See also

- [Drag and Drop onto Lists](Engine-Additions-Drag-and-Drop-onto-Lists)
- [Engine Additions](Engine-Additions)
