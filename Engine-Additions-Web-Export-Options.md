Options this fork adds to the Web export preset, and options whose behaviour it changes.

The start screen and fullscreen from the embedding page are off by default; an export that leaves them off loads and behaves as before.

## New options

| Option | Type | Default | Effect |
|---|---|---|---|
| `variant/separate_render_thread` | bool | `false` | Renders on a dedicated thread in a thread-enabled export. Shown only when `variant/thread_support` is enabled. See [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web). |
| `vram_texture_compression/separate_packs` | bool | `true` | Exports each VRAM compression family in its own pack, and the page downloads only the one the device can sample. Shown only when both `for_desktop` and `for_mobile` are enabled. See [Texture packs](#texture-packs). |
| `html/fullscreen_on_first_tap` | bool | `true` | On phones and tablets, the first tap on the canvas puts the page in fullscreen. See [Orientation and fullscreen](#orientation-and-fullscreen). |
| `rendering/occlusion_culling` | bool | `true` | Uses occlusion culling as the project sets it. Off turns `rendering/occlusion_culling/use_occlusion_culling` off for this export, saving its CPU cost in scenes where little is hidden; a script that sets `Viewport.use_occlusion_culling` itself still enables it. The web templates include the raycast module (Embree) either way, unlike stock Godot's, so the download does not change. |
| `html/orientation` | Enum | Project Setting | The screen orientation on phones and tablets. See [Orientation and fullscreen](#orientation-and-fullscreen). |
| `html/start_button/enabled` | bool | `false` | Opens the page on a start screen; the engine does not start until the player presses Start. See [Start screen](#start-screen). |
| `html/start_button/text` | String | `Start` | The button's text. Shown only with `html/start_button/enabled`, as are all the start button options below. |
| `html/start_button/background_color` | Color | `#3a3a3a` | The button's background. |
| `html/start_button/text_color` | Color | `#ffffff` | The button's text, and its keyboard focus ring. |
| `html/start_button/custom_state_colors` | bool | `false` | Uses `hover_color` and `pressed_color` instead of darker shades of the background. |
| `html/start_button/hover_color` | Color | `#313131` | The background while the pointer is over the button. Shown only with `custom_state_colors`. |
| `html/start_button/pressed_color` | Color | `#292929` | The background while the button is pressed. Shown only with `custom_state_colors`. |
| `html/start_button/border_color` | Color | `#ffffff` | The button's border. |
| `html/start_button/border_width` | int | `0` | The border's width in CSS pixels; `0` draws none. |
| `html/start_button/border_radius` | int | `8` | The corners' radius in CSS pixels. |
| `html/start_button/font_family` | String | `'Noto Sans', 'Droid Sans', Arial, sans-serif` | A CSS `font-family` list. |
| `html/start_button/font_size` | int | `24` | The text size in CSS pixels. |
| `html/start_button/padding` | Vector2i | `(48, 12)` | Space around the text in CSS pixels: `x` left and right, `y` above and below. |
| `html/start_button/preload` | bool | `true` | Downloads the game while the start screen waits, so after the press only the engine's own startup is left. See [Downloading behind the start screen](#downloading-behind-the-start-screen). |
| `html/start_button/preload_progress` | bool | `true` | Shows that download's progress under the button: "Downloading 48%", then "Ready". Shown only with `html/start_button/preload`. See [The download line's text](#the-download-lines-text). |
| `html/start_button/preload_text/downloading` | bool | `true` | Shows `downloading_text` before the download's size is known. Shown only with `preload_progress`, as are all the `preload_text` options. |
| `html/start_button/preload_text/downloading_text` | String | `Downloading...` | That message. Shown only with `preload_text/downloading`. |
| `html/start_button/preload_text/progress` | bool | `true` | Shows `progress_text` while the files download. |
| `html/start_button/preload_text/progress_text` | String | `Downloading {percent}%` | That message; every `{percent}` becomes the percentage. Shown only with `preload_text/progress`. |
| `html/start_button/preload_text/ready` | bool | `true` | Shows `ready_text` once the game has downloaded. |
| `html/start_button/preload_text/ready_text` | String | `Ready` | That message. Shown only with `preload_text/ready`. |
| `html/start_button/preload_text/color` | Color | `#c4c4c4` | The line's text colour, drawn at full opacity, so it shows exactly as picked. |
| `html/start_button/preload_text/font_family` | String | `'Noto Sans', 'Droid Sans', Arial, sans-serif` | The line's CSS `font-family` list. |
| `html/start_button/preload_text/font_size` | float | `14.4` | The line's font size, in CSS pixels. |
| `html/embed_fullscreen/enabled` | bool | `false` | Lets a page that embeds the game in an iframe, also on another site, put it in fullscreen with its own button. The game sees a normal `WINDOW_MODE_FULLSCREEN` at full resolution. See [Fullscreen from the embedding page](#fullscreen-from-the-embedding-page). |
| `html/embed_fullscreen/allowed_origins` | String | `""` | The pages allowed to do that: comma-separated origins such as `https://lms.example.edu, https://site.example.com` (scheme, host and port, no path). Empty accepts any page. Shown only with `html/embed_fullscreen/enabled`. |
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
| `html/canvas_max_pixel_ratio` | float | `-1` | The most canvas pixels for each CSS pixel while the canvas follows the window (Adaptive resize policy, or fullscreen). `-1` is automatic (`2` on WebGL 2, no limit on WebGPU), `0` no limit. `DisplayServer.screen_get_scale()` returns the ratio in use. |
| `html/canvas_max_pixels` | int | `-1` | The most pixels in the canvas, in the same cases. `-1` is automatic (`2073600`, as many as 1920×1080, on WebGL 2; no limit on WebGPU), `0` no limit. A page that uses `Engine` directly has `canvasMaxPixelRatio` and `canvasMaxPixels`, both `0` (no limit) by default. |
| `shader_warmup/compile_shaders_while_loading` | bool | `false` | WebGL 2 exports only (shown when the renderer is WebGL 2 or the fallback). Compiles the shader programs the game uses on the loading screen, before its first frame. See [Compile shaders while loading](#compile-shaders-while-loading). |
| `shader_warmup/record_scenes` | bool | `true` | Records the programs of the project's scenes, materials and environments at export time. Shown only with `shader_warmup/compile_shaders_while_loading`. |
| `shader_warmup/extra_lists` | Array of files | empty | Lists of programs recorded from a played run (`--gl-shader-record`). Shown only with `shader_warmup/compile_shaders_while_loading`. |

`shader_baker/enabled` exists upstream on desktop and mobile presets with a default of `false`. The Web preset did not have it upstream; here it defaults to `true`. A preset saved before the option existed keeps the value it stored.

## Orientation and fullscreen

`html/orientation` takes **Project Setting**, **Landscape**, **Portrait**, **Reverse Landscape**, **Reverse Portrait**, **Sensor Landscape**, **Sensor Portrait** or **Sensor**. **Project Setting** follows `display/window/handheld/orientation`. Any other value is written into the exported project as `display/window/handheld/orientation`, so it also applies with a custom HTML shell. The progressive web app manifest uses the same orientation.

Browsers lock the screen orientation only while the page is fullscreen or runs as an installed progressive web app. The engine requests the lock at startup and again every time the page enters fullscreen, whether from `html/fullscreen_on_first_tap` or from `DisplayServer.window_set_mode()` called in an input event. Desktop browsers do not lock the orientation and report `DisplayServer.FEATURE_ORIENTATION` as unsupported.

With `html/fullscreen_on_first_tap`, the canvas enters fullscreen on the first tap on devices whose primary pointer is a touchscreen. If the player leaves fullscreen, the page does not enter it again. Desktops, including laptops with touchscreens, are not affected. Custom shells can turn this on through the `fullscreenOnFirstTap` engine configuration key, which defaults to `false`.

> **Note:** A project that never set `display/window/handheld/orientation` has its default, Landscape. On a phone, such an export locks to landscape when it enters fullscreen, and an installed progressive web app's manifest says `landscape-primary`. This matches native Android. Choose **Sensor** to allow free rotation.

> **Note:** A feature-tag override such as `display/window/handheld/orientation.web_android` takes precedence over `html/orientation` at run time.

`progressive_web_app/orientation` is hidden. A preset that set it to Landscape or Portrait and leaves `html/orientation` at **Project Setting** still exports that orientation.

## Start screen

With `html/start_button/enabled`, the exported page opens like itch.io's "Run game": the boot splash with a Start button under it. The engine does not start until the player presses it: its WebAssembly is not compiled, and no GPU device or audio context is created, so a page that embeds the game costs a visitor little until they choose to play. Pressing the button runs the usual startup, with the same loading screen, stages and progress bar.

The press is a user gesture inside the page, so the game's audio can start without waiting for another click.

The button is a real HTML button. <kbd>Tab</kbd> reaches it and shows a focus ring in the text colour, and <kbd>Enter</kbd> or <kbd>Space</kbd> presses it. It is not focused when the page loads, because inside an iframe that would scroll the parent page down to the game. A browser that lacks something the export needs, such as WebGPU, shows the error straight away instead of the button.

The pointer turns into a hand over the button. The background turns 15% darker under the pointer and 30% darker while the button is pressed; tick `custom_state_colors` to choose those two colours yourself.

### Downloading behind the start screen

With `html/start_button/preload` (on by default), the page downloads what the game needs while the start screen waits: the engine, the main pack, the baked shader packs and the one texture pack this browser will load. After the press, only the engine's own startup is left. The engine itself still runs only on the press. The texture pack is chosen from the GPU adapter's features, which give the same answer as the device the engine creates later.

A press before the download finishes carries on with it: nothing is downloaded twice, and the loading bar continues from what has already arrived. A file that fails to download is fetched again when the player presses Start. With `preload_progress`, a line under the button says "Downloading 48%", then "Ready". The next section shows how to change those messages or turn them off.

When the browser is in Save-Data mode (the player asked their browser to save data), the download waits for the press, as without the option.

The download has to run in the game's own page. Browsers keep a separate HTTP cache for each site that embeds a page, so a parent page that fetches the same files would not speed up a cross-origin iframe of the game. If you embed the game, leave the downloading to the exported page.

### The download line's text

The line under the button has three messages, each with a switch and a text under **Html > Start Button > Preload Text** in the export dialog (shown while `preload_progress` is on):

| State | Switch | Text option | Default |
|---|---|---|---|
| The download has started, but its size is not known yet | `downloading` | `downloading_text` | `Downloading...` |
| The files are downloading | `progress` | `progress_text` | `Downloading {percent}%` |
| Every file has arrived | `ready` | `ready_text` | `Ready` |

In `progress_text`, every `{percent}` is replaced by the whole percentage downloaded so far. The percentage never goes backwards and stays at 99 until the last file has arrived. A text without `{percent}`, such as `Please wait`, is shown as it is. A message that is switched off leaves the line empty in its state. The line keeps its height, so the button does not move. If a file fails to download, the line is emptied, whatever `ready` says, because that file is downloaded again when the player presses Start.

The export writes the size of each file into the page, so the percentage usually appears within a frame and the `downloading` message is rarely seen. A custom shell's config without `fileSizes` has no total and shows the `downloading` message until the game is ready.

`preload_text/color` sets the line's text colour, `preload_text/font_family` its font (a CSS `font-family` list, such as `'Courier New', monospace`; a font the player's browser does not have falls back to the next one in the list) and `preload_text/font_size` its size in CSS pixels. The line keeps its height for its font size, so a bigger size makes the line taller and moves the button up a little to keep both centred. The line is drawn at full opacity, so the colour you pick is the colour on screen, and keeps the default shell's text shadow. The messages are inserted as plain text, so `<b>` shows up as typed and does not make anything bold.

The defaults give the same start screen as before these options existed: the line used to be `#e0e0e0` at 85% opacity, which over the default boot splash background is `#c4c4c4`, the default colour now, in the same 14.4 px (0.9rem) font. Over another boot splash background colour the old line took on 15% of that background, so there the default line differs slightly from the old one (two or three levels per channel on a dark background); pick the colour you want to see. A preset saved before full opacity has `#e0e0e0` stored as its colour and now shows that colour exactly, a little brighter than before; set the colour to `#c4c4c4` to get the old look back.

### Start screen in a custom shell

The settings reach the shell as `startButton` in `$GODOT_CONFIG`, so a custom shell reads them as `GODOT_CONFIG.startButton`:

| Key | Value |
|---|---|
| `enabled` | `true` or `false` |
| `text` | The button's text |
| `backgroundColor`, `hoverColor`, `pressedColor`, `textColor`, `borderColor` | CSS hex colours, `#rrggbb`, or `#rrggbbaa` when the colour has transparency. `hoverColor` and `pressedColor` are already darkened from the background unless the preset sets its own. |
| `borderWidth`, `borderRadius`, `fontSize`, `paddingHorizontal`, `paddingVertical` | Numbers, in CSS pixels |
| `fontFamily` | A CSS `font-family` list |
| `preload` | `true` when the page should download the game while it waits (`false` unless `enabled` is `true`) |
| `preloadProgress` | `true` when the page should show that download's progress (`false` unless `preload` is `true`) |
| `preloadText` | `{ downloading, progress, ready, color, fontFamily, fontSize }`: the line's three messages as the shell should show them (an empty string is a message switched off; `progress` still contains `{percent}`), its CSS hex colour, its CSS `font-family` list and its font size in CSS pixels (a number) |

The engine does not act on these keys itself: a custom shell that ignores them starts the game straight away, as before.

A custom shell starts the download with `engine.prefetch(onProgress)`, which fetches the files `engine.startGame()` will need and nothing else: no WebAssembly compile, no GPU device. `onProgress(loaded, total)` reports bytes, as `EngineConfig.onProgress` does (a total of 0 means unknown). The returned promise resolves once every download has finished, to `true` when they all arrived or `false` when one failed (that file is then fetched again by `startGame()`); it never rejects. A later `startGame()`, on the same `Engine` or a new one, reuses every download, finished or still under way. `Engine.pickTexturePack(texturePacks, adapterOrDevice)` returns the texture pack the engine will load, if a shell needs to know it.

```js
const engine = new Engine(GODOT_CONFIG);
const status = document.getElementById('status');
const startButton = document.getElementById('start');
const text = GODOT_CONFIG.startButton.preloadText;
status.style.color = text.color;
status.style.fontFamily = text.fontFamily;
status.style.fontSize = `${text.fontSize}px`;
engine.prefetch((loaded, total) => {
	status.textContent = total ? text.progress.split('{percent}').join(Math.floor(100 * loaded / total)) : text.downloading;
}).then((complete) => { status.textContent = complete ? text.ready : ''; });
startButton.addEventListener('click', () => engine.startGame());
```

## Fullscreen from the embedding page

A game is often embedded in a page on another site: a course platform, a portfolio, a game portal. That page usually wants its own Fullscreen button, but the browser does not let it put the game's canvas in fullscreen, because a click in the page does not count as a click inside an iframe from another site. The page can put the whole iframe in fullscreen, but without help the game does not know: it stays at its windowed size, scaled up and blurry, and `DisplayServer.window_get_mode()` still says windowed.

With `html/embed_fullscreen/enabled`, the game and the page talk through `postMessage`:

| Direction | Message | Meaning |
|---|---|---|
| page → game | `{type: 'godot:fullscreen', on: true \| false}` | The iframe entered or left fullscreen. Send it on every `fullscreenchange`, and in answer to `godot:ready`. |
| game → page | `{type: 'godot:ready'}` | The engine is running and listening. A fullscreen that started on the start screen or while loading is picked up through the answer. |
| game → page | `{type: 'godot:exit-fullscreen'}` | The game called `DisplayServer.window_set_mode(WINDOW_MODE_WINDOWED)` while the page holds the fullscreen. Only the page can leave it; the game's mode changes once the page reports that it left. |
| game → page | `{type: 'godot:request-fullscreen'}` | The game called `window_set_mode(WINDOW_MODE_FULLSCREEN)`. The page puts the iframe in fullscreen, so its own button stays in step. If the page does not answer within a second, the game puts its canvas in fullscreen itself, as without the option. |

While the page holds the fullscreen, the game behaves exactly as in its own fullscreen: `window_get_mode()` returns `WINDOW_MODE_FULLSCREEN`, the canvas is drawn at the screen's full resolution, and the root window emits `size_changed`, so the UI lays out at the new size. When the page leaves fullscreen (its button, or Esc), the game goes back to its windowed size. The game's own fullscreen keeps working.

The game only listens to its parent window, and only to the origins in `html/embed_fullscreen/allowed_origins` when that is set. Without the option, nothing changes and no message listener is added. A custom shell needs nothing for it: the engine reads the settings itself, from `embedFullscreen` (`{enabled, allowedOrigins}`) in `$GODOT_CONFIG`.

The embedding page, with `GAME-HOST` replaced by where the game is hosted:

```html
<iframe id="game" src="https://GAME-HOST/index.html" allow="fullscreen"></iframe>
<button id="game-fullscreen">Fullscreen</button>
<script>
const GAME_ORIGIN = 'https://GAME-HOST';
const frame = document.getElementById('game');
document.getElementById('game-fullscreen').addEventListener('click', () => {
	document.fullscreenElement ? document.exitFullscreen() : frame.requestFullscreen().catch(() => {});
});
function sendState() {
	frame.contentWindow.postMessage({ type: 'godot:fullscreen', on: document.fullscreenElement === frame }, GAME_ORIGIN);
}
document.addEventListener('fullscreenchange', sendState);
window.addEventListener('message', (event) => {
	if (event.source !== frame.contentWindow || !event.data) return;
	if (event.data.type === 'godot:ready') sendState();
	else if (event.data.type === 'godot:exit-fullscreen' && document.fullscreenElement) document.exitFullscreen();
	else if (event.data.type === 'godot:request-fullscreen' && !document.fullscreenElement) frame.requestFullscreen().catch(() => {});
});
</script>
```

The `allow="fullscreen"` on the iframe is needed for both the page's fullscreen and the game's own.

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

The three colours are shown in the export dialog only while `enabled` is ticked. Their defaults are the colours Chrome draws a plain progress bar with. While all three stay at their defaults, the bar is not styled at all, so each browser keeps its own look, and exports made before these options existed look the same. Change any of the three and the bar is drawn with all three in every browser: rounded, 1 rem high, with a sweeping block of the fill colour while the download size is not yet known. A colour with transparency is passed on with its alpha.

### Custom shells

A custom shell receives the stage settings as the `$GODOT_LOADING_SCREEN` placeholder, a JSON object keyed by stage name, with `text`, `showText` and `showSpinner` for each stage.

The progress bar settings come in a placeholder of their own, `$GODOT_PROGRESS_BAR`, a JSON object:

| Key | Value |
|---|---|
| `enabled` | `true` or `false` |
| `borderColor`, `backgroundColor`, `fillColor` | CSS hex colours, `#rrggbb`, or `#rrggbbaa` when the colour has transparency |
| `customColors` | `true` when any of the three colours differs from its default |

For example: `{"enabled":true,"borderColor":"#b2b2b2","backgroundColor":"#efefef","fillColor":"#0075ff","customColors":false}`. A custom shell that does not use either placeholder keeps working.

## Texture packs

When both `vram_texture_compression/for_desktop` and `for_mobile` are enabled, upstream Godot puts both families in the main pack and every player downloads both. With `vram_texture_compression/separate_packs`, the export writes:

| File | Contents |
|---|---|
| `<name>.textures_bc.pck` | S3TC and BPTC textures |
| `<name>.textures_etc2_astc.pck` | ETC2 and ASTC textures |

The page picks one from the device's supported texture formats, preferring BC as the engine does, and the engine mounts it next to the main pack. A device that supports neither family gets the BC pack, and the engine decompresses it. The option has no effect on an encrypted pack.

## Compile shaders while loading

WebGL cannot take precompiled shaders, so [shader baking](Engine-Additions-Shader-Baking) does nothing for a WebGL 2 export, and the browser compiles each shader program the first time something is drawn with it. That shows as a stall of tens of milliseconds, sometimes hundreds, in the first frames of a scene and again when a new effect appears. `shader_warmup/compile_shaders_while_loading` moves the stalls to the loading screen. It is off by default, because loading takes longer and every compiled program stays in the GPU's memory.

The export writes a list of the programs the game uses into the pack (`res://.godot/gl_shader_warmup.bin`). Before its first frame the game compiles them a few at a time, with the loading screen showing "Compiling shaders... (12/139)". Browsers with `KHR_parallel_shader_compile` (Chrome and Firefox) compile on their own threads, so the page stays responsive. A program the list lacks compiles when it is first used, as it does without the option, so a list that misses something costs nothing but that stall. Nothing is compiled twice: a shader the game loads later takes over the program that was compiled for it.

The list comes from two places:

- `shader_warmup/record_scenes`: the editor starts itself once more during the export, with the Compatibility renderer and a small window of its own, and plays every scene, material and environment for a few frames. Scripts are removed and autoloads left out, so none of the game's code runs, and nodes a scene hides are shown, because a game usually reveals them later. It needs a display and OpenGL; without them the export warns and uses only the extra lists.
- `shader_warmup/extra_lists`: for what only code makes appear, such as an environment a script changes. Run the game with `godot --path my_game --rendering-method gl_compatibility --gl-shader-record my_game.glshaders`, play through it, quit, and add the file. The export joins it with the scene recording.

The command line also has `--gl-shader-warmup <file>`, which compiles a list at startup in a native Compatibility run (to check a list), and the export warns when a list holds more than 1500 programs.

Measured on a fixture of 20 effects that appear one after another (Chrome 159, RTX 4080, WebGL 2 through ANGLE on Vulkan):

| Chrome, RTX 4080 | Option off | On, scenes recorded | On, plus a played run's list |
|---|---|---|---|
| Programs compiled before the first frame | 0 | 139 | 139 |
| Time to the first frame (median of 5) | 1.1 s | 3.7 s | 6.6 s |
| Stalls over 30 ms in the 20 stages | 18 | 4 | 3 |
| Time lost to those stalls | 2.2 s | 0.6 s | 0.14 s |
| Worst stall | 605 ms | 420 ms | 82 ms |
| Steady frame time (vsync) | 17.1 ms | 17.1 ms | 17.1 ms |

On the same fixture in Firefox (WebGL 2 on Mesa's software renderer, since Xvfb gives Firefox no GPU), the first frame takes 0.8 s with the option off, 2.0 s with the scenes recorded and 2.9 s with the played run's list added, and the stalls fall from 17 to 2 and then 3. The scenes-only run keeps one long stall, the environment change that only a script makes; the played run's list is what removes it. Memory in the browser's processes did not change measurably (about 2.8 GB across the renderer and GPU processes in Chrome either way). Phones have not been measured yet.

The compiling is serial inside Chrome (about 35 to 40 ms a program however many are in flight), so the loading time follows the number of programs. The steady frame time did not change. A small stall can remain on an effect's very first draw, which is the graphics driver's own pipeline state and not the compile.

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
| `display/window/energy_saving/keep_screen_on` | `true` | Now honoured on the web through the Screen Wake Lock API. See [Web Platform Behaviour](Engine-Additions-Web-Platform). |

## See also

- [Shader Baking for the Web](Engine-Additions-Shader-Baking)
- [Threaded Rendering on the Web](Engine-Additions-Threaded-Rendering-on-the-Web)
- [Web Platform Behaviour](Engine-Additions-Web-Platform)
- [Engine Additions](Engine-Additions)
