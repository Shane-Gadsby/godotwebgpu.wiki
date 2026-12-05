Importing an Epic MetaHuman character as a rigged Godot scene with clothing and hair.

## Overview

The `metahuman` module adds a scene importer for `.dna` files, as written by Unreal's MetaHuman DCC export. Importing `head.dna` builds the whole character from its folder. Importing `body.dna` builds the body alone.

The imported scene contains:

- One `Skeleton3D` holding the body and face joints, with one shared skin.
- Every LOD of the body and head meshes, switched by visibility ranges.
- The clothing (`Clothing/*.fbx`), bound to the same skeleton.
- Materials for skin, eyes, teeth, eyelashes and clothing.
- Hair from the groom files (`Grooms/*.abc`).
- A `MetaHumanRig` node that evaluates the body and face rigs every frame.

When the folder has a `CharacterAssemblyManifest.json`, it supplies the clothing, the textures and the list of skin triangles hidden under the clothing. Without it, the rigs and meshes still import, with untextured materials.

The importer has been tested with a single MetaHuman export. Its rig evaluation uses OpenRigLogic, Epic's open-source (MIT) DNA reader and rig evaluator.

> **Note:** MetaHuman characters are subject to Epic's licence terms. Read them before shipping a character in a project made with another engine.

## Import options

| Option | Type | Default | Effect |
|---|---|---|---|
| `metahuman/include_body` | bool | `true` | Imports the body with the head. |
| `metahuman/include_clothing` | bool | `true` | Imports the clothing. |
| `metahuman/hide_skin_under_clothing` | bool | `true` | Removes the skin triangles the manifest lists as hidden under the clothing. |
| `metahuman/lods/face_lod_count` | int (1-8) | `8` | Number of head LODs imported. |
| `metahuman/lods/body_lod_count` | int (1-4) | `4` | Number of body LODs imported. |
| `metahuman/lods/distance_scale` | float | `1.0` | Scales the distances at which LODs switch. |
| `metahuman/materials/subsurface_scattering` | bool | `true` | Uses subsurface scattering in the skin material. |
| `metahuman/materials/skin_detail_size` | float (m) | `0.012` | How much skin one repeat of the tiling pore normal map covers. The importer scales the map to each skin mesh's UV density, so the face and the body get pores of the same size. The pore detail fades out with the mesh's first LOD, as in Unreal. |
| `metahuman/hair/scalp` | Enum: None, Shell, Strands | Strands | How scalp hair is imported. **Strands** draws decimated strands up close and cross-fades to a baked opaque shell. **Shell** uses the shell alone. |
| `metahuman/hair/scalp_strand_fraction` | float | `0.2` | Fraction of the groom's scalp strands kept. |
| `metahuman/hair/scalp_strand_points` | int | `10` | Points per scalp strand. |
| `metahuman/hair/scalp_strand_distance` | float (m) | `3.0` | Distance beyond which scalp strands give way to the shell. |
| `metahuman/hair/scalp_strand_coverage` | Enum: Solid, Hashed (needs TAA) | Solid | How strand coverage is drawn. Hashed coverage needs TAA. |
| `metahuman/hair/dynamic` | bool | `true` | Adds a `MetaHumanHairSimulator` that moves the scalp hair. |
| `metahuman/hair/guide_points` | int | `16` | Points per simulated guide curve. |
| `metahuman/hair/eyebrows` | Enum: None, Strands | Strands | Imports the eyebrow groom. |
| `metahuman/hair/eyelashes` | Enum: DNA Cards, Strands | Strands | Uses the eyelash groom, or the eyelash cards from the DNA. |
| `metahuman/hair/fuzz` | Enum: None, Strands | None | Imports the fuzz groom (fine facial hair). |
| `metahuman/hair/strand_fraction` | float | `1.0` | Fraction of eyebrow, eyelash and fuzz strands kept. |
| `metahuman/hair/shell_voxel_size_mm` | float | `3.0` | Voxel size used to build the hair shell. |
| `metahuman/hair/shell_triangles` | int | `8000` | Triangle count the hair shell is simplified to. |
| `metahuman/textures/configure_import` | bool | `true` | Sets the textures' import settings the first time they are used: VRAM compressed, size limited, and normal maps flagged and converted from DirectX convention. Settings you change afterwards are kept. |
| `metahuman/textures/max_size` | Enum | 2048 | Size limit applied by `configure_import`. |

