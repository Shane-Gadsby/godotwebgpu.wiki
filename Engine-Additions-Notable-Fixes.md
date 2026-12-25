User-visible bugs this fork fixes, outside the WebGPU renderer itself.

## Web exports

| Area | Fix |
|---|---|
| MultiMesh edited after `multimesh_set_buffer()` | Changing one instance of a `MultiMesh` whose data came from `multimesh_set_buffer()` lost its other instances, because the engine read them back from the GPU and a web readback has no data yet. The engine now keeps the last buffer, without copying it unless your array changes. |
| `PrimitiveMesh.surface_get_arrays()` | Returned arrays with every vertex at the origin on WebGPU, because it read the mesh back from the GPU and web readbacks are asynchronous. The arrays are now generated on the CPU, on every platform. Affects `BoxMesh`, `SphereMesh`, `CapsuleMesh` and the other primitive meshes. |
| `GradientTexture1D.get_image()`, `GradientTexture2D.get_image()` | Returned an empty image on WebGPU. The image is now generated from the gradient. |
| `CompressedTexture2D.get_image()` | Returned an empty image on WebGPU. The image is now loaded from the imported file. |
| `DisplayServer.window_set_size()` | Resized only the `<canvas>`, and with threads not even that: the root window never emitted `size_changed`, the viewport and the UI kept the old size, and the WebGPU surface was not reconfigured. It now resizes the game as a browser resize does. |
| Mouse capture | No longer logs an unhandled promise rejection when the browser refuses pointer lock. |
| Warnings | Engine warnings appeared as errors in the browser console. See [Web Platform Behaviour](Engine-Additions-Web-Platform). |
| Sample audio playback | Many differences from native playback. See [Web Audio](Engine-Additions-Web-Audio). |
| Progressive web app manifest | The `display` value could be read out of range. |
| `AudioServer.set_bus_layout()` | With sample playback, read freed bus data while rebuilding the buses, and resolved sends to later buses as invalid. |
| `AudioStreamPolyphonic` | Sample streams ignored `pitch_scale`, and `is_stream_playing()` stayed `true` after a sample stream ended on its own. |
| RGBA4444 and RGB565 image textures | Failed to load on WebGPU, which has no packed 16-bit texture formats ("Format 'B4G4R4A4_Unorm_Pack16' does not support usage as sampling texture"). They are now converted to RGBA8 when loaded. |
| Texture view swizzles | WebGPU texture views cannot reorder or replace colour channels, and the engine dropped such a swizzle silently, so the texture read differently from native. Engine textures that relied on one now have their data converted instead. What still asks for one gets a warning, once per format and swizzle, in the browser console: a `RenderingDevice` texture view created with a swizzle in its `RDTextureView`. Do the swizzle in the shader instead. |
| Opaque viewports on the web | A SubViewport without Transparent BG gives a texture whose alpha is 1 on every platform. Natively a texture view swizzle does that; WebGPU has no swizzle, so on the web the passes that finish an opaque viewport write the alpha themselves: the 3D tonemap pass (Forward+ and Mobile), the viewport's clear, and the 2D canvas when an item drawn into it uses the add, subtract, multiply or disabled blend mode. A viewport whose clear colour or materials lower the alpha now looks the same on the web as natively when its texture is drawn with blending. Transparent viewports are unchanged. |
| `RenderingDevice.texture_get_data_async()`, `buffer_get_data_async()` | On WebGPU the callback could read the staging buffer before the browser had finished mapping it, and then received zeros instead of the data. Downloads now wait until the data is mapped and always deliver the real data, sometimes a frame later than natively. New `Texture2D.get_image_async()`, `get_image_awaitable()` and their `RenderingServer` forms build on them; see [Web Platform Behaviour](Engine-Additions-Web-Platform#reading-pixels-back-from-the-gpu). |
| `Texture2DRD` over R8 / RG8 on the web | Natively a `RenderingDevice` texture in `DATA_FORMAT_R8_UNORM` / `DATA_FORMAT_R8G8_UNORM` wrapped in a `Texture2DRD` (or `TextureLayeredRD`, `Texture3DRD`) shows as greyscale through a view swizzle WebGPU does not have. On the web it is now described as `Image.FORMAT_R8` / `FORMAT_RG8` and drawn that way (red, or red and green), so `get_image()`, `RenderingServer.texture_get_format()` and what is drawn agree. For the same picture everywhere, use an RGBA8 texture or read the channel in the shader. |
| Large GPU readbacks on the web | Large or frequent asynchronous downloads, such as reading a 1920×1080 HDR viewport every frame, could stall the frame, log WebGPU errors ("used in submit while pending map"), stop the main loop, or come back dark, because WebGPU's 16 MB upload staging limit also applied to downloads. Downloads now never wait for room and can use up to the project's staging limit (`rendering/rendering_device/staging_buffer/max_size_mb`, 128 MB by default); the values match native. |
| GPU time on the web | `RenderingServer.viewport_get_measured_render_time_gpu()`, the Visual Profiler's GPU times and `--gpu-profile` read nothing on WebGPU. They now work in browsers with the `timestamp-query` feature (Chrome and Firefox), a few frames late; see [Web Platform Behaviour](Engine-Additions-Web-Platform#gpu-time). |
| A finger's move | A browser fires a `pointermove` for a finger, and the web export passed it on as an `InputEventMouseMotion` beside the `InputEventScreenDrag` (and beside the engine's own emulated motion, with `emulate_mouse_from_touch` on). A finger move now gives the touch events and, with that setting on, the emulated motion only. A real mouse and a pen still give mouse motion. |
| `TileSetAtlasSource` over a texture made at run time | A tile set whose atlas was an `ImageTexture` made in code drew as the magenta placeholder on the web, because its padded copy is built from a read-back and a web read-back has no data yet. The tiles now draw from the texture as it is, without the one-pixel padding (so the protection against seams at tile edges is off for that source). Textures loaded from a file are padded as before. |
| Mouse buttons the browser never releases | Some browsers never send the release of a button (Vivaldi's back and forward buttons and its mouse gestures), so the engine held the button down for good. The next mouse event carries the buttons that are really down, and the engine now lets go of the ones that are not. |
| `RenderingDevice.texture_get_data()` of a compressed or mipmapped texture on the web | A compressed texture could not be read back at all, and the synchronous call returned the first mipmap only. `texture_get_data_async()` lost the thinnest mipmaps of a texture that is not square, on every platform. |
| `Input.set_custom_mouse_cursor()` with an `ImageTexture` | Failed on WebGPU, because the texture's pixels are read back and a web readback has no data yet. The call now waits for the pixels, so the cursor appears a few frames after it. |
| Textures with `texture_filter` Nearest that repeat | Did not repeat on the web: the first tile showed once and its edge pixels streaked across the rest (a seabed of `StandardMaterial3D` with Nearest and a UV scale above 1 showed stripes where native shows checks). The sampler keeps its repeat mode now. |
| `source_color` sampling of a `DrawableTexture2D` | Read the texture as linear on WebGPU, because an sRGB view of a storage texture was made with the linear format, so the colours came out much lighter. This is what washed out `HtmlView3D` panels on the web. |
| Mipmapped `DrawableTexture2D` | Every level past the first stayed empty on WebGPU for an RGBA8 texture, so a panel seen from afar was blank. The mipmap pass now has a variant for RGBA8, RGBA16F and RGBA32F. |

## All platforms

| Area | Fix |
|---|---|
| MP3 length and seeking | `AudioStreamMP3.get_length()` counted the encoder delay and padding that playback skips, so a sound ended and looped early, by 49 ms in the file that showed it. Length and `seek()` now leave them out. |
| Audio at exit | Sounds still playing or fading out when the game quit leaked their playback and stream ("ObjectDB instances were leaked at exit"). |
| Audio stream setters | Several `AudioStreamWAV`, `AudioStreamOggVorbis` and `AudioStreamMP3` setters did not emit `changed`. |
| Replaced files and UIDs | Deleting a file and putting another one at the same path gave it a new UID and default import settings, so `preload("uid://...")` of it failed. The new file now keeps both, also when the swap happens while the editor is closed. A file moved elsewhere takes its UID along. If a UID really changes, the editor asks whether to update the scripts, scenes, resources and project settings that use the old one. |
| Broken scripts in exports | A script that did not parse, or preloaded something missing, exported without a word and failed in the running game. The export now checks every script first and fails with the file and line. Turn off **Script Errors Fail the Export** in the preset's **Scripts** tab to get warnings instead. |
| Saving scripts with an exported game connected | The game tried to reload scripts from source it does not have: "File not found" errors, and every `await` in progress was cancelled. It now says once that it cannot reload, and carries on. |
| `Expression` at the end of the text | The last letter was read twice, so `true and` parsed as if a name followed. It is an error now. |
| Headless export | `--headless --export-release` could crash while the editor shut down after the export. |
| Web export with FSR 2 | While a web export baked its shaders, the editor's own viewport rendered with the web target's GPU capabilities. With FSR 2 on, the export log filled with `Mismatch uniform type ... Expected 'Image', supplied: 'StorageBuffer'` errors from the editor, and the baked export lacked seven of FSR 2's shaders, which it then compiled while loading. The bake's capability answers now apply only to the baker itself. |
| Scene import | A format importer's mesh instance settings (such as visibility ranges) were overwritten by the scene importer's defaults. |
| Depth of field, glow, SSR, auto exposure | One pixel holding NaN or infinity, for example from a custom shader, turned every pixel within the depth of field's blur radius black in the bokeh's shape, lit a glow blob around itself, smeared black across screen-space reflections, or blanked the whole frame through auto exposure. These effects now treat a non-finite colour as black, so the fault stays one pixel. Frames without such a pixel are unchanged. |
| MetaHuman strands | Eyelash strands that taper to zero width wrote NaN into the colour buffer at some camera positions, which the depth of field spread into a black hexagon over the face. Reimport `head.dna` to pick up the fix. |
| MetaHuman skin | Skin pores were 2 to 7 times too large, because the pore map was tiled the same on the face and the body. Reimport `head.dna` to pick up the fix. |
| Mobile depth of field with `CameraAttributesPhysical` | The Mobile renderer never passed the physical camera's focus model to its depth of field, so a physical camera had no depth-of-field blur on Mobile at all. It now blurs as in Forward+ (circle of confusion about 3% wider than Forward+'s on a defocused edge). Mobile scenes using `CameraAttributesPhysical` with a wide aperture now show blur where they showed none. |
| Changing the 3D resolution scale | Changing `Viewport.scaling_3d_scale` while the game runs made auto exposure flash and reset FSR 2's and TAA's history, so the image shimmered for a few frames. Now auto exposure (and auto white balance) continue from their last value, FSR 2 keeps its accumulated history, and TAA's history is resampled to the new size, on every scale change. Volumetric fog's temporal reprojection and SSIL's previous frame still restart, and so does FSR 2 when the output size changes or FSR 2 is turned off. |
| Compressed texture uploads | The staging memory of a compressed texture was reserved as its row of blocks times its height in pixels, 2 to 4 times too much. |
| First mouse press on X11 without a window manager | The first press was dropped when no window manager was running, as in a bare X server or a test display. |
| `Geometry2D.is_point_in_polygon()` | A test line that passed exactly through a corner of the polygon counted that corner twice or not at all, which in official Godot can flip the answer for points far from any edge in a polygon with many corners. `CollisionPolygon2D`, `Polygon2D` and `NavigationPolygon` get the fix too. A point on an edge still counts as inside. |
| Big text drawn from MSDF glyphs | A glyph with a very sharp tip (a cubic whose first handle has zero length, as in some CFF fonts) showed isolated specks outside the shape, and a streak or grey dots along the extension of the tip's edge. The sign of each pixel's distance now comes from the shape's scanline fill, and the streaks are removed. Affects `Label` with an MSDF import as much as the HTML and CSS UI. Glyphs of fonts without the defect are unchanged. |
| `LottieTexture` with a malformed file | A font or text document with no name crashed the loader, and a garbled easing key, a glyph with no character code, a cut mask path and bad font data leaked memory. A precomp layer that holds shapes read past the end of a shape. The loader skips or frees these now. |

