Rendering on a dedicated thread in thread-enabled web exports.

## Overview

On other platforms, `rendering/driver/threads/thread_model` set to **Separate** runs the renderer on its own thread. Upstream Godot cannot do this on the web. In this fork, a thread-enabled web export that uses WebGPU can render on a dedicated thread: the canvas is transferred to that thread as an `OffscreenCanvas`, the thread creates its own WebGPU device, and the browser's main thread runs only the game (scripts, physics, audio and input).

This removes nearly all rendering work from the main thread. In measurements on desktop Chrome, main-thread time per frame fell by about 80% on average across seven test scenes, with identical output.

Game logic for the next frame runs while the render thread draws the current one, as on other platforms. On a scene that is busy on the CPU this makes frames faster than the Safe model: with 600 animated characters, 16.5 ms a frame against 25.1 ms in desktop Chrome.

## Enabling it

| Option | Type | Default | Effect |
|---|---|---|---|
| `variant/thread_support` (Web preset) | bool | `false` | Upstream option. Exports with the thread-enabled template. Required. |
| `variant/separate_render_thread` (Web preset) | bool | `false` | Passes `--render-thread separate` to the engine, which takes precedence over `rendering/driver/threads/thread_model`. Shown only when `variant/thread_support` is enabled. |

With `variant/separate_render_thread` off, `rendering/driver/threads/thread_model` decides, as on other platforms.

It was on by default until December 2026. It is off by default because, like thread support itself, it needs the page served with the cross-origin isolation headers. Turn it on per preset. Presets saved before the change keep the value they had.

Thread-enabled exports need the page to be served with the cross-origin isolation headers (`Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`), as in upstream Godot. `progressive_web_app/ensure_cross_origin_isolation_headers` can provide them through the service worker.

## Limitations

- Only the WebGPU renderer (Forward+ and Mobile) can render from another thread. Compatibility (WebGL) exports keep rendering on the main thread.
- A browser that cannot use WebGPU from a worker falls back to the Safe model automatically.
- Exports without thread support, and thread-enabled exports with the Safe model, are not affected.
- Verified on desktop Chrome and Firefox. Safari and mobile browsers have not been measured.

## See also

- [Web Export Options](Engine-Additions-Web-Export-Options)
- [Web Platform Behaviour](Engine-Additions-Web-Platform)
- [Engine Additions](Engine-Additions)
