Changes to how a web export behaves in the browser, apart from rendering and audio.

## Warnings in the browser console

In upstream Godot, everything the engine prints as a warning or an error reaches the browser console through `console.error()`, so a warning looks like a crash. This fork routes warnings (`push_warning()`, `WARN_PRINT`) to `console.warn()` instead. Errors, script errors and shader errors still go to `console.error()`.

A custom page can handle warnings itself with the `onPrintWarning` engine configuration callback, which receives the formatted warning text. Without it, `console.warn()` is used.

Some routine messages that were warnings are now verbose-only, such as the note printed when the first asynchronous GPU readback of a buffer returns no data yet, and refusals of the wake lock or orientation lock. To see verbose messages in an export, add `--verbose` to `GODOT_CONFIG['args']` in the exported HTML file.

## Keeping the screen on

`display/window/energy_saving/keep_screen_on` (default `true`) is now honored on the web, as it is on desktop platforms. The engine takes a Screen Wake Lock at startup, requests it again whenever the page becomes visible (browsers release it when the page is hidden), and releases it on exit. `DisplayServer.screen_set_keep_on()` and `DisplayServer.screen_is_kept_on()` work at run time.

`DisplayServer.has_feature(DisplayServer.FEATURE_KEEP_SCREEN_ON)` is `true` where the browser supports the Wake Lock API. Browsers do not offer it to pages served over plain HTTP, other than from `localhost`.

## Screen orientation

`DisplayServer.screen_set_orientation()` and `screen_get_orientation()` now work on the web, using the Screen Orientation API. The lock is requested immediately and again every time the page enters fullscreen, because mobile browsers allow it only in fullscreen. `DisplayServer.FEATURE_ORIENTATION` is reported only on devices with a touchscreen pointer, since desktop browsers always refuse the lock. The export options that set the orientation and enter fullscreen are described in [Web Export Options](Engine-Additions-Web-Export-Options#orientation-and-fullscreen).

## Canvas scaling

The default HTML shell renders the canvas at the project's configured resolution and scales it to fill as much of the browser window as possible while keeping its aspect ratio, centered and letterboxed. The scaling uses a CSS transform, so mouse and touch positions stay correct. The default shell sets the canvas resize policy to **Project** for this, regardless of `html/canvas_resize_policy`; a custom shell is not affected. It refits whenever the canvas changes size, including after `DisplayServer.window_set_size()` and when an embedding page's fullscreen ends.

## Loading progress

The loading bar in the default shell covers the engine's startup as well as the download. The engine starts up in short steps, yielding to the browser between them, and reports each completed phase, so the page stays responsive and the bar keeps moving after the download completes. Each phase has its own text, set in the export preset (see [Loading screen](Engine-Additions-Web-Export-Options#loading-screen)).

A custom page can follow the same phases with the `onStartupProgress(name, durationMs)` engine configuration callback.

## Pointer lock

Capturing the mouse (`Input.MOUSE_MODE_CAPTURED`) no longer logs an unhandled promise rejection in the browser console when the browser refuses the request, for example without a user gesture or during the browser's cooldown after unlocking.

## GPU selection

The page always asks the browser for its high-performance GPU adapter (`powerPreference: "high-performance"`) on systems with more than one. This is a hint that the browser may ignore.

## Reading pixels back from the GPU

On the web, the browser cannot make the CPU wait for the GPU. So `Texture2D.get_image()` on a texture the GPU draws (a `ViewportTexture` from `Viewport.get_texture()`, a `Texture2DRD`, a `DrawableTexture2D`, an `ImageTexture` in an exported project) returns `null` the first time, and later returns a copy that is a frame or more old. Natively it returns the pixels at once, so a project tested on the desktop can break on the web without an error. This is how the web behaves and is kept as it is; `RenderingServer.texture_2d_get()` does the same.

Use `Texture2D.get_image_async(callback)` instead. It works the same on every platform:

```gdscript
func save_screenshot():
	get_viewport().get_texture().get_image_async(func(image: Image):
		if image:
			image.save_png("user://screenshot.png"))
```

- The callback runs exactly once, a few frames later, on the main thread; never from inside the call.
- The image is what was drawn in the frame you called it, even from `_ready()`, so there is no need to await `RenderingServer.frame_post_draw` first.
- The image is `null` only if the texture is invalid, is freed before the pixels arrive, or the read fails. A black frame comes back as a black image.
- Several requests finish in the order you made them.
- The copy is made when a frame is drawn. If nothing is drawn (for example, the window is minimized with low processor usage mode on), the callback waits for the next frame that is.
- Textures whose pixels are not on the GPU call back with what `get_image()` returns.

To `await` it, let the callback emit a signal:

```gdscript
signal image_read(image: Image)

func capture(texture: Texture2D) -> Image:
	texture.get_image_async(image_read.emit)
	return await image_read
```

Keep one request per signal in flight: everything awaiting the signal resumes on its next emission.

Lower down, `RenderingServer.texture_2d_get_async(texture, callback)` does the same for a texture RID, and `RenderingDevice.texture_get_data_async()` and `buffer_get_data_async()` now always deliver the real data on the web, sometimes a frame later than natively (see [Notable Fixes](Engine-Additions-Notable-Fixes)).

Reading back a 1280×720 frame every frame costs about 0.25 ms of CPU per frame in Chrome on a desktop GPU, without stalling it.

## See also

- [Web Export Options](Engine-Additions-Web-Export-Options)
- [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web)
- [Web Audio](Engine-Additions-Web-Audio)
- [Engine Additions](Engine-Additions)
