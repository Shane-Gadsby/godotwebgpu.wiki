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
| Scene import | A format importer's mesh instance settings (such as visibility ranges) were overwritten by the scene importer's defaults. |

## See also

- [Web Platform Behavior](Engine-Additions-Web-Platform)
- [Web Audio](Engine-Additions-Web-Audio)
- [Engine Additions](Engine-Additions)