Eyebrows and eyelashes are drawn as camera-facing strands that follow the face joints. The hair shell also casts the hair's shadow.

The materials are part of the imported scene. After updating the engine, select `head.dna` in the FileSystem dock and click **Reimport** to pick up fixes to the importer or its shaders; an existing import keeps the old materials.

## Clothing imported on its own

With `metahuman/include_clothing` on, the importer binds the clothing to the DNA skeleton for you. To dress a character by hand instead, for example an outfit FBX instanced under the `Skeleton3D` of `head.dna` to keep your own materials, tell the FBX which character wears it: select the FBX in the FileSystem dock, set its `metahuman/bind_to_dna` import option to the character's `head.dna` in the Import dock, and click **Reimport**. The option is empty by default, so no existing import changes.

The import then matches every skin bind to the bones of that DNA, and of the body DNA in the same folder:

- A bone with the same name matches.
- A name that differs only in case is renamed to the DNA's spelling, in the skin and in the FBX's own skeleton and animations. Unreal names the root joint `Root`; the DNA calls it `root`.
- A bind with no DNA bone and no vertices weighted to it is removed.
- A bind with no DNA bone that vertices are weighted to is kept, and the import prints a warning naming the bone and how many vertices use it. Those vertices follow the skeleton's first bone, so rename the bone in the source file.

To attach the clothing, set its `MeshInstance3D`'s **Skeleton** to the character's `Skeleton3D`.

A clothing mesh copied into a scene of your own before the reimport keeps its old `Skin` (with `Root`) saved in that scene: copy the mesh again after the reimport, or rename the bind in the `Skin` resource. Otherwise `Skeleton3D` keeps reporting `Skin bind #0 contains named bind 'Root' but Skeleton3D has no bone by that name` every time the scene loads.

The importer's own clothing path (`include_clothing`) now also warns only for an unmatched bone that vertices are weighted to, once per bone with the vertex count.

## Classes

| Class | Purpose |
|---|---|
| `MetaHumanRig` | A `SkeletonModifier3D` that runs both rigs after animation and before skinning. The body rig adds corrective joints (RBF, twist and swing) from the pose of the main joints, so you animate the skeleton's main joints as usual. The face rig turns face controls into face joint poses. Face controls are properties under `expressions/` (the `CTRL_expressions.*` controls) and `face_board/` (the face board controls), so animation tracks can key them; `control_mode` chooses which set drives the face. `set_control()`, `get_control()` and `reset_controls()` change them from code. The rig LOD follows the camera distance, or is fixed with `body_lod` and `face_lod`. |
| `MetaHumanDNA` | The rig data from a DNA file, without geometry. |
| `MetaHumanHairSimulator` | Simulates a groom's guide curves at a fixed rate and moves the hair meshes in `hair_meshes` with them. Has `gravity`, `wind`, `damping`, stiffness, `substeps` and `iterations` properties. Idle hair keeps its groomed shape. |
| `MetaHumanHairSimulation` | The guide curves of a groom and their binding to the skeleton. |

## Status

Done: the body and face rigs, meshes and LODs, clothing, materials, texture import settings, strand and shell hair, and hair simulation.

Not done:

- Wrinkle maps. The export includes the wrinkle textures but not the region masks needed to apply them.
- For the same reason, the pore detail also covers the lips, which Unreal masks out.
- Clothing normal maps lose their z component (the clothing shader reads the blue channel, which Godot's normal map compression sets to 0), so clothing normal detail does not render as authored. A fix is planned.
- No mapping from ARKit or Live Link inputs to the face controls is included.
- Only Alembic files in the Ogawa format are read; HDF5 Alembic files are not supported.

On a desktop GPU (RTX 4080 SUPER) in a WebGPU export, one character at its highest LOD with animated face, arms and head and dynamic hair renders in about 1.5 ms per frame. It has not been measured on lower-end hardware.

## See also

- [Shader Baking for the Web](Engine-Additions-Shader-Baking)
- [Engine Additions](Engine-Additions)
