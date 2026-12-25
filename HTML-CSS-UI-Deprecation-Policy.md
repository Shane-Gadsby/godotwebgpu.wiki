# Deprecation policy and pre-1.0 changes

- A member marked **experimental** in the class reference may change or go in any release, with no alias. It is there to be tried.
- Everything else in the HTML UI API keeps working through the 1.x releases. A renamed or moved member keeps its old name as a deprecated alias: it works as before, prints a deprecation warning once per run, and the class reference says what replaces it. Aliases are removed in 2.0 and not before.
- The rule has one exception, made before 1.0: times changed from seconds to milliseconds under the same names, with no aliases.
- Names that start with `_` are engine tooling and promise nothing.

## Times are milliseconds

The names did not change, so change each value.

| Time in seconds before | Now |
|---|---|
| `HtmlElement.translate_to()`, `play_effect()`, `burst()`: `duration`, `delay` and other time options | milliseconds |
| `HtmlElement.get_current_time()`, `set_current_time()`, `get_duration()` | milliseconds |
| `LottieTexture.advance()`, `get_duration()` | milliseconds |
| `HtmlView.tooltip_delay`, `drag_glide`, `font_load_delay`; `HtmlDataTransfer.glide` | milliseconds |
| `HtmlScreenStack.transition_timeout`, `HtmlSoundTheme.min_interval` | milliseconds |
| `HtmlGlyphFx.elapsed`, `age`, and the times in `args` | milliseconds |
| Every time `HtmlUITester` takes or returns (`advance()`, `wait_for()`, `get_time()` and the rest) | milliseconds |
| Every `html_ui/*` project setting that is a time | milliseconds: multiply a value you had set by 1000 |
| `CanvasItem.translate_to()`, `play_effect()`, `burst()` (every `Node2D` and `Control`): `duration`, `delay`, `stagger` | milliseconds |
| `FloatingText.pop()` option `duration` (was 0.9) | milliseconds (900), or `"0.9s"` |
| `SceneTree.transition_to_scene()` options `duration` and `uncover_duration` (was 0.3) | milliseconds (300), or `"0.3s"` |
| `Camera2D.shake()` and `Camera3D.shake()`: `duration` (was 0.4) | milliseconds (400), or `"0.4s"` |
| `SceneTree.hit_stop()`: `duration` (was 0.08) | milliseconds (80), or `"0.08s"` |
| `DialogueActor.bubble_time` (now an integer) and `DialogueActor.get_bark_duration()` | milliseconds |

`format_date()` still takes Unix time in seconds. A number above 0 and under 10 given to `FloatingText.pop()`, `shake()`, `hit_stop()`, `transition_to_scene()`, `translate_to()`, `play_effect()` or `burst()` warns that times are milliseconds.

## Renamed and moved

The old names work until 2.0 and warn once.

