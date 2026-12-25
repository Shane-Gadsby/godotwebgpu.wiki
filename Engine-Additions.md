Features this fork adds to the Godot engine and editor, apart from the WebGPU renderer itself.

Braced GDScript, Box3D and the HTML and CSS UI have their own sections: [Braced GDScript](Braced-GDScript), [Box3D Physics](Box3D-Physics), [HTML and CSS UI](HTML-CSS-UI).

## Editor

- [Editor Default Folders](Engine-Additions-Editor-Default-Folders): per-project folders for new scripts, shaders, materials, scenes, settings and other resources, with a check box in the create and save dialogs that sets them.
- [Drag and Drop onto Lists](Engine-Additions-Drag-and-Drop-onto-Lists): drop several files, folders, resources or nodes onto arrays, dictionaries, property arrays, the Autoload and Localization lists, audio bus effects and the Animation Library dialog.
- [Node2D Size and Alignment](Engine-Additions-Node2D-Size-and-Alignment): a width and a height on every `Node2D`, and toolbar buttons that align 2D nodes inside their parent or the viewport.
- [Node2D Pointer Input](Engine-Additions-Node2D-Pointer-Input): hover, clicks, touches and drags on any `Node2D`, in one hit order with `Control` nodes.
- [2D Light Occluders](Engine-Additions-2D-Light-Occluders): tile map occluders merged into larger outlines (no seams, far fewer occluders), and occluders traced from a sprite's alpha at run time.
- [2D Light Shapes](Engine-Additions-2D-Light-Shapes): `PointLight2D.shape`, a radial, spot, rectangle or line light drawn by the node with a falloff curve, shared textures and handles in the 2D editor.
- [2D Lighting](Engine-Additions-2D-Lighting): dropped lights counted and warned about, the 15 strongest lights chosen when more reach an item, a `Lighten` blend mode, lights that blend independently of their order, and `DirectionalLight2D` that follows the item cull mask.
- [2D Lighting Environment](Engine-Additions-2D-Lighting-Environment): `LightingEnvironment2D` for scene-wide 2D lighting settings, ambient occlusion of the ambient light, and volumetric light beams from `PointLight2D`. Off by default, free while off.
- [Player Settings](Engine-Additions-Player-Settings): volumes, full screen, the language and your own settings, applied and saved by themselves.
- [Moving and Effects](Engine-Additions-Moving-and-Effects): `translate_to()`, `play_effect()` and `follow()`.
- [Walking](Engine-Additions-Walking): `walk_to()` along a navigation map, a grid or points.
- [Floating text](Engine-Additions-Floating-Text): damage, money and messages in one call.
- [Scene transitions](Engine-Additions-Scene-Transitions): fade, wipe or circle between scenes.
- [Spotlight](Engine-Additions-Spotlight): point things out to new players.
- **Scene dock toggles:** press a visibility, lock or group icon in the Scene dock and drag up or down to give every row you pass over the same state, in one undo step. Unlocked 2D and 3D nodes keep an empty lock slot beside the visibility icon; click it to lock the node, no need to find the lock button in the 2D or 3D toolbar.
- [Script Editor Input](Engine-Additions-Script-Editor-Input): editor shortcuts bound to mouse buttons, and a choice of Alt or Ctrl/Cmd for adding carets.
- **Update notifications:** the project manager's "Update available" link checks Godot WebGPU's own releases on GitHub rather than Godot's, and opens the release page. A release counts as newer when it was built from a later commit than your editor. *Editor Settings > Network > Connection > Check for Updates* works as in Godot: Preview includes prereleases, Stable skips them, Patch stays on your engine's minor version; Offline mode disables it.

## Your own names win

A project's own global script class (`class_name`) or autoload singleton with the same name as a class this fork added (`PlayerSettings`, `SceneTransition`, `Spotlight`, `FloatingText`, `Walk2D`, `CanvasItemMotion`, `DropZone2D`, `SectionStreamer`, `NamedColorSource`, `AtmosphereTimeOfDay`, `AtmospherePreset`, `AcousticSurface3D` and `AudioOneShotSettings`) hides the engine's class in scripts, so a game that already has its own `PlayerSettings` autoload or `SceneTransition` class keeps working with no rename. You get one warning for each hidden name when the project loads. A script member or an inner class with such a name shadows the engine's class without any error either.

The engine's class is still reachable by name. A class with static methods (`FloatingText`, `Spotlight`, `CanvasItemMotion`) through `ClassDB.class_call_static("FloatingText", "clear")`, a class you can create through `ClassDB.instantiate("DropZone2D")`, and a singleton through `Engine.get_singleton("PlayerSettings")`. `SceneTransition` and `Walk2D` cannot be created by a script at all: the objects that `transition_to_scene()` and `walk_to()` return keep working, only the name is hidden. Classes that official Godot has keep official Godot's rule, so a `class_name Node` is still an error. A new fork class that should yield like this is marked with `ClassDB::set_class_project_overridable()` where it is registered.

