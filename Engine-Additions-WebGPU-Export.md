Exporting a Forward+ or Mobile project to the web, where it renders with WebGPU, and what differs from a native build.

## Overview

Upstream Godot exports to the web only with the Compatibility renderer (WebGL 2). This fork's web export templates render with WebGPU instead, so a project keeps its Forward+ or Mobile renderer in the browser: compute shaders, `RenderingDevice`, SDFGI, volumetric fog, SSR, TAA, FSR 2 and the rest of the RenderingDevice feature set. The web templates are built without the WebGL renderer, so a Compatibility project cannot be exported with them.

Most projects need no changes. Scenes, materials and shaders carry over as they are.

## Setting up an export

1. Use the editor and the export templates from the same release (see [Downloads](Home#downloads)). The editor converts the project's shaders to WGSL at export time for the templates it was built with; see [Shader Baking for the Web](Engine-Additions-Shader-Baking).
2. Run the editor with Forward+ or Mobile. An editor running Compatibility cannot bake shaders, and the export warns about it.
3. Keep `rendering/renderer/rendering_method.web` at Forward+ or Mobile. In this fork it defaults to the project's own `rendering/renderer/rendering_method`; upstream defaults it to `gl_compatibility`.
4. Add a **Web** export preset. The fork's options are described in [Web Export Options](Engine-Additions-Web-Export-Options).

A thread-enabled export (`variant/thread_support`) needs the page served with the cross-origin isolation headers, as in upstream Godot, and then renders on its own thread; see [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web).

## Browser support

| Browser | Status |
|---|---|
| Chrome and Edge, desktop | Supported. On Linux, start Chrome with `--enable-unsafe-webgpu --enable-features=Vulkan`. |
| Firefox, desktop | Supported. On Linux, set `dom.webgpu.enabled` and `gfx.webgpu.ignore-blocklist` in `about:config`. SDFGI renders slightly differently from Chrome. |
| Chrome, Android | Supported. Heavy Forward+ scenes are limited by the phone's GPU; a lower 3D resolution scale helps. |
| Safari, macOS and iOS | Untested. |
| Firefox, Android | Not supported. |

A browser without WebGPU cannot run the export. The default HTML shell then lists WebGPU among the missing features instead of starting the engine.

## Forward+ and Mobile

The page asks the browser for its high-performance GPU and requests as many sampled textures per shader stage as the GPU offers. Forward+ needs at least 48. On a device that offers fewer, Godot falls back to the Mobile renderer, as it does natively. Browsers that run WebGPU on a software adapter (for example headless Chrome) report fewer, so they run Mobile even when the project uses Forward+.

## Differences from native

| Area | On WebGPU |
|---|---|
| GPU readback | Reading data back from the GPU is asynchronous. `RenderingDevice.texture_get_data()`, `RenderingDevice.buffer_get_data()` and other calls that read GPU memory return empty data the first time, and the data a frame or more later. See [GPU readback](#gpu-readback). |
| MSAA | WebGPU supports 4x only. 2x and 8x use 4x. |
| Wireframe | `Viewport.DEBUG_DRAW_WIREFRAME` and other line or point polygon modes draw filled triangles. |
| HDR output | The canvas is 8-bit sRGB. |
| XR, variable rate shading | Not available. |
| Lost GPU device | The page must be reloaded. |
| Sampler border colour | Not supported. A texture with repeat disabled clamps to its edge. |
| Alpha to one | Ignored. |
| Stencil | Front and back faces share the front face's compare and write masks, with a one-time warning. |
| Textures per shader stage | A shader that indexes more texture array elements than the stage's limit (48 sampled textures on most GPUs) sees element 0 for the rest, with a one-time warning naming the shader. |
| 16-bit normalised textures | `R16`, `RG16` and `RGBA16` unorm and snorm formats are not supported; the engine uses its usual fallbacks. |
| Audio | Sounds use **Sample** playback by default, as in upstream web exports. See [Web Audio](Engine-Additions-Web-Audio). |

The fork's Forward+ test matrix renders each feature on WebGPU and on native Vulkan from the same scene and compares the frames; the [README](https://github.com/Shane-Gadsby/godotwebgpu#rendering-features) lists the features and the results.

## GPU readback

The browser delivers GPU data to the page only between frames, so a call that reads GPU memory cannot wait for it. Code that reads back data must call again on later frames until the data arrives:

```gdscript
var data := PackedByteArray()
while data.is_empty():
	await get_tree().process_frame
	data = rd.texture_get_data(texture_rid, 0)
```

The first, empty result is expected and is reported only with `--verbose`. Projects that never read back from the GPU, which is most games, are not affected. Several engine methods that used to read back on the web now produce their data on the CPU instead; see [Notable Fixes](Engine-Additions-Notable-Fixes).

## See also

- [Web Export Options](Engine-Additions-Web-Export-Options)
- [Shader Baking for the Web](Engine-Additions-Shader-Baking)
- [Web Platform Behaviour](Engine-Additions-Web-Platform)
- [Engine Additions](Engine-Additions)
