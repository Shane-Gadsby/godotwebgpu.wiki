GTAO (Ground Truth Ambient Occlusion) is a second algorithm for the screen-space ambient occlusion you already turn on with `Environment.ssao_enabled`.

## Overview

GTAO follows the scene's geometry more closely than Godot's default ASSAO: creases, contact shadows under objects and the darkening where a wall meets the floor come out closer to a ray traced result, and open flat surfaces stay clean. It is the method of Jimenez et al., "Practical Realtime Strategies for Accurate Indirect Occlusion" (2016), ported from Intel's XeGTAO.

GTAO works in Forward+, natively and on the web (WebGPU). It is off by default (the method stays ASSAO), and existing projects render exactly as before.

## Turning it on

**Project Settings > Rendering > Environment > SSAO > Method** (`rendering/environment/ssao/method`): `ASSAO` (`0`, the default) or `GTAO` (`1`). The setting applies to the whole project: every `Environment` with SSAO enabled then uses GTAO.

Nothing else changes: the scene reads the same ambient occlusion texture, so the light affect and AO channel settings, and the SSAO debug draw (**Display Advanced > SSAO** in the viewport menu), work as before.

From code, the same switch is `RenderingServer.environment_set_ssao_method()`:

```gdscript
RenderingServer.environment_set_ssao_method(RenderingServer.ENV_SSAO_METHOD_GTAO)

var env := Environment.new()
env.ssao_enabled = true
env.ssao_radius = 1.0  # Meters.
$WorldEnvironment.environment = env
```

## Settings

GTAO reads the SSAO settings you already have:

| Setting | With GTAO |
|---|---|
| `Environment.ssao_radius` | The world-space distance occluders count from, as with ASSAO. |
| `Environment.ssao_intensity` | Scales the occlusion relative to the default `2.0`, which gives GTAO's reference result. |
| `Environment.ssao_power` | Scales GTAO's contrast curve relative to the default `1.5`, which gives the reference result. |
| `Environment.ssao_sharpness` | How strongly the denoiser keeps occlusion from bleeding across depth edges. |
| `Environment.ssao_detail`, `ssao_horizon` | ASSAO only; ignored. |
| `Environment.ssao_light_affect`, `ssao_ao_channel_affect` | Unchanged: they act where the scene uses the AO. |
| `rendering/environment/ssao/quality` | Directions (slices) and steps per direction: Very Low 2×2, Low 3×2, Medium 3×3, High 9×3, Ultra 9 to 18 × 4 following `ssao/adaptive_target`. |
| `rendering/environment/ssao/half_size` | Computes GTAO at half resolution in each dimension (ASSAO's half size is a quarter), then upsamples it with depth awareness. |
| `rendering/environment/ssao/blur_passes` | Number of denoise passes (edge-aware 3×3); `0` disables denoising. |
| `rendering/environment/ssao/fadeout_from`, `fadeout_to` | Fade the occlusion out with distance, as for ASSAO. |

So a project that only switches the method keeps its look settings and gets the reference result at the default intensity and power.

## Quality and cost

Against a ray traced reference (cosine-weighted visibility within the AO radius), GTAO at Medium is about 25% closer per pixel than ASSAO at any quality. Where geometry meets (creases, contact), ASSAO under-darkens by about 0.15 and GTAO Medium by about 0.05.

Cost of the AO passes at 1920×1080 on an RTX 4080 SUPER (desktop Vulkan):

| Quality | Half size | Full size |
|---|---|---|
| Medium | about 0.3 ms (the same as ASSAO Medium, the default) | about 0.5 ms |
| High | about 0.55 ms | about 2 ms |

Medium at half size is the recommended setting. Very Low and Low use fewer directions per pixel and are visibly noisy without TAA. With TAA (or FSR 2) on, GTAO changes its noise pattern every frame so TAA averages it out; without TAA the pattern stays fixed, so a still image does not shimmer.

## Renderer support

| | Forward+ | Mobile | Compatibility | Web (WebGPU) |
|---|---|---|---|---|
| GTAO | yes | no (no SSAO) | no (always its own SSAO) | yes |

## Limitations

- Screen space: like any screen-space AO, it cannot see geometry hidden behind other objects or outside the screen, so occlusion fades near the screen edges and behind silhouettes.
- No multi-bounce (coloured) term and no bent normals: GTAO writes the same single-channel AO texture as ASSAO.

## See also

- [Engine Additions](Engine-Additions)
- [Environment and post-processing](https://docs.godotengine.org/en/stable/tutorials/3d/environment_and_post_processing.html#screen-space-ambient-occlusion-ssao) in the Godot documentation
