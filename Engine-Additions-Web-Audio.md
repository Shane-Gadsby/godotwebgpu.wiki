Web audio playback that behaves like Godot's audio on native platforms.

## Overview

Web exports play sounds with **Sample** playback by default (`audio/general/default_playback_type.web`). The engine decodes each sound once and the browser's Web Audio API plays it, outside `AudioServer`'s mixer. Upstream, this path re-implements the mixer in JavaScript and differs from native playback in many places. This fork brings Sample playback in line with `AudioServer`, so a project sounds the same on the web as natively, within what Web Audio allows.

**Stream** playback (a player's `playback_type` set to Stream) uses `AudioServer`'s own mixer, as every native platform does.

## What now matches native playback

| Area | Behaviour |
|---|---|
| Surround | Each entry of a volume vector goes to the matching output channel. With 5.1 and 7.1 output devices, the audio context uses all of the device's channels. Upstream played only stereo and read the centre and surround channels from the wrong entries. |
| Loop modes | Ping-pong and backward loops of `AudioStreamWAV` play as they do natively. Upstream played them as forward loops. |
| Volume changes | Ramp over one 512-frame mix block, as `AudioServer` does, instead of jumping. This removes clicks on every 3D position update. Stop, pause and removing a bus fade out over one block; resuming fades in. |
| Bus routing | Solo, mute and sends follow `AudioServer`'s rules: several soloed buses, sends to an invalid bus go to Master, and `add_bus()` and `move_bus()` use the same indexing. |
| 3D attenuation filter | `AudioStreamPlayer3D`'s attenuation high-shelf filter applies to sample playback. Web Audio's shelf slope is fixed, so the transition band can differ by up to about 1 dB. |
| Playback position | `get_playback_position()` is computed from the audio clock, without an audio worklet per playing sound. |
| Polyphonic streams | `AudioStreamPolyphonic` sample streams honour `pitch_scale`, and `is_stream_playing()` becomes `false` when a sample stream ends on its own. |
| Ogg Vorbis and MP3 loop end | `loop_end` and leaving the loop with the player's `parameters/looping` work as they do natively, exact to the sample: intro, loop and ending in one file. Upstream has neither. |
| Changing a stream | Changing an `AudioStreamWAV`, `AudioStreamOggVorbis` or `AudioStreamMP3` (for example turning `loop` off) takes effect the next time it starts. Upstream kept the settings from the first play. |
| Memory | Playing a sound shares its decoded data instead of copying it on every play, and samples of freed streams are released. |
| Non-sampleable streams | A player with the Default playback type whose stream cannot be sampled (a generator, the microphone, a script stream) plays it as a stream without warning. The warning remains when Sample is requested explicitly. |

Stream playback on the web also received fixes: output is no longer truncated to 16 bits, a mono microphone is no longer captured at double speed, and microphone capture without thread support no longer drops data when its buffer wraps.

## What Sample playback cannot do

Two things are not possible on the Sample path:

- **Bus effects.** Reverb, EQ, compression and the other `AudioEffect`s do not process sample playback, and the capture, spectrum analyser and record effects receive no data from it.
- **Streaming.** A sample is decoded completely on its first `play()`. A long track causes a hitch and is kept in memory as 32-bit floating-point data.

Set `playback_type` to Stream on the players that need either. The defaults are unchanged, and both cases are reported:

- At export, the Web exporter warns for every bus with enabled effects while `audio/general/default_playback_type.web` is Sample.
- At run time, the engine warns once per bus when a sample starts on a bus whose send chain has effects, and once per stream longer than 30 seconds.

These warnings appear only on the web, through `console.warn()`.

## See also

- [Web Platform Behaviour](Engine-Additions-Web-Platform)
- [Notable Fixes](Engine-Additions-Notable-Fixes)
- [Engine Additions](Engine-Additions)
