Changes to how a web export behaves in the browser, apart from rendering and audio.

## Warnings in the browser console

In upstream Godot, everything the engine prints as a warning or an error reaches the browser console through `console.error()`, so a warning looks like a crash. This fork routes warnings (`push_warning()`, `WARN_PRINT`) to `console.warn()` instead. Errors, script errors and shader errors still go to `console.error()`.

A custom page can handle warnings itself with the `onPrintWarning` engine configuration callback, which receives the formatted warning text. Without it, `console.warn()` is used.

Some routine messages that were warnings are now verbose-only, such as the note printed when the first asynchronous GPU readback of a buffer returns no data yet, and refusals of the wake lock or orientation lock. To see verbose messages in an export, add `--verbose` to `GODOT_CONFIG['args']` in the exported HTML file.

## Files under res://

A web export reads `res://` from the pack first and then from the browser's in-memory file system, so a game can still write a file to `res://` while it runs and read it back. Every lookup the pack cannot answer is a trip through JavaScript, and a script that preloads many resources asked the same absent paths (an `.import` file that was never made, the source name of a file that is packed as a `.remap`) thousands of times at start-up.

This fork remembers those misses while a pack is mounted. A `res://` path the file system said does not exist stays a miss until something changes the file system through the engine: opening a file for writing, closing a safely saved one, renaming, removing or linking a file, or making a directory clears the whole list. A file the pack holds is never affected, because the pack is asked first. On Tuckr this takes about 100 ms off a start-up of about 1.6 s. Nothing changes off the web, or on the web without a pack (the web editor).

The one case it cannot see is a change made by JavaScript on the file system directly, for instance `FS.writeFile()` in a custom page. `Engine.copyToFS()` reports its writes, so use that for files the page adds to the game.

## Keeping the screen on

`display/window/energy_saving/keep_screen_on` (default `true`) is now honoured on the web, as it is on desktop platforms. The engine takes a Screen Wake Lock at startup, requests it again whenever the page becomes visible (browsers release it when the page is hidden), and releases it on exit. `DisplayServer.screen_set_keep_on()` and `DisplayServer.screen_is_kept_on()` work at run time.

`DisplayServer.has_feature(DisplayServer.FEATURE_KEEP_SCREEN_ON)` is `true` where the browser supports the Wake Lock API. Browsers do not offer it to pages served over plain HTTP, other than from `localhost`.

## Screen orientation

