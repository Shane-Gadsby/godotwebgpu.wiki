User-visible bugs this fork fixes, outside the WebGPU renderer itself.

## Web exports

| Area | Fix |
|---|---|
| `PrimitiveMesh.surface_get_arrays()` | Returned arrays with every vertex at the origin on WebGPU, because it read the mesh back from the GPU and web readbacks are asynchronous. The arrays are now generated on the CPU, on every platform. Affects `BoxMesh`, `SphereMesh`, `CapsuleMesh` and the other primitive meshes. |
| `GradientTexture1D.get_image()`, `GradientTexture2D.get_image()` | Returned an empty image on WebGPU. The image is now generated from the gradient. |
| `CompressedTexture2D.get_image()` | Returned an empty image on WebGPU. The image is now loaded from the imported file. |
| Mouse capture | No longer logs an unhandled promise rejection when the browser refuses pointer lock. |
| Warnings | Engine warnings appeared as errors in the browser console. See [Web Platform Behavior](Engine-Additions-Web-Platform). |
| Sample audio playback | Many differences from native playback. See [Web Audio](Engine-Additions-Web-Audio). |
| Progressive web app manifest | The `display` value could be read out of range. |
| `AudioServer.set_bus_layout()` | With sample playback, read freed bus data while rebuilding the buses, and resolved sends to later buses as invalid. |
| `AudioStreamPolyphonic` | Sample streams ignored `pitch_scale`, and `is_stream_playing()` stayed `true` after a sample stream ended on its own. |

## All platforms

| Area | Fix |
|---|---|
| Audio at exit | Sounds still playing or fading out when the game quit leaked their playback and stream ("ObjectDB instances were leaked at exit"). |
| Audio stream setters | Several `AudioStreamWAV`, `AudioStreamOggVorbis` and `AudioStreamMP3` setters did not emit `changed`. |
| Headless export | `--headless --export-release` could crash while the editor shut down after the export. |
| Web export with FSR 2 | While a web export baked its shaders, the editor's own viewport rendered with the web target's GPU capabilities. With FSR 2 on, the export log filled with `Mismatch uniform type ... Expected 'Image', supplied: 'StorageBuffer'` errors from the editor, and the baked export lacked seven of FSR 2's shaders, which it then compiled while loading. The bake's capability answers now apply only to the baker itself. |
| Scene import | A format importer's mesh instance settings (such as visibility ranges) were overwritten by the scene importer's defaults. |
| Depth of field, glow, SSR, auto exposure | One pixel holding NaN or infinity, for example from a custom shader, turned every pixel within the depth of field's blur radius black in the bokeh's shape, lit a glow blob around itself, smeared black across screen-space reflections, or blanked the whole frame through auto exposure. These effects now treat a non-finite color as black, so the fault stays one pixel. Frames without such a pixel are unchanged. |
| MetaHuman strands | Eyelash strands that taper to zero width wrote NaN into the color buffer at some camera positions, which the depth of field spread into a black hexagon over the face. Reimport `head.dna` to pick up the fix. |
| MetaHuman skin | Skin pores were 2 to 7 times too large, because the pore map was tiled the same on the face and the body. Reimport `head.dna` to pick up the fix. |

## See also

- [Web Platform Behavior](Engine-Additions-Web-Platform)
- [Web Audio](Engine-Additions-Web-Audio)
- [Engine Additions](Engine-Additions)
