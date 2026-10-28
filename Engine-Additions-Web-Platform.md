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

## See also

- [Web Export Options](Engine-Additions-Web-Export-Options)
- [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web)
- [Web Audio](Engine-Additions-Web-Audio)
- [Engine Additions](Engine-Additions)
