Dynamic 3D resolution lowers and raises a viewport's 3D render scale at run time to hold a frame rate, and stays put when the CPU, not the GPU, is the limit. It is off by default; a project that does not turn it on renders exactly as before.

## What it does

Dynamic 3D resolution picks a viewport's 3D render scale at run time so the game holds a frame rate. When the GPU
cannot keep up, the scale goes down. When the GPU has room again, the scale goes back up. 2D and UI always render at
full resolution. The upscaler you already chose stays in use: Bilinear, FSR 2 or TAA.

It only lowers the scale when resolution is the problem. If frames miss the target while the GPU has time to spare,
the CPU is setting the pace. Rendering fewer pixels would not help, so the scale stays where it is and the viewport
reports **CPU-limited**.

Changes are slow and deliberate. A change waits until the previous one has settled, and once the scale has settled it
rarely moves: in tests, 0 changes in 30-45 s windows with GPU timing.

A scale change no longer resets anything visible:
- auto exposure carries on, with no flash;
- FSR 2 keeps its history, because its context is made once at the largest size the controller can pick;
- TAA resamples its history into the new size;
- SSIL and SSR keep the last frame they read, resampled into the new size, so neither shows a frame without indirect light or reflections.

## How to turn it on

For the main window, open **Project Settings > Rendering > Scaling 3D** and turn on **Dynamic**.

For any other viewport, set it from a script:

```gdscript
var vp := get_viewport()            # or a SubViewport
vp.scaling_3d_dynamic_target_fps = 60.0
vp.scaling_3d_dynamic = true
vp.scaling_3d_effective_scale_changed.connect(func(scale): print("3D scale now ", scale))
```

`scaling_3d_scale` is the **starting** scale. The controller never changes that property. Read the scale actually in
use with `get_scaling_3d_effective_scale()`.

## The settings

| Viewport property | Project setting (main window) | Default | Meaning |
|---|---|---|---|
| `scaling_3d_dynamic` | `rendering/scaling_3d/dynamic` | off | On or off. Off behaves exactly as before. |
| `scaling_3d_dynamic_target_fps` | `rendering/scaling_3d/dynamic_target_fps` | 60 | The frame rate to hold. |
| `scaling_3d_dynamic_min_scale` | `rendering/scaling_3d/dynamic_min_scale` | 0.5 | Never render below this scale. |
| `scaling_3d_dynamic_max_scale` | `rendering/scaling_3d/dynamic_max_scale` | 1.0 | Never render above this scale. Above 1.0 supersamples when there is room (Bilinear only; other modes stop at 1.0). |
| `scaling_3d_dynamic_step` | `rendering/scaling_3d/dynamic_step` | 0.05 | The size of each change (0.01-0.25). Scales are multiples of it. A step up is one step; a step down goes straight to the scale that fits, rounded down to a multiple. Smaller follows the load more closely, with more but less visible changes. Larger changes less often, and each change shows more. |
| `scaling_3d_dynamic_remember` | `rendering/scaling_3d/dynamic_remember` | off | Save the settled scale and start from it next time (see below). |

These are read-only:
- `get_scaling_3d_effective_scale()`: the scale in use.
- `get_scaling_3d_dynamic_state()`: one of `OFF`, `STARTING` (the first 3 s, while shaders compile), `ADJUSTING`,
  `STABLE`, `CPU_LIMITED` or `AT_MIN_SCALE`.
- `get_scaling_3d_dynamic_source()`: `GPU_TIME` or `FRAME_TIME`, explained below.

The signal `scaling_3d_effective_scale_changed(scale)` fires on every change. The state is what a settings menu can
show, for example "Auto (1080p)" or "Limited by CPU".

The same controls exist on `RenderingServer` as `viewport_set_scaling_3d_dynamic*` and
`viewport_get_scaling_3d_effective_scale` / `_dynamic_state` / `_dynamic_source`. The getters are cheap enough to call
every frame.

## Remembering the scale between runs

With `scaling_3d_dynamic_remember` on, the scale is saved when the viewport becomes `STABLE` and the next run starts
from it. It goes in `user://scaling_3d_dynamic.cfg`, keyed by renderer, GPU, viewport path and window mode. Windowed
(also maximised), fullscreen and exclusive fullscreen each keep their own scale, because they are different pixel
counts and often different refresh rates. The mode is that of the window on the display that shows the viewport: for
a SubViewport, even one inside an embedded Window, it is the game's real window. When the mode changes while the game
runs, the scale saved for the new mode is put back.

On the web, a page can only go fullscreen after a click or key press, so a game starts from the windowed scale and
switches when the page goes fullscreen.

Files saved before window modes were part of the key still work: the first mode that starts takes the saved scale,
once, and the file is rewritten with the mode.

`user://` is per machine. On the web it is per browser, because it lives in the browser's IndexedDB.

To start over, delete the file, or the viewport's keys in it (they look like `/root@windowed` and `/root@fullscreen`). Your own "Auto" button can do the same.

To save it yourself instead, read `get_scaling_3d_effective_scale()` when the state is `STABLE`. Next run, set
`scaling_3d_scale` to the saved value before you turn `scaling_3d_dynamic` on.

## How it decides, and the limits

**With GPU time** (source `GPU_TIME`) it measures how long the GPU spends on the viewport. It lowers the scale when
that exceeds 95% of the frame budget, raises it when the next step would stay under 80%, and changes nothing in
between. This is the precise path. GPU time is available on:
- Vulkan, Direct3D 12 and Metal;
- desktop OpenGL (Compatibility);
- WebGPU, when the browser offers `timestamp-query`. Current Chrome and Firefox both do.

**Without GPU time** (source `FRAME_TIME`) it works from frame time. That covers WebGL, OpenGL ES, and WebGPU without
`timestamp-query`. It has three habits:
- It tries a step down. If the frame does not get faster, it puts the scale back and reports `CPU_LIMITED`.
- It tries a step up, and steps back if that misses. That scale is not tried again for a while: 10 s at first,
  doubling up to 2 minutes.
- On WebGPU, how many frames the browser has queued often settles "GPU- or CPU-bound?" at once, so many of these
  tries are skipped.

The frame-time path is slower to settle and moves more often while it learns. On a display whose refresh rate is at
or below the target (a 60 Hz screen with a 60 fps target), frame time cannot show spare room. In that case this path
can only hold a scale that works and occasionally try the next one.

**Per renderer:**

| Renderer | Scaling modes | GPU time |
|---|---|---|
| Forward+ (desktop, web) | Bilinear, FSR 2, TAA; FSR 1.0 natively | yes (web: with `timestamp-query`) |
| Mobile | Bilinear (FSR 1.0 falls back to it) | yes on native |
| Compatibility | Bilinear | desktop OpenGL yes; WebGL / OpenGL ES no (frame time) |

**Other limits:**
- **FSR 1.0 on the web (WebGPU)** falls back to Bilinear while the controller is on, with a warning.
- **XR viewports**: not supported; the controller stays off there, with a warning.
- **A change reallocates the 3D buffers.** On the web that can cost one longer frame (25-70 ms in our measurements),
  which is why changes are kept rare.
- **Several dynamic viewports** each use their own GPU time. Without GPU time they share one frame time, so they take
  turns: one changes at a time, largest first.
- **Volumetric fog** restarts its temporal smoothing on each change.
- **The editor** never applies the project setting to its own viewports.

## See also

- [Engine Additions](Engine-Additions)
- [Notable Fixes](Engine-Additions-Notable-Fixes): a 3D scale change keeps auto exposure, FSR 2 and TAA history.