| Old | New |
|---|---|
| `HtmlView.get_<flag>()` for the on and off properties (`get_sandbox()`, `get_sounds_enabled()` and so on) | `is_<flag>()`; the properties keep their names |
| `HtmlView.content_minimum_size` | `fit_content` |
| `HtmlView.process_frame_for_test()`, `set_manual_clock()`, `is_manual_clock()` | `HtmlUITester`, which owns a clock |
| `HtmlView.compute_hdr_multiplier()` | `get_hdr_multiplier()` |
| `HtmlView.dump_layout()`, `get_malloc_memory_usage()` | nothing: engine debugging, now `_dump_layout()` and `_get_malloc_memory_usage()` with no promise |
| `HtmlView.get_update_timings()` | `get_update_stats()` |
| `HtmlView.get_element_at()` | `get_element_at_point()` |
| `HtmlView.get_computed_style(element, p)`, `get_computed_styles(element)`, `get_part_computed_style()`, `get_matched_declarations()`, `get_inherited_declarations()`, `get_default_computed_properties()` | the same calls on the `HtmlElement`, without the `element` argument |
| `HtmlView.get_player_focused_element(p)` | `get_focused_element(p)` |
| `HtmlView.format_number/currency/date/percent/relative_time()`, the fallback, emoji and system font calls, the hyphenation dictionary calls, `ensure_input_actions()`, the input device calls and signal `input_device_changed` | the `HtmlUI` singleton. Its `get_input_device()` and `get_gamepad_family()` return `HtmlUI.INPUT_DEVICE_*` and `HtmlUI.GAMEPAD_FAMILY_*` values, not strings |
| `SOUNDS_AUTO`, `SOUNDS_NORMAL`, `SOUNDS_REDUCED` | `SOUND_AUTO`, `SOUND_NORMAL`, `SOUND_REDUCED` (constants cannot warn) |
| `HtmlElement.state_machine_load()`, `state_machine_load_data()`, `_start()`, `_stop()` | `load_state_machine()`, `load_state_machine_data()`, `start_state_machine()`, `stop_state_machine()` |
| `state_machine_set_input()`, `_get_input()`, `_reset_input()`, `_fire()`, `_override_state()` | `set_state_machine_input()`, `get_state_machine_input()`, `reset_state_machine_input()`, `fire_state_machine_event()`, `override_state_machine_state()` |
| `state_machine_post_pointer()`, `state_machine_set_open_url_policy()` | `post_pointer_event()`, `set_state_machine_open_url_policy()` |
| `HtmlElement.queue_draw()`, `play_sound()`, `get_scroll_position()` | `queue_redraw()`, `play_ui_sound_for()`, `get_scroll_offset()` (new: `set_scroll_offset()`) |
| `HtmlElement.get_current_frame()`, `set_current_frame()`, `get_preserves_pitch()` | `get_frame()`, `set_frame()`, `is_preserves_pitch()` |
| `HtmlAnimation` signal `cancelled` | `canceled` |
| Timing keys such as `fillMode` in camel case | snake case (`fill_mode`); both are read, and no warning is printed |
| The device and family strings given to `HtmlInputGlyphs.describe_action()` and `describe_bindings()` | the `HtmlUI.INPUT_DEVICE_*` and `HtmlUI.GAMEPAD_FAMILY_*` values |
| `HtmlModel.notify_property()` | `notify_changed()` |
| `HtmlSoundTheme.get_default()` | `get_active()` |
| `LottieTexture.speed`, `seek_frame()`, `seek_progress()`, signal `internal_message` | `playback_rate`, `set_frame()` and the `frame` property, `set_progress()` and `progress`, signal `open_url_requested` |
| `HtmlUITester.query()`, `query_all()` | `query_selector()`, `query_selector_all()` |
| `HtmlView3D.has_mipmaps()`, `has_mouse_input()`, `has_gamepad_input()` | `is_mipmaps()`, `is_mouse_input()`, `is_gamepad_input()` |
| `HtmlMods.set_mod_policy()`, `set_source_policy()` | `set_mod_script_policy()`, `set_source_script_policy()` |
| Settings `html_ui/input/pad_repeat_delay`, `_interval` and `html_ui/drag/pad_repeat_delay`, `_interval` (seconds) | `gamepad_repeat_delay`, `gamepad_repeat_interval` (milliseconds; an old value is read and converted) |
| Setting `html_ui/text/glyph_cache_dir` | `glyph_cache_folder` |

The old `SOUNDS_*` constants and the camel case timing keys work without a warning, so search your scripts for them before 2.0.

## Changed with no alias

| Change | What happens now |
|---|---|
| `HtmlElement.remove()` destroyed the element | It detaches it: the handle stays valid and the element can be added again. It is freed with its last handle. A component's `_removed` runs on removal and `_ready` again when it comes back |
| `HtmlView.register_property()` returned a `String`, empty on success | It returns `Error`; the reason is printed |
| `HtmlEvent.keycode` was an `int` | It is typed `Key` (same numbers) |
| `HtmlUITester.click(target, ...)` | Takes a `MouseButton` |
| `HtmlDrawContext.draw_string()` and `draw_multiline_string()` | Take the `CanvasItem` arguments, with `HorizontalAlignment` |
| `LottieTexture.set_segment()` | Returns `bool` |
| The editor's own classes (`HtmlCodeEditor`, `HtmlBreadcrumbs` and the like) were exposed to scripts | They are internal now |
| A sandboxed page could call a `_` method of its view, component or model | It is refused: rename the handler (`_on_buy` to `on_buy`) |
| A confined mod's `add_style_sheets()` sheets styled the whole view | They style only what the mod wrote inside its own components |
| `html_ui_release_devtools` was on by default | It is off: build the release template with `html_ui_release_devtools=yes` for DevTools on a release export |