## Export

- [Exporting with WebGPU](Engine-Additions-WebGPU-Export): setting up a Forward+ or Mobile web export, browser support, and what differs from native (GPU readback, MSAA, wireframe and other WebGPU limits).
- [Web Export Options](Engine-Additions-Web-Export-Options): options the fork adds to the Web export preset, including a Start button screen that downloads the game while it waits, fullscreen driven by the embedding page, screen orientation, fullscreen on the first tap, per-stage loading screen text and per-family texture packs.
- [Shader Baking for the Web](Engine-Additions-Shader-Baking): WGSL shaders baked at export time, shipped in a separate shader pack, with automatic variant pruning, a shared conversion cache and automatic cleanup of old export caches.

## Web runtime

- [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web): thread-enabled exports render on a dedicated thread that owns the canvas and the WebGPU device.
- [Web Platform Behaviour](Engine-Additions-Web-Platform): a warning channel in the browser console, Screen Wake Lock, orientation lock, canvas scaling, a loading bar that covers engine startup.
- [Web Audio](Engine-Additions-Web-Audio): Sample playback (the web default) brought in line with `AudioServer`, and warnings for what it cannot do.

## Audio

- [Audio One-Shots](Engine-Additions-Audio-One-Shots): `play_audio_one_shot()` on any 2D node, `Control` or 3D node plays a clip once on a bus by name, at the node's position or another, with optional settings, and cleans up after itself.

## Rendering

- [Camera](Engine-Additions-Camera): a real camera's lens, sensor, processing and monitor on `CameraAttributes`, `Camera3D` and `Environment`: sensor formats and lens optics, bokeh shapes, tilt-shift and glare, the Panini projection, motion blur and rolling shutter, metering modes, auto white balance and local exposure, film grain and camera LUTs, in-camera noise reduction and sharpening, monitoring overlays, autofocus and handheld shake. A table there shows which renderers support each.
- [Custom Tonemapper](Engine-Additions-Custom-Tonemapper): a tone curve shaped by slope, toe, shoulder, black clip and white clip on `Environment`, with Unreal Engine's Film parameters and defaults, every renderer.
- [Color Grading](Engine-Additions-Color-Grading): lift, gamma and gain, shadows/midtones/highlights, a channel mixer, split toning, colour filter, hue shift, vibrance and curves on `Environment`, every renderer.
- [Light Shafts](Engine-Additions-Light-Shafts): screen-space "god rays" from a `DirectionalLight3D` sun, set on `Environment`, every renderer.
- [GTAO](Engine-Additions-GTAO): Ground Truth Ambient Occlusion as a second SSAO method, closer to ray traced occlusion than ASSAO (Forward+ and the web).
- [Micro Shadows](Engine-Additions-Micro-Shadows): directional lights shadowed by the detail in each material's AO and normal maps (`Environment`), every renderer.
- [Light Flicker and Specular Size](Engine-Additions-Light-Flicker-and-Specular-Size): lamps that pulse on AC mains as a camera sees them, with rolling-shutter bands, and a highlight the size of the light on omni and spot lights.
- [Dynamic 3D Resolution](Engine-Additions-Dynamic-Resolution): holds a frame rate by lowering and raising the 3D render scale, measured by GPU time (native and WebGPU) or frame time, and leaves it alone when the CPU is the limit.
- [Camera White Balance](Engine-Additions-White-Balance): a colour temperature and green-magenta tint on `CameraAttributes`, as on a real camera, in every rendering method and on the web.

- **Compatibility glow follows its settings:** levels, strength, blend mode, mix and glow map have an effect, with a smaller blur filter than the other renderers. The threshold and Screen blend work on the sRGB-encoded scene, and bicubic upscaling is ignored.
- **Compatibility shadowed lamps:** an object receives the shadows of at most 4 omni and spot lamps, the nearest ones (`rendering/limits/opengl/max_shadowed_lights_per_object`); the others light it unshadowed. Past **Max Renderable Lights**, the lamps nearest the camera are used.
- **Settings the Compatibility renderer ignores:** it warns once when a project uses one (FSR sharpness, texture mipmap bias, a per-viewport anisotropy level, debanding, variable rate shading and others). `RenderingServer.is_dof_blur_supported()` and `RenderingServer.is_ssr_supported()` say whether to offer depth of field or screen-space reflections in a settings menu: both are `false` under Compatibility, and screen-space reflections under Mobile too.

## Importers

- [MetaHuman Importer](Engine-Additions-MetaHuman-Importer): imports a MetaHuman DNA export as a rigged scene with clothing and hair.

## Building

- [Building](Engine-Additions-Building): the build scripts, the Emscripten toolchain patches, and their defaults.

## Fixes

- [Notable Fixes](Engine-Additions-Notable-Fixes): user-visible bugs fixed in this fork, including WebRTC web/native differences, several of which also affect upstream Godot.

## See also

- [Home](Home)