## WebRTC

Found by comparing web and native WebRTC peers running the same scenes. Web and native now behave the same, except that the browser caps a data channel's send queue at about 16 MiB.

| Area | Fix |
|---|---|
| `WebRTCMultiplayerPeer` unreliable modes, all platforms | `TRANSFER_MODE_UNRELIABLE` and `TRANSFER_MODE_UNRELIABLE_ORDERED` behaved as reliable on every platform: the packet lifetime was passed to the channel under a misspelled option name, which was ignored. Also an upstream bug. |
| `WebRTCMultiplayerPeer.add_peer()` | The default `unreliable_lifetime` is 50 ms instead of 1 ms. With the lifetime now taking effect, 1 ms left no time to retransmit a lost packet, and on a lossy connection (wifi, mobile) web peers delivered 13 to 25% of unreliable packets where native peers delivered about 95%. Pass `1` explicitly to keep the old value. |
| `get_max_packet_size()` of a web data channel | Returned 1200 instead of native's 16384. A failed send now makes `put_packet()` return `FAILED`. |
| Closing a data channel (web) | Packets that had already arrived were discarded when the remote side closed the channel. They can now still be read, as natively. |
| Bursts of packets (web) | A burst larger than the receive buffer lost packets; the buffer now grows. |
| Unset channel options (web) | `get_max_packet_life_time()` and `get_max_retransmits()` returned 0 instead of -1 for an option the channel never set, `get_id()` returned 0 instead of 65535 before the channel opened, and `is_negotiated()` could be wrong. |

## Compatibility renderer

| Area | Fix |
|---|---|
| Texture filter in canvas shaders | A shader that reads the node's own texture through a second uniform with another filter drew `TEXTURE` with that filter from the second batch of one texture on. `TEXTURE` now keeps the node's filter in every batch. |

## See also

- [Web Platform Behaviour](Engine-Additions-Web-Platform)
- [Web Audio](Engine-Additions-Web-Audio)
- [Engine Additions](Engine-Additions)
