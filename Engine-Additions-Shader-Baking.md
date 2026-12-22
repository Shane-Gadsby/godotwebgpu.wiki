Converting a project's shaders to WGSL when it is exported, so the browser does not have to.

## Overview

Godot's RenderingDevice shaders are SPIR-V. WebGPU needs WGSL. Without baking, the exported game converts every shader variant in the browser the first time it is drawn, which shows as a long stall on first launch. With `shader_baker/enabled` (on by default in Web presets), the editor converts every shader variant the project uses at export time and ships the result. A shader that does not exist at export time, such as one built at runtime with `Shader.new()` and `code`, is still converted in the browser.

Baking applies to projects that render with WebGPU, that is, with Forward+ or Mobile on the web. With Compatibility (WebGL), the option does nothing.

## Requirements

- An editor built with WebGPU support (`webgpu=yes`). The editors this fork releases are.
- The `wgsl_convert_cli` tool (`wgsl_convert_cli.exe` on Windows) in the same folder as the editor executable. Release editors ship it there. If it is missing, the export warns and continues without baking.
- The editor itself running Forward+ or Mobile. Under Compatibility the editor has no RenderingDevice and bakes nothing; the export warns about this.
- A rendering device while it exports. An editor started with `--headless` has none either: a command-line export made that way bakes nothing, writes no `.shaders.pck` and still exits 0, and the game then converts every shader in the browser (about 5 s to the first frame against 1.6 s baked, on one small game). The export log and the console warn `shader_baker/enabled is on, but this editor has no RenderingDevice renderer`. Export from a window, or under `xvfb-run` with `--rendering-driver vulkan` (lavapipe is enough). To export headless without baking on purpose, turn `shader_baker/enabled` off in the preset to silence the warning.
- Web export templates from the same build as the editor. A template built before the separate shader pack existed loads none of the baked shaders, and the export warns.

## Output files

| File | Contents | When it is loaded |
|---|---|---|
| `<name>.pck` | The game | At startup |
| `<name>.shaders.pck` | The baked shaders, with `shader_baker/separate_pack` | Preloaded with the main pack and mounted next to it |
| `<name>.shaders_extra.bin` | Shader groups deferred by variant pruning | Fetched at low priority while the engine starts |

`shader_baker/separate_pack` (default `true`) keeps the baked shaders out of the main pack. The shader pack changes only when the shaders do, and its bytes are the same for the same shaders, so a deploy that uploads whole files re-uploads less after a change to the game. The option is ignored for an encrypted pack, because the shader pack is written unencrypted; the shaders then go into the main pack.

## Variant pruning

`shader_baker/variant_pruning` (Disabled or Automatic, default Automatic) reduces what is shipped before the first frame.

With **Automatic**:

1. Shader groups the web renderer can never select are not baked. These include Forward Mobile's half-precision groups, variable rate shading, the volumetric fog groups that need image atomics, and every multiview group unless `xr/shaders/enabled` is on.
2. Forward+'s advanced shader group (motion vectors, separate specular, lightmaps, VoxelGI and SDFGI passes) is moved to `<name>.shaders_extra.bin`, unless the project uses TAA, FSR 2, LightmapGI, VoxelGI, SDFGI, subsurface scattering, or a compositor effect that needs motion vectors or separate specular. The export finds these by scanning the project settings and every scene, resource, shader and script in the project, including imported files.

A group the game needs before the extras file has arrived is compiled in the browser instead. If a group is needed later but missing from the extras, for example because a feature was turned on from GDExtension code the scan cannot read, the engine warns once at runtime.

Without a separate shader pack there is nowhere to put the extras, so the deferred groups are left out and compiled in the browser if they are ever needed.

With **Disabled**, every group is baked into the shader pack.

## Conversion cache

Converted WGSL is cached on disk, keyed by the hash of the shader's SPIR-V and the hash of `wgsl_convert_cli`. The cache is shared by every project the editor exports and survives editor updates; a different `wgsl_convert_cli` starts a new cache. Entries written more than 30 days ago are removed, and are converted again the next time they are needed.

The cache lives in the operating system's cache folder, for example `~/.cache/godot/webgpu_wgsl_bake/` on Linux.

| Environment variable | Effect |
|---|---|
| `WEBGPU_BAKE_CACHE=0` | Disables the cache. |
| `WEBGPU_BAKE_CACHE_DIR=<path>` | Uses another folder for the cache. |
| `WEBGPU_BAKE_JOBS=<n>` | Number of conversion jobs run in parallel (1 to 64). Defaults to the number of processor cores. |

Shader stages are converted in parallel batches, and an export can be cancelled while it converts. Stages that are identical across shaders are converted once.

## Baking for the target GPU

While shaders are baked for the web, the engine's capability queries answer as WebGPU would (no FP16, no image atomics, ...), so the baked variants are the ones the browser will ask for. Those answers apply only inside the baker: the editor's own viewport keeps rendering with its real GPU during the export, FSR 2 included.

## Shaders for features a game does not use

The shaders of features that many games never turn on are not loaded when the renderer starts: the camera effects of the tone mapper, the atmosphere, volumetric clouds, GTAO, the camera finish and histogram passes, GPU driven culling, virtual geometry and particle lights. A feature loads its shaders the first time it has work, which leaves about 4.5 MB of heap free at start for a game that uses none of them. The baker bakes all of them, so an export holds them in its pack and the game loads them from there without compiling. A project run from the editor, or from an export that was not baked, compiles them when the feature first appears on screen, which can cost one hitch.

## Export log

A shader stage that could not be converted is reported as a warning naming the shader and stage, for example `leaving one shader stage unbaked [SceneForwardClusteredShaderRD (Fragment stage)]`; the browser converts that stage when it is first needed. Variants the WebGPU renderer never uses and WGSL cannot express (multiview, 16-bit integers, image atomics) are skipped without a warning; run the editor with `--verbose` to see them and a summary of each bake.

## Cache cleanup

Two caches used to grow without limit and are now pruned automatically:

- **Export caches.** At the start of every export, `.godot/exported/<hash>` folders that have not been used for 7 days are removed. Each editor build writes its own folder, so these accumulated with every update.
- **Shader caches.** When the shader cache is initialised, shader group folders from other engine builds are removed. This applies to the editor's `.godot/shader_cache` and to an exported game's `user://shader_cache`, which on the web is stored in the browser's IndexedDB. Switching back and forth between two engine builds on the same project therefore recompiles shaders on each switch.

## See also

- [Web Export Options](Engine-Additions-Web-Export-Options)
- [Building](Engine-Additions-Building)
- [Engine Additions](Engine-Additions)
