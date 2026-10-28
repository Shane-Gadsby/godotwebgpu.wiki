Options this fork adds to the Web export preset, and options whose behavior it changes.

## New options

| Option | Type | Default | Effect |
|---|---|---|---|
| `variant/separate_render_thread` | bool | `true` | Renders on a dedicated thread in a thread-enabled export. Shown only when `variant/thread_support` is enabled. See [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web). |
| `vram_texture_compression/separate_packs` | bool | `true` | Exports each VRAM compression family in its own pack, and the page downloads only the one the device can sample. Shown only when both `for_desktop` and `for_mobile` are enabled. See [Texture packs](#texture-packs). |
| `html/fullscreen_on_first_tap` | bool | `true` | On phones and tablets, the first tap on the canvas puts the page in fullscreen. See [Orientation and fullscreen](#orientation-and-fullscreen). |
| `rendering/occlusion_culling` | bool | `true` | Uses occlusion culling as the project sets it. Off turns `rendering/occlusion_culling/use_occlusion_culling` off for this export, saving its CPU cost in scenes where little is hidden; a script that sets `Viewport.use_occlusion_culling` itself still enables it. The web templates include the raycast module (Embree) either way, unlike stock Godot's, so the download does not change. |
| `html/orientation` | Enum | Project Setting | The screen orientation on phones and tablets. See [Orientation and fullscreen](#orientation-and-fullscreen). |
| `loading_screen/<stage>/text` | String | per stage | The text the loading screen shows for a stage. See [Loading screen](#loading-screen). |
| `loading_screen/<stage>/show_text` | bool | `true` | Whether the stage's text is shown. |
| `loading_screen/<stage>/show_spinner` | bool | per stage | Whether the spinner is shown during the stage. |
| `loading_screen/progress_bar/enabled` | bool | `true` | Whether the loading screen shows its progress bar. See [Loading screen](#loading-screen). |
| `loading_screen/progress_bar/border_color` | Color | `#b2b2b2` | The bar's border. Shown only with `loading_screen/progress_bar/enabled`. |
| `loading_screen/progress_bar/background_color` | Color | `#efefef` | The bar's unfilled part. Shown only with `loading_screen/progress_bar/enabled`. |
| `loading_screen/progress_bar/fill_color` | Color | `#0075ff` | The bar's filled part. Shown only with `loading_screen/progress_bar/enabled`. |
| `shader_baker/enabled` | bool | `true` | Bakes WebGPU shaders to WGSL at export time. See [Shader Baking for the Web](Engine-Additions-Shader-Baking). |
| `shader_baker/separate_pack` | bool | `true` | Ships the baked shaders in `<name>.shaders.pck`. Shown only with `shader_baker/enabled`. |
| `shader_baker/variant_pruning` | Enum: Disabled, Automatic | Automatic | Leaves out shader groups the export cannot use, and defers rarely used ones to `<name>.shaders_extra.bin`. Shown only with `shader_baker/enabled`. |

`shader_baker/enabled` exists upstream on desktop and mobile presets with a default of `false`. The Web preset did not have it upstream; here it defaults to `true`. A preset saved before the option existed keeps the value it stored.

## Orientation and fullscreen

`html/orientation` takes **Project Setting**, **Landscape**, **Portrait**, **Reverse Landscape**, **Reverse Portrait**, **Sensor Landscape**, **Sensor Portrait** or **Sensor**. **Project Setting** follows `display/window/handheld/orientation`. Any other value is written into the exported project as `display/window/handheld/orientation`, so it also applies with a custom HTML shell. The progressive web app manifest uses the same orientation.

Browsers lock the screen orientation only while the page is fullscreen or runs as an installed progressive web app. The engine requests the lock at startup and again every time the page enters fullscreen, whether from `html/fullscreen_on_first_tap` or from `DisplayServer.window_set_mode()` called in an input event. Desktop browsers do not lock the orientation and report `DisplayServer.FEATURE_ORIENTATION` as unsupported.

With `html/fullscreen_on_first_tap`, the canvas enters fullscreen on the first tap on devices whose primary pointer is a touchscreen. If the player leaves fullscreen, the page does not enter it again. Desktops, including laptops with touchscreens, are not affected. Custom shells can turn this on through the `fullscreenOnFirstTap` engine configuration key, which defaults to `false`.

> **Note:** A project that never set `display/window/handheld/orientation` has its default, Landscape. On a phone, such an export locks to landscape when it enters fullscreen, and an installed progressive web app's manifest says `landscape-primary`. This matches native Android. Choose **Sensor** to allow free rotation.

> **Note:** A feature-tag override such as `display/window/handheld/orientation.web_android` takes precedence over `html/orientation` at run time.

`progressive_web_app/orientation` is hidden. A preset that set it to Landscape or Portrait and leaves `html/orientation` at **Project Setting** still exports that orientation.

## Loading screen

The default HTML shell shows a stage name under the boot splash while the page downloads and the engine starts. Each stage has three options under **Loading Screen** in the preset: `text`, `show_text` and `show_spinner`. A hidden text keeps its line, so the progress bar does not move between stages.

| Stage | Default text | Spinner by default |
|---|---|---|
| `initializing_webgpu` | Initializing WebGPU... | No |
| `downloading` | Downloading... | No |
| `starting_engine` | Starting engine... | Yes |
| `initializing_engine` | Initializing engine... | Yes |
| `loading_extensions` | Loading extensions... | Yes |
| `starting_display` | Starting display... | Yes |
| `starting_renderer` | Starting renderer... | Yes |
| `starting_audio` | Starting audio... | Yes |
| `loading_translations` | Loading translations... | Yes |
| `loading_fonts` | Loading fonts... | Yes |
| `registering_types` | Registering types... | Yes |
| `finalizing_setup` | Finalizing setup... | Yes |
| `loading_autoloads` | Loading autoloads... | Yes |
| `loading_main_scene` | Loading main scene... | Yes |
| `rendering_first_frame` | Rendering first frame... | Yes |
| `compiling_shaders` | Compiling shaders... | Yes |

The `downloading` stage has the download percentage appended. `compiling_shaders` is shown when the browser compiles a shader that was not baked at export time, with the number compiled so far appended.

### Progress bar

The progress bar under the stage text has its own options under **Loading Screen > Progress Bar**:

| Option | Default | Effect |
|---|---|---|
| `enabled` | `true` | Shows the bar. When off, the bar is left out and the rest of the loading screen closes up around it. |
| `border_color` | `#b2b2b2` | The bar's 1-pixel border. |
| `background_color` | `#efefef` | The bar's unfilled part. |
| `fill_color` | `#0075ff` | The bar's filled part. |

The three colors are shown in the export dialog only while `enabled` is ticked. Their defaults are the colors Chrome draws a plain progress bar with. While all three stay at their defaults, the bar is not styled at all, so each browser keeps its own look, and exports made before these options existed look the same. Change any of the three and the bar is drawn with all three in every browser: rounded, 1 rem high, with a sweeping block of the fill color while the download size is not yet known. A color with transparency is passed on with its alpha.

### Custom shells

A custom shell receives the stage settings as the `$GODOT_LOADING_SCREEN` placeholder, a JSON object keyed by stage name, with `text`, `showText` and `showSpinner` for each stage.

The progress bar settings come in a placeholder of their own, `$GODOT_PROGRESS_BAR`, a JSON object:

| Key | Value |
|---|---|
| `enabled` | `true` or `false` |
| `borderColor`, `backgroundColor`, `fillColor` | CSS hex colors, `#rrggbb`, or `#rrggbbaa` when the color has transparency |
| `customColors` | `true` when any of the three colors differs from its default |

For example: `{"enabled":true,"borderColor":"#b2b2b2","backgroundColor":"#efefef","fillColor":"#0075ff","customColors":false}`. A custom shell that does not use either placeholder keeps working.

## Texture packs

When both `vram_texture_compression/for_desktop` and `for_mobile` are enabled, upstream Godot puts both families in the main pack and every player downloads both. With `vram_texture_compression/separate_packs`, the export writes:

| File | Contents |
|---|---|
| `<name>.textures_bc.pck` | S3TC and BPTC textures |
| `<name>.textures_etc2_astc.pck` | ETC2 and ASTC textures |

The page picks one from the device's supported texture formats, preferring BC as the engine does, and the engine mounts it next to the main pack. A device that supports neither family gets the BC pack, and the engine decompresses it. The option has no effect on an encrypted pack.

## Export warnings

The Web exporter reports these in addition to upstream's:

- The project uses Forward+ or Mobile: WebGPU rendering is experimental, so check that the target browsers support WebGPU.
- `shader_baker/enabled` is off: players compile shaders at load time.
- The editor is not running a RenderingDevice-based renderer (Forward+ or Mobile): baking would produce no shaders. Restart the editor with `--rendering-driver vulkan` or switch the renderer.
- The export template predates separate shader packs: the baked shaders will not be loaded at runtime. Rebuild the templates.
- An audio bus has effects while `audio/general/default_playback_type.web` is Sample: see [Web Audio](Engine-Additions-Web-Audio).

## Related project settings

| Setting | Default | Effect |
|---|---|---|
| `rendering/renderer/rendering_method.web` | The project's `rendering/renderer/rendering_method` | Forward+ and Mobile export for WebGPU, Compatibility for WebGL. Upstream defaults this override to `gl_compatibility`. |
| `display/window/energy_saving/keep_screen_on` | `true` | Now honored on the web through the Screen Wake Lock API. See [Web Platform Behavior](Engine-Additions-Web-Platform). |

## See also

- [Shader Baking for the Web](Engine-Additions-Shader-Baking)
- [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web)
- [Web Platform Behavior](Engine-Additions-Web-Platform)
- [Engine Additions](Engine-Additions)
