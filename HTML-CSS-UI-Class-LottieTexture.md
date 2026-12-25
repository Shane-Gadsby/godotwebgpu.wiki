**Inherits:** [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html)

**Experimental:** this class may be changed or removed in future versions.

A Lottie animation as a [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), for 2D and 3D, with no [HtmlView](HTML-CSS-UI-Class-HtmlView) needed.

## Description

Plays a Lottie animation (a `.json` file, or a dotLottie `.lottie`) into a texture that a [Sprite2D](https://docs.godotengine.org/en/stable/classes/class_sprite2d.html), a [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html), a [Sprite3D](https://docs.godotengine.org/en/stable/classes/class_sprite3d.html) or a material's albedo shows like any other. It draws through the same player a `<lottie>` element uses, so a file looks the same in both, and it is rendered in software, on the CPU, only when the frame changes: a 30 fps file draws 30 pictures a second whatever the display's rate.

```
var tex := LottieTexture.new()
tex.file = "res://ui/spinner.json"
tex.render_size = Vector2i(128, 128)
$Sprite2D.texture = tex
```

The texture keeps one RID however the file, the size or the frame change, so a material that took it keeps working. It follows the main loop's frames while it plays, scaled by `Engine.time_scale`; use [`advance`](#method-advance) to drive it yourself.

It is drawn without expressions and without image files read by path (a dotLottie keeps its images in the zip, which works). It does not know whether anything shows it: a texture nobody sees keeps drawing its frames, so [`pause`](#method-pause) it, or set [`playing`](#property-playing), when it is off screen.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [autoplay](#property-autoplay) | `true` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [file](#property-file) | `""` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [frame](#property-frame) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [loop](#property-loop) | `true` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [playback_rate](#property-playback-rate) | `1.0` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [playing](#property-playing) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [progress](#property-progress) |  |
| [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | [render_size](#property-render-size) | `Vector2i(0, 0)` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [resource_local_to_scene](#property-resource-local-to-scene) | `false` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [state_machine](#property-state-machine) | `""` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [theme](#property-theme) | `""` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [use_manifest_playback](#property-use-manifest-playback) | `true` |

## Methods

| Returns | Method |
| --- | --- |
| void | [advance](#method-advance)(delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [clear_segment](#method-clear-segment)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [fire_state_machine_event](#method-fire-state-machine-event)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_duration](#method-get-duration)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_frame_count](#method-get-frame-count)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_frame_rate](#method-get-frame-rate)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_marker_names](#method-get-marker-names)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_speed](#method-get-speed)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_state_machine_ids](#method-get-state-machine-ids)() const |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [get_state_machine_input](#method-get-state-machine-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_state_machine_inputs](#method-get-state-machine-inputs)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_state_machine_state](#method-get-state-machine-state)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_state_machine_status](#method-get-state-machine-status)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_theme_ids](#method-get-theme-ids)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_state_machine_running](#method-is-state-machine-running)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_supported](#method-is-supported)() static |
| `Error` | [load_from_buffer](#method-load-from-buffer)(json: [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [load_state_machine](#method-load-state-machine)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [load_state_machine_data](#method-load-state-machine-data)(json: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [override_state_machine_state](#method-override-state-machine-state)(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tick: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [pause](#method-pause)() |
| void | [play](#method-play)() |
| void | [post_pointer_event](#method-post-pointer-event)(kind: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| void | [reset_state_machine_input](#method-reset-state-machine-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [seek_frame](#method-seek-frame)(frame: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [seek_progress](#method-seek-progress)(progress: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [set_marker](#method-set-marker)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [set_segment](#method-set-segment)(begin: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), end: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [set_speed](#method-set-speed)(speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [set_state_machine_input](#method-set-state-machine-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| void | [set_state_machine_open_url_policy](#method-set-state-machine-open-url-policy)(whitelist: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), require_user_interaction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [start_state_machine](#method-start-state-machine)() |
| void | [stop](#method-stop)() |
| void | [stop_state_machine](#method-stop-state-machine)() |

## Signals

<a id="signal-custom-event"></a>
### custom_event(message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Emitted when a `FireCustomEvent` action of the state machine runs.

<a id="signal-finished"></a>
### finished()

Emitted when a non-looping animation reaches its end and stops.

<a id="signal-input-changed"></a>
### input_changed(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), old_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), new_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Emitted when a Numeric, String or Boolean input of the state machine gets another value, from a script or from an action.

<a id="signal-input-fired"></a>
### input_fired(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Emitted when an Event input of the state machine is fired.

<a id="signal-internal-message"></a>
### internal_message(message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Old name of [`open_url_requested`](#signal-open-url-requested).

<a id="signal-looped"></a>
### looped()

Emitted each time a looping animation wraps round to the other end.

<a id="signal-open-url-requested"></a>
### open_url_requested(message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Emitted when an `OpenUrl` action runs, the policy ([`set_state_machine_open_url_policy`](#method-set-state-machine-open-url-policy)) allows it, and the address is not one the texture opens itself (not `http`, `https` or `mailto`): `"OpenUrl: <url>"`, or `"OpenUrl: <url> | Target: <target>"`. What to do with it is the game's.

<a id="signal-state-changed"></a>
### state_changed(from: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), to: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Emitted when the state machine starts to move from one state to another (the first state comes from an empty `from`). With a tweened transition the new state is entered when the blend is over.

<a id="signal-state-entered"></a>
### state_entered(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Emitted when the state machine has entered a state.

<a id="signal-state-exited"></a>
### state_exited(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Emitted when the state machine leaves a state (an empty name for the first state).

<a id="signal-state-machine-error"></a>
### state_machine_error(message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Emitted when the state machine meets a problem it cannot go on from, such as a definition that only goes round in circles (`"InfiniteLoop"`), which stops it.

<a id="signal-state-machine-started"></a>
### state_machine_started()

Emitted when the state machine has started.

<a id="signal-state-machine-stopped"></a>
### state_machine_stopped()

Emitted when the state machine stops: by [`stop_state_machine`](#method-stop-state-machine), or by entering a state marked `final`.

## Property Descriptions

<a id="property-autoplay"></a>
### autoplay: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_autoplay(value)`, `get_autoplay()`

Start playing as soon as a file is loaded.

<a id="property-file"></a>
### file: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `set_file(value)`, `get_file()`

The Lottie file to play: a `.json` or a dotLottie `.lottie`. A dotLottie's first animation plays, its images come out of the zip, and [`theme`](#property-theme) picks one of its themes. The state machines in the zip are played through [`state_machine`](#property-state-machine). Setting it loads the file.

<a id="property-frame"></a>
### frame: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_frame(value)`, `get_frame()`

The frame shown. Setting it seeks.

<a id="property-loop"></a>
### loop: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_loop(value)`, `get_loop()`

Start again from the beginning when the end is reached. Without it the animation stops there and [`finished`](#signal-finished) is emitted.

<a id="property-playback-rate"></a>
### playback_rate: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `1.0`

Accessors: `set_playback_rate(value)`, `get_playback_rate()`

How fast it plays: `1` is the animation's own speed.

<a id="property-playing"></a>
### playing: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `set_playing(value)`, `is_playing()`

Whether the animation is playing. Not stored.

<a id="property-progress"></a>
### progress: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_progress(value)`, `get_progress()`

Where playback is, from `0` to `1`. Setting it seeks.

<a id="property-render-size"></a>
### render_size: [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) = `Vector2i(0, 0)`

Accessors: `set_render_size(value)`, `get_render_size()`

The size the animation is drawn at, in pixels, which is also the texture's size. (0, 0) is the composition's own size. The picture is drawn again for the size, so a larger one costs more per frame.

<a id="property-resource-local-to-scene"></a>
### resource_local_to_scene: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `false`

Accessors: `set_local_to_scene(value)`, `is_local_to_scene()`

Overrides the property of [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) with the same name; only its default differs here.

<a id="property-state-machine"></a>
### state_machine: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `set_state_machine(value)`, `get_state_machine()`

The id of a state machine of the dotLottie file to load and start (see [`get_state_machine_ids`](#method-get-state-machine-ids)), so a scene can name it in the inspector. Empty stops the machine. A machine is dotLottie's way of describing an interactive animation: states that play segments, transitions between them that wait for inputs, and interactions that read the pointer on named layers. See [`post_pointer_event`](#method-post-pointer-event) and the `state_*` signals.

<a id="property-theme"></a>
### theme: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `""`

Accessors: `set_theme(value)`, `get_theme()`

The id of the dotLottie theme to show. Empty is the manifest's initial theme, or the file's own colors when it names none; `"none"` is the file's own colors whatever the manifest says. An unknown id also shows the file's own colors, with a warning. A theme replaces the slots of the animation it names (Color, Scalar, Vector, Position, Gradient, BezierPath, Text and Image rules). A state machine's `SetTheme` action lays its theme over the values the last one left, as dotLottie's `setTheme()` does, and changes this member to its id; a state's `backgroundColor` draws a color behind the picture while the state is current.

<a id="property-use-manifest-playback"></a>
### use_manifest_playback: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = `true`

Accessors: `set_use_manifest_playback(value)`, `get_use_manifest_playback()`

For a dotLottie: take [`loop`](#property-loop), [`playback_rate`](#property-playback-rate) and [`autoplay`](#property-autoplay) from the file's manifest when it states them, over this resource's own values. Turn it off to have the resource decide.

## Method Descriptions

<a id="method-advance"></a>
### void advance(delta: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Moves the clock by `delta` milliseconds (the [`playback_rate`](#property-playback-rate) applies) and draws the frame it lands on. This is what the main loop does every frame while the animation plays; call it yourself to drive a paused or manual animation. Emits [`looped`](#signal-looped) and [`finished`](#signal-finished).

<a id="method-clear-segment"></a>
### void clear_segment()

Plays the whole animation again, after [`set_marker`](#method-set-marker) or [`set_segment`](#method-set-segment).

<a id="method-fire-state-machine-event"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) fire_state_machine_event(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Fires an Event input of the state machine, which a transition with an Event guard waits for, and looks for the transition. `false` when no machine runs or there is no Event input of that name.

<a id="method-get-duration"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_duration() const

How long the animation (or its segment) runs at speed 1, in milliseconds.

<a id="method-get-frame-count"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_frame_count() const

How many frames the animation has.

<a id="method-get-frame-rate"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_frame_rate() const

The animation's own frames per second.

<a id="method-get-marker-names"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_marker_names() const

The names of the markers the file defines, for [`set_marker`](#method-set-marker).

<a id="method-get-speed"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_speed() const

Old name, of [`playback_rate`](#property-playback-rate).

<a id="method-get-state-machine-ids"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_state_machine_ids() const

The ids of the state machines a dotLottie file holds (its `s/` folder), for [`load_state_machine`](#method-load-state-machine) and [`state_machine`](#property-state-machine).

<a id="method-get-state-machine-input"></a>
### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) get_state_machine_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The value of an input of the state machine: a [float], a [bool] or a [String](https://docs.godotengine.org/en/stable/classes/class_string.html), `null` when there is none of that name.

<a id="method-get-state-machine-inputs"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_state_machine_inputs() const

The inputs of the state machine: each name with its type, `"Numeric"`, `"String"`, `"Boolean"` or `"Event"`.

<a id="method-get-state-machine-state"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_state_machine_state() const

The name of the state the machine is in, empty when none runs. While a tweened transition blends, it is still the state being left.

<a id="method-get-state-machine-status"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_state_machine_status() const

`"running"`, `"tweening"` (a tweened transition is blending) or `"stopped"`.

<a id="method-get-theme-ids"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_theme_ids() const

The themes a dotLottie file offers for this animation, in the order of its manifest. Empty for a plain `.json`.

<a id="method-is-state-machine-running"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_state_machine_running() const

Whether a state machine runs and so has the clock.

<a id="method-is-supported"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_supported() static

Whether this build can play Lottie at all (the `lottie` build option). Without it the texture stays empty.

<a id="method-load-from-buffer"></a>
### `Error` load_from_buffer(json: [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html))

Loads a Lottie animation from the text of its JSON (a dotLottie zip needs a file: use [`file`](#property-file)). Returns an `Error`; `ERR_PARSE_ERROR` when ThorVG cannot read it.

<a id="method-load-state-machine"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) load_state_machine(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Makes the state machine `id` of the dotLottie file the one to play (replacing the one that ran, which is stopped). It does not start; see [`start_state_machine`](#method-start-state-machine). `false` when the file has none of that name or it is not one dotLottie can run (duplicate state names, a guard against an input that does not exist, and so on: the error is printed).

<a id="method-load-state-machine-data"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) load_state_machine_data(json: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

The same for a definition written out as JSON text, the format of a dotLottie `s/<id>.json`.

<a id="method-override-state-machine-state"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) override_state_machine_state(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tick: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Moves the machine to a state at once, with no transition and no guard looked at; with `tick` it then looks for a transition out of it.

<a id="method-pause"></a>
### void pause()

Stops the clock where it is.

<a id="method-play"></a>
### void play()

Starts the clock; from the end of an animation that finished, it starts again.

<a id="method-post-pointer-event"></a>
### void post_pointer_event(kind: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Tells the state machine the pointer did something at `position`, in pixels of this texture ([`render_size`](#property-render-size), or the animation's size): `kind` is `"down"`, `"up"`, `"move"`, `"enter"`, `"exit"` or `"click"`. The machine decides what it hit: an interaction with a `layerName` reacts when the position is inside the layer's bounding box as it is drawn now (the test dotLottie players make). A texture has no pointer of its own, so map a mouse or a ray hit to texture pixels yourself (for a [Sprite2D](https://docs.godotengine.org/en/stable/classes/class_sprite2d.html), `local_pos / sprite_size * tex.get_size()`). Does nothing when no machine runs.

<a id="method-reset-state-machine-input"></a>
### void reset_state_machine_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Puts a Numeric, String or Boolean input back to the value the definition gave it.

<a id="method-seek-frame"></a>
### void seek_frame(frame: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Old name of the setter of [`frame`](#property-frame).

<a id="method-seek-progress"></a>
### void seek_progress(progress: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Old name of the setter of [`progress`](#property-progress).

<a id="method-set-marker"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) set_marker(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Plays between the marker called `name` and its end. Returns `false` when the file has no such marker.

<a id="method-set-segment"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) set_segment(begin: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), end: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Plays only from frame `begin` up to (not including) frame `end`. An end at or before the begin means the rest of the animation.

<a id="method-set-speed"></a>
### void set_speed(speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Old name, of [`playback_rate`](#property-playback-rate).

<a id="method-set-state-machine-input"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) set_state_machine_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Sets an input of the state machine and looks for a transition. A [float] or [int] sets a Numeric input, a [bool] a Boolean one, a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) a String one. `false` when there is no input of that name and type. Emits [`input_changed`](#signal-input-changed) when the value changes.

<a id="method-set-state-machine-open-url-policy"></a>
### void set_state_machine_open_url_policy(whitelist: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), require_user_interaction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true)

Which URLs an `OpenUrl` action may open: `"*"` for any, or patterns such as `"*.example.com/*"`. Nothing is allowed until a list is given. With `require_user_interaction` the action only opens after a `"down"` or `"click"` pointer event. An allowed address is opened with `OS.shell_open`, and no signal is emitted; only `http`, `https` and `mailto` addresses are opened, and any other is reported by [`internal_message`](#signal-internal-message). The action's target is not used.

<a id="method-start-state-machine"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) start_state_machine()

Starts the loaded state machine: the player takes the first state's settings and the machine takes the clock, so [`autoplay`](#property-autoplay), [`loop`](#property-loop) and [`playback_rate`](#property-playback-rate) stop applying until [`stop_state_machine`](#method-stop-state-machine), which puts them back. Emits [`state_machine_started`](#signal-state-machine-started).

<a id="method-stop"></a>
### void stop()

Pauses and goes back to the first frame (the last, at a negative speed).

<a id="method-stop-state-machine"></a>
### void stop_state_machine()

Stops the state machine and puts back the loop, speed, mode and segment the texture had. Emits [`state_machine_stopped`](#signal-state-machine-stopped).

---
*Generated from `modules/html_ui/doc_classes/LottieTexture.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
