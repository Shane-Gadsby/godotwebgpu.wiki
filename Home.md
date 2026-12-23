Documentation for [Godot WebGPU](https://github.com/Shane-Gadsby/godotwebgpu), a fork of Godot Engine that exports to the web with the Forward+ renderer on WebGPU.

These pages cover what the fork adds to Godot. Everything else works as described in the [Godot documentation](https://docs.godotengine.org).

## Sections

| Section | Covers |
| --- | --- |
| [Braced GDScript](Braced-GDScript) | GDScript with `{ }` blocks in `.gdb` files: syntax, formatting and conversion, editor plugins, exporting |
| [Box3D Physics](Box3D-Physics) | The default 3D physics engine: project settings, supported features, differences from Jolt, web and threading |
| [HTML and CSS UI](HTML-CSS-UI) | Game UI written in HTML and CSS and drawn by the engine (flex, grid, floats, tables, transitions, no browser), scripted from GDScript, with a UI editor and a Chrome layout parity harness, natively and on the web |
| [Dialogue](Dialogue) | Conversations written as text in `.talk` files or built in a node graph, played by `DialogueRunner`, with barks and actors, translations and voice-over, camera and lip sync cues, testing tools, importers for Dialogic, Yarn, Ink and articy:draft, and six HTML and CSS templates |
| [Engine Additions](Engine-Additions) | Exporting with WebGPU and how it differs from native, editor default folders, drag and drop onto lists, script editor input, web export options (including a Start button screen and fullscreen from the embedding page), shader baking, threaded rendering on the web, web audio, camera features (lens, glare, motion blur, exposure and local exposure, grain and LUTs, monitoring, autofocus and shake, the Panini projection), white balance, a custom tonemapper, colour grading, light shafts, GTAO, micro shadows, dynamic 3D resolution, the MetaHuman importer, building |

## The WebGPU renderer

The renderer's technical documentation lives in the repository, next to the code:

- [Architecture and design](https://github.com/Shane-Gadsby/godotwebgpu/blob/main/webgpu_site/ARCHITECTURE_AND_DESIGN.md)
- [Technical reference](https://github.com/Shane-Gadsby/godotwebgpu/blob/main/webgpu_site/TECHNICAL_REFERENCE.md)
- [Performance and optimisation](https://github.com/Shane-Gadsby/godotwebgpu/blob/main/webgpu_site/PERFORMANCE_AND_OPTIMIZATION.md)
- [Correctness and compatibility](https://github.com/Shane-Gadsby/godotwebgpu/blob/main/webgpu_site/CORRECTNESS_AND_COMPATIBILITY.md)
- [FAQ](https://github.com/Shane-Gadsby/godotwebgpu/blob/main/webgpu_site/FAQ.md)
- [Test tiers](https://github.com/Shane-Gadsby/godotwebgpu/blob/main/webgpu_tests/README.md)

## Downloads

Editors, export templates and the braced GDScript editor plugins are on the [latest release](https://github.com/Shane-Gadsby/godotwebgpu/releases/latest). Install the `.tpz` from the editor (**Editor > Manage Export Templates > Install from File**), then export with a **Web** preset; see [Exporting with WebGPU](Engine-Additions-WebGPU-Export). The Linux release also has an editor built with `precision=double` for large worlds, without export templates of its own.

The macOS editor is signed ad hoc, not notarized. The first time, open it with **System Settings > Privacy & Security > Open Anyway**, or run `xattr -dr com.apple.quarantine` on the app.