`DisplayServer.screen_set_orientation()` and `screen_get_orientation()` now work on the web, using the Screen Orientation API. The lock is requested immediately and again every time the page enters fullscreen, because mobile browsers allow it only in fullscreen. `DisplayServer.FEATURE_ORIENTATION` is reported only on devices with a touchscreen pointer, since desktop browsers always refuse the lock. The export options that set the orientation and enter fullscreen are described in [Web Export Options](Engine-Additions-Web-Export-Options#orientation-and-fullscreen).

## Canvas scaling

The default HTML shell follows the export preset's `html/canvas_resize_policy`.

- **Adaptive** (the default): the canvas fills the browser window in device pixels, and the project's stretch settings decide how the game fills it, as in a native window. Use this for sharp text and pixel art: for pixel art, the `canvas_items` stretch mode with the `integer` scale mode.
- **Project**: the canvas is drawn at the project's configured resolution, and the shell scales it to fill as much of the browser window as possible while keeping its aspect ratio, centred and letterboxed. The browser enlarges the picture, so text and pixel art come out soft or uneven. The scaling uses a CSS transform, so mouse and touch positions stay correct. It refits whenever the canvas changes size, including after `DisplayServer.window_set_size()` and when an embedding page's fullscreen ends. Official Godot leaves a Project-sized canvas unscaled.

Until December 2026 the shell forced **Project** whatever the preset said, so exports were always drawn at the project's base resolution and enlarged by the browser.

## Loading progress

The loading bar in the default shell covers the engine's startup as well as the download. The engine starts up in short steps, yielding to the browser between them, and reports each completed phase, so the page stays responsive and the bar keeps moving after the download completes. Each phase has its own text, set in the export preset (see [Loading screen](Engine-Additions-Web-Export-Options#loading-screen)).

A custom page can follow the same phases with the `onStartupProgress(name, durationMs)` engine configuration callback.

## Pointer lock

Capturing the mouse (`Input.MOUSE_MODE_CAPTURED`) no longer logs an unhandled promise rejection in the browser console when the browser refuses the request, for example without a user gesture or during the browser's cooldown after unlocking.

## GPU selection

On a machine with more than one GPU the page asks for the high-performance one by default, under both WebGPU and WebGL 2. The export option `html/power_preference` (Engine config `powerPreference`) can ask for the low-power one or leave the choice to the browser. It is a hint that the browser may ignore.

## Choosing the renderer (fallback exports)

- `onChooseRenderer(adapter)` in the Engine config is called when WebGPU could run; return `'webgl'`, or a Promise of it, to run the WebGL 2 build instead. It is not called when `?godot_renderer=` forces a renderer.
- If the WebGPU device is lost, the page reloads once into the WebGL 2 build, and unsaved game state is lost. Return `false` from `onWebGPUDeviceLost(reason, message)` to stop that. The default HTML shell passes its own handler to `startGame()`, so change it there.
- When WebGL 2 is drawn on the CPU, the `web_software_gl` feature tag is set and the page prints a console line, so feature overrides can lower settings.

## Compatibility (WebGL 2) frames

- A frame in which nothing changed is not drawn (`rendering/gl_compatibility/skip_unchanged_frames`, on by default on the web). Turn it off if the picture changes without the `RenderingServer` being told, for example when JavaScript draws into the canvas.
- Without thread support the canvas is not kept between frames, so `canvas.toDataURL()` or `drawImage()` from page JavaScript outside the engine's frame may read it blank.
- Shadow settings the project has not changed are lighter on the web: 2048 pixel atlases and the Hard filter. Add a `.web` override to keep the desktop values.
- On high pixel ratio and large screens the canvas is drawn smaller and stretched (`html/canvas_max_pixel_ratio` and `html/canvas_max_pixels`, see [Web Export Options](Engine-Additions-Web-Export-Options)).
- `get_image()` returns the pixels but stops the main thread until the GPU has caught up; `get_image_async()` and `get_image_awaitable()` do not wait, and answer a frame or two later.

## A lost WebGL context

A browser can take the WebGL 2 context away from a running game (a GPU reset, or a phone reclaiming the GPU from a background tab). Upstream shows an alert and the canvas stays black. This fork stops drawing, keeps the game running, and reloads the page once when the context comes back.

- A cancelable `godot-webgl-context-lost` event fires on `window`, so save there: unsaved progress is lost in the reload. `preventDefault()` keeps the page (the picture does not come back). In a thread-enabled export that is too late from GDScript, because the callback is deferred off the main thread.
- `onWebGLContextLost(willReload)` in the Engine config lets a custom shell show its own message; return `false` to keep the page.
- A second loss within a minute does not reload by itself; the default shell offers a **Reload** button.

## Files of a fallback export

A **WebGPU with WebGL 2 fallback** export has each build's JavaScript in its own file: `<name>.js` is the page's `Engine` class, and `<name>.webgpu.js` and `<name>.webgl.js` are the two builds. Upload all three; a custom shell still includes only `<name>.js`. A start on WebGL 2 downloads about half the script it used to.

## Reading pixels back from the GPU

On the web, the browser cannot make the CPU wait for the GPU. So `Texture2D.get_image()` on a texture the GPU draws (a `ViewportTexture` from `Viewport.get_texture()`, a `Texture2DRD`, a `DrawableTexture2D`, an `ImageTexture` in an exported project) returns `null` the first time, and later returns a copy that is a frame or more old. Natively it returns the pixels at once, so a project tested on the desktop can break on the web without an error. This is how the web behaves and is kept as it is; `RenderingServer.texture_2d_get()` does the same.

Await `Texture2D.get_image_awaitable()` instead. It works the same on every platform:

```gdscript
func save_screenshot():
	var image: Image = await get_viewport().get_texture().get_image_awaitable()
	if image:
		image.save_png("user://screenshot.png")
```

`get_image_awaitable()` starts the read and returns a `Signal` that is emitted once, with the `Image` (or `null`). Every call has its own signal, so any number of reads can be awaited at once. Await it in the same function, right away: the signal fires only once, on a later frame.

Without `await`, `Texture2D.get_image_async(callback)` does the same read and calls you back with the image:

```gdscript
func save_screenshot():
	get_viewport().get_texture().get_image_async(func(image: Image):
		if image:
			image.save_png("user://screenshot.png"))
```

Both forms behave the same:

- The result arrives exactly once, a few frames later, on the main thread; never from inside the call.
- The image is what was drawn in the frame you called it, even from `_ready()`, so there is no need to await `RenderingServer.frame_post_draw` first.
- The image is `null` only if the texture is invalid, is freed before the pixels arrive, or the read fails. A black frame comes back as a black image.
- Several requests finish in the order you made them.
- The copy is made when a frame is drawn. If nothing is drawn (for example, the window is minimised with low processor usage mode on), the callback waits for the next frame that is.
- Textures whose pixels are not on the GPU return what `get_image()` returns.

In a debug export, a synchronous `get_image()` or `RenderingServer.texture_2d_get()` that returns `null` because the pixels have not come back from the GPU yet prints a warning in the browser console (`console.warn`), once per texture, naming the asynchronous methods. The same goes for a script's synchronous `RenderingDevice.texture_get_data()` and `buffer_get_data()`, which return an empty array until the data has arrived, once per texture or buffer, pointing at `texture_get_data_async()` and `buffer_get_data_async()`. `Mesh.surface_get_arrays()` on an ArrayMesh or ImmediateMesh, `MultiMesh.buffer` and `GPUParticles3D.capture_aabb()` read the GPU the same way, so on the web their first call returns an empty array (or an empty AABB); debug exports warn once for mesh arrays. Call again on a later frame, or use the asynchronous methods. Release exports print nothing.

Lower down, `await RenderingServer.texture_2d_get_awaitable(rid)` and `RenderingServer.texture_2d_get_async(rid, callback)` do the same for a texture RID, and `RenderingDevice.texture_get_data_async()` and `buffer_get_data_async()` now always deliver the real data on the web, sometimes a frame later than natively (see [Notable Fixes](Engine-Additions-Notable-Fixes)).

Reading back a 1280×720 frame every frame costs about 0.25 ms of CPU per frame in Chrome on a desktop GPU, without stalling it. Larger and more frequent reads work too: a 1920×1080 HDR viewport can be read every frame, and the values match native. Downloads can use up to the project's staging limit (`rendering/rendering_device/staging_buffer/max_size_mb`, 128 MB by default) and never wait for room.

## GPU time

`RenderingServer.viewport_get_measured_render_time_gpu()`, the editor's Visual Profiler GPU times and `--gpu-profile` work on the web. They need the browser's `timestamp-query` WebGPU feature, which the page requests when the browser offers it; Chrome and Firefox do (Safari is untested). Without it they read 0, with no errors.

The browser returns the measurement asynchronously, so a GPU time on the web describes a frame drawn a few frames earlier. Measured against the browser's own timestamps, it is within about 3%, and measuring does not change the frame time.

```gdscript
func _ready():
	RenderingServer.viewport_set_measure_render_time(get_viewport().get_viewport_rid(), true)

func _process(_delta):
	var gpu_ms := RenderingServer.viewport_get_measured_render_time_gpu(get_viewport().get_viewport_rid())
```

## See also

- [Web Export Options](Engine-Additions-Web-Export-Options)
- [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web)
- [Web Audio](Engine-Additions-Web-Audio)
- [Engine Additions](Engine-Additions)
