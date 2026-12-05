How Box3D uses threads on desktop and in web exports.

## Desktop and mobile

Box3D can split the step of one physics space across several worker threads. It starts and schedules those threads itself with its internal task scheduler; the module does not route them through Godot's `WorkerThreadPool`.

The number of workers is set by `physics/box3d_physics_3d/simulation/worker_threads`:

| Value | Workers |
|---|---|
| `0` (default) | Half the processor count reported by `OS.get_processor_count()`, clamped to 1-8 |
| 1 or more | That number, clamped to 1-32 |

A count of N means the thread that steps the space plus N - 1 background threads. Each physics space gets its own background threads, created with the space; they show up in debuggers and profilers as `box2d_worker_NN` (the name comes from upstream Box3D). Changing the setting needs a restart. Box3D's results do not depend on the worker count.

Builds without thread support (`threads=no`) always use one worker.

## Separate physics thread

`physics/3d/run_on_separate_thread` works with Box3D as with the other engines: the server is wrapped in `PhysicsServer3DWrapMT`, and the whole physics step runs on a dedicated thread. This is independent of Box3D's own workers. While the space is stepping, `space_get_direct_state()` and the queries refuse to run and print an error, as in the other engines.

## Web exports

In web exports Box3D always runs a single worker, whatever `worker_threads` says. Box3D creates its own worker threads with `pthread_create` when a space is created. In a web export every pthread is a Web Worker taken from a fixed pool, which the main thread can only hand out while it is idle, so a physics step waiting on workers that never started could block forever. With one worker, Box3D starts no threads of its own. Box3D still runs on the separate physics thread if `run_on_separate_thread` is enabled in a thread-enabled export.

When the template is built with WebAssembly SIMD (`wasm_simd=yes`, the default), Box3D is compiled with `-msimd128 -msse2`, which maps its SSE2 code path to WebAssembly SIMD. With `wasm_simd=no` it is compiled with `BOX3D_DISABLE_SIMD`.

**Status:** the module compiles for `wasm32` and is linked into the web export templates. No automated test in this repository runs a 3D physics scene in a browser yet, so web behaviour is unverified beyond the build.

## See also

- [Box3D Physics](Box3D-Physics)
- [Box3D Project Settings](Box3D-Project-Settings)
- [Box3D Internals](Box3D-Internals)
