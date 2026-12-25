The scripts and toolchain changes used to build this fork's editor and export templates.

## Build scripts

| Script | Platform | Builds |
|---|---|---|
| `build-linux.sh` | Linux | The editor, then the web templates without threads or GDExtension support (debug and release), then the Linux export templates and the other six web template variants (with and without threads, with and without GDExtension support). Installs prerequisites first. |
| `build-macos.sh` | macOS | The editor, the web templates without threads or GDExtension support, a universal macOS template, then the web templates with GDExtension support. Installs prerequisites first. Run on a Mac. |
| `build-windows.ps1` | Windows | The editor, the web templates without threads or GDExtension support, the Windows export templates, then the web templates with GDExtension support, all packaged into a `.tpz`. Installs prerequisites first (`-SkipInstall`, `-SkipWeb` and `-Jobs` are available). |
| `build.sh` | Linux | An interactive menu for the editor and templates, including cross-compiled Windows and macOS builds. Its web templates are built without threads, first without GDExtension support and then with it. |

Results go to `builds/<version>/`.

Building the editor and the web templates in one run keeps them from the same build. This matters because the shaders the editor bakes at export time must match the template that loads them (see [Shader Baking for the Web](Engine-Additions-Shader-Baking)).

The web templates most exports use, without thread support or GDExtension support (`web_nothreads_debug.zip` and `web_nothreads_release.zip`), are built right after the editor and installed straight away. The script then prints **Ready to export**, and you can export with them while the remaining templates build. They are installed in `builds/<version>/templates/`; the editor reads templates from its export templates folder (`~/.local/share/godot/export_templates/<version>/` on Linux, `~/Library/Application Support/Godot/export_templates/<version>/` on macOS, `%APPDATA%\Godot\export_templates\<version>\` on Windows), so the script says so when the two differ. Make that folder a link to `builds/<version>/templates/` to export with each new build without copying anything.

### build-linux.sh options

| Option | Effect |
|---|---|
| `--skip-install` | Does not install or update prerequisites. They are also skipped when already up to date. |
| `--skip-web` | Builds the editor and Linux templates only. |
| `--skip-native-templates` | Skips the Linux templates. |
| `--skip-wgsl-cli` | Does not rebuild `bin/wgsl_convert_cli`. `--skip-tint-cli`, its older name, still works. |
| `--no-web-raycast` | Builds the web templates without the raycast module (Embree), as upstream does. Occluders then do not cull in web exports. The module is included by default. |
| `--no-lto` | Builds the release templates (native and web) without link-time optimisation. They are built with it by default (`production=yes`, as upstream's are), which makes the native ones smaller (the Linux template by 15%, a game by about 10 MB of memory) but the web ones about 3% larger with no change in speed, and makes each release template's link take minutes. `build.sh`, `build-macos.sh` and `build-windows.ps1` (`-NoLto`) take the same switch. Debug templates and the editor never use LTO. |
| `--no-gdscript-braces` | Builds a standard editor and templates without braced GDScript support. |
| `--skip-editor-plugins`, `--plugins-only` | Skip, or build only, the braced GDScript editor plugins. |
| `--force-shader-rebake` | Regenerates the engine's built-in precompiled WGSL even if nothing changed. |
| `--no-ccache` | Bypasses ccache for this run. |
| `--linker NAME` | Linker for native builds: `default`, `bfd`, `gold`, `lld` or `mold`. By default mold, else lld, else the system default. |
| `--web-targets`, `--web-threads`, `--web-dlink` | Narrow the web template matrix, for example `--web-targets release --web-threads no --web-dlink no`. The no-threads, no-GDExtension templates are still built first when the filters include them. |
| `--jobs N` | Parallel jobs. Defaults to the number of cores. |

The script prints the time each step took when it finishes. It also prints how long into the run the export-ready templates were installed.

`EDITORS_DIR` and `TPZ_COPY_DIR` set the two folders outside the source tree that `build-linux.sh` also installs the editor and the `.tpz` into; a folder that does not exist is skipped.

### Building without 3D

`disable_3d=yes` (export templates only) builds with the fork's modules. The fork's own 3D nodes are left out of such a build: `WaterSurface3D`, `Swimmer3D`, `Weather3D`, `VehicleSpray3D`, `HtmlView3D` and `HtmlPointer3D` do not exist in it. Their resources (`WeatherPreset`, `SandMaterial3D`) stay.

### ccache

`build-linux.sh` uses ccache by default. `--no-ccache` disables it through `CCACHE_DISABLE=1` while leaving the compiler path unchanged, so switching it off and on again does not cause a full rebuild. Run `ccache -C` to clear the cache.

## WGSL converter

`bin/wgsl_convert_cli` converts SPIR-V to WGSL. It is built separately from the engine with `drivers/webgpu/wgsl_cli/build.sh` (`--clean` for a full rebuild), and the build scripts build it for you. A web build uses it to precompile the engine's built-in shaders, and an editor built with `webgpu=yes` uses it to bake a project's shaders at export, from the editor executable's own folder.

## Emscripten

The web templates are built with Emscripten 6.0.12 (`EMSDK_VERSION` overrides it in `build-linux.sh`). `platform/web/detect.py` refuses a build with both threads and GDExtension support (`threads=yes dlink_enabled=yes`) below that version.

No patch to the Emscripten toolchain is needed on 6.0.12. Up to 6.0.9, an export with both thread support and GDExtension support did not start without one. That patch is retired but kept in `misc/emsdk_patches/`, because nobody knows why 6.0.12 stopped needing it, so a later Emscripten could bring the crash back. The symptom is a worker throwing `Cannot set properties of undefined (setting '<addr>')` and a page that never finishes loading.

The build scripts and the CI workflows still run the patch tool, which does nothing on 6.0.12:

```bash
./misc/emsdk_patches/apply.sh --status   # what this toolchain needs
./misc/emsdk_patches/apply.sh --apply    # applies what is needed; idempotent
./misc/emsdk_patches/apply.sh --revert   # restore the original toolchain
```

To bring the patch back, delete the `fixed_upstream_in` line from its entry in `misc/emsdk_patches/emsdk_patch.py`; the build scripts and CI then apply it again. `emsdk install` overwrites the toolchain, so a patch has to be applied again after every toolchain install, which they do too. Applying or reverting a patch makes the next build relink the templates. `misc/emsdk_patches/README.md` has the details.

After changing the Emscripten version, run `./webgpu_tests/local_ci.sh`. Its WebRTC `threads_dlink` variant is the only test that boots an export with both threads and GDExtension support.

## The HTML UI module in the web template

The web release template compiles the HTML UI module for size (`-Oz`, where the rest of the template uses `-Os`), which takes about 0.9 MB of WebAssembly code out of it and leaves the browser less to compile when a page first shows an `HtmlView`. `html_ui_size_opt=no` turns it off. It changes no other build.

DevTools on a release export are left out of release templates by default, unlike earlier builds of this fork. Build with `html_ui_release_devtools=yes` to include them, which adds about 480 KB of WebAssembly (165 KB zipped). See [Debugging](HTML-CSS-UI-Manual-Debugging#devtools-on-a-device).

## AccessKit

`misc/scripts/install_accesskit.py`, run by every build script unless `--skip-install` is given, downloads AccessKit only when the installed version differs from the pinned one. `--force` reinstalls it.

## See also

- [Shader Baking for the Web](Engine-Additions-Shader-Baking)
- [Engine Additions](Engine-Additions)
