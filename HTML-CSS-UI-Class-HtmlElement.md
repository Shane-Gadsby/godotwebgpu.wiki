**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

A script handle to one element of an [HtmlView](HTML-CSS-UI-Class-HtmlView).

## Description

The same element always gives the same handle object while it is alive. Methods on a removed element print an error; the mutating ones ([`set_attribute`](#method-set-attribute), [`add_class`](#method-add-class), [`set_style`](#method-set-style) and similar) do nothing, so a timer that fires after its element was removed is harmless, and print one warning (about the first such call of each method, however often it repeats) that names the call and says to check [`is_valid`](#method-is-valid) first. [`get_children`](#method-get-children) and the sibling methods list elements only.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [checked](#property-checked) |  |
| [HtmlCss](HTML-CSS-UI-Class-HtmlCss) | [css](#property-css) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [current_time](#property-current-time) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [frame](#property-frame) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [fullscreen](#property-fullscreen) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [inner_html](#property-inner-html) |  |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [model](#property-model) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [muted](#property-muted) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [outer_html](#property-outer-html) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [playback_rate](#property-playback-rate) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [popover](#property-popover) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [preserves_pitch](#property-preserves-pitch) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [progress](#property-progress) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [return_value](#property-return-value) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [text_content](#property-text-content) |  |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [value](#property-value) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [volume](#property-volume) |  |

## Methods

| Returns | Method |
| --- | --- |
| void | [add_class](#method-add-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [add_event_listener](#method-add-event-listener)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation) | [animate](#method-animate)(keyframes: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| void | [append_child](#method-append-child)(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| void | [blur](#method-blur)() |
| [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) | [burst](#method-burst)(look: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [can_play_type](#method-can-play-type)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [check_validity](#method-check-validity)() const |
| void | [click](#method-click)() |
| void | [close](#method-close)(return_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [closest](#method-closest)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [dispatch_event](#method-dispatch-event)(event: [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [fire_state_machine_event](#method-fire-state-machine-event)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [focus](#method-focus)() |
| void | [follow](#method-follow)(target: [Object](https://docs.godotengine.org/en/stable/classes/class_object.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) |
| [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation)[] | [get_animations](#method-get-animations)(subtree: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_attribute](#method-get-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [get_binding_variable](#method-get-binding-variable)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_bounding_rect](#method-get-bounding-rect)() const |
| [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) | [get_canvas_image](#method-get-canvas-image)() |
| [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) | [get_canvas_texture](#method-get-canvas-texture)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_child_count](#method-get-child-count)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] | [get_children](#method-get-children)() const |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_client_size](#method-get-client-size)() const |
| [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) | [get_component](#method-get-component)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_computed_style](#method-get-computed-style)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_computed_styles](#method-get-computed-styles)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_current_frame](#method-get-current-frame)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_current_src](#method-get-current-src)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_default_computed_properties](#method-get-default-computed-properties)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_duration](#method-get-duration)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_files](#method-get-files)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_first_child](#method-get-first-child)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_frame_count](#method-get-frame-count)() const |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [get_frame_rate](#method-get-frame-rate)() const |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | [get_frame_view](#method-get-frame-view)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_id](#method-get-id)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [get_inherited_declarations](#method-get-inherited-declarations)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_last_child](#method-get-last-child)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [get_markers](#method-get-markers)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [get_matched_declarations](#method-get-matched-declarations)() |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_next_sibling](#method-get-next-sibling)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_parent](#method-get-parent)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_part_computed_style](#method-get-part-computed-style)(part: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [get_preserves_pitch](#method-get-preserves-pitch)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_previous_sibling](#method-get-previous-sibling)() const |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_scroll_offset](#method-get-scroll-offset)() const |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_scroll_position](#method-get-scroll-position)() const |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_scroll_size](#method-get-scroll-size)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_selected_text](#method-get-selected-text)() const |
| [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | [get_selection_range](#method-get-selection-range)() const |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [get_shader_parameter](#method-get-shader-parameter)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_state_machine_ids](#method-get-state-machine-ids)() const |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [get_state_machine_input](#method-get-state-machine-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_state_machine_inputs](#method-get-state-machine-inputs)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_state_machine_state](#method-get-state-machine-state)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_state_machine_status](#method-get-state-machine-status)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_style](#method-get-style)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_tag_name](#method-get-tag-name)() const |
| [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) | [get_transformed_bounding_rect](#method-get-transformed-bounding-rect)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_typewriter_count](#method-get-typewriter-count)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_typewriter_revealed](#method-get-typewriter-revealed)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_validation_message](#method-get-validation-message)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_validity](#method-get-validity)() const |
| [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html) | [get_video_player](#method-get-video-player)() const |
| [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | [get_virtual_range](#method-get-virtual-range)() const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [get_virtual_row](#method-get-virtual-row)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_attribute](#method-has-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_class](#method-has-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_ended](#method-has-ended)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_pointer_capture](#method-has-pointer-capture)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const |
| void | [hide_popover](#method-hide-popover)() |
| void | [insert_adjacent_html](#method-insert-adjacent-html)(position: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [insert_before](#method-insert-before)(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), reference: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_following](#method-is-following)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_inert](#method-is-inert)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_modal](#method-is-modal)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_open](#method-is-open)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_paused](#method-is-paused)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_popover_open](#method-is-popover-open)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_same](#method-is-same)(other: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_typewriter_running](#method-is-typewriter-running)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_typewriter_waiting](#method-is-typewriter-waiting)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_valid](#method-is-valid)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [load_state_machine](#method-load-state-machine)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [load_state_machine_data](#method-load-state-machine-data)(json: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [matches](#method-matches)(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| void | [notify_bound_changed](#method-notify-bound-changed)(attribute: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| void | [notify_changed](#method-notify-changed)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| void | [notify_list_changed](#method-notify-list-changed)(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [on_draw](#method-on-draw)(callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [override_state_machine_state](#method-override-state-machine-state)(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tick: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [pause](#method-pause)() |
| void | [play](#method-play)() |
| [CanvasItemMotion](https://docs.godotengine.org/en/stable/classes/class_canvasitemmotion.html) | [play_effect](#method-play-effect)(effect: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [play_sound](#method-play-sound)(event: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [play_ui_sound_for](#method-play-ui-sound-for)(event: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [post_pointer_event](#method-post-pointer-event)(kind: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | [query_selector](#method-query-selector)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] | [query_selector_all](#method-query-selector-all)(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| void | [queue_draw](#method-queue-draw)() |
| void | [queue_redraw](#method-queue-redraw)() |
| void | [release_pointer_capture](#method-release-pointer-capture)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| void | [remove](#method-remove)() |
| void | [remove_attribute](#method-remove-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [remove_class](#method-remove-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [remove_event_listener](#method-remove-event-listener)(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [report_validity](#method-report-validity)() |
| void | [request_submit](#method-request-submit)() |
| void | [reset_form](#method-reset-form)() |
| void | [reset_state_machine_input](#method-reset-state-machine-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [scroll_by](#method-scroll-by)(delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0) |
| void | [scroll_into_view](#method-scroll-into-view)() |
| void | [scroll_to](#method-scroll-to)(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [scroll_to_index](#method-scroll-to-index)(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), align: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "start") |
| void | [set_attribute](#method-set-attribute)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_canvas_texture](#method-set-canvas-texture)(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html)) |
| void | [set_canvas_viewport](#method-set-canvas-viewport)(viewport: [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html), resize_to_box: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [set_current_frame](#method-set-current-frame)(frame: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [set_custom_validity](#method-set-custom-validity)(message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_files](#method-set-files)(paths: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), emit_events: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [set_marker](#method-set-marker)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_pointer_capture](#method-set-pointer-capture)(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| void | [set_scroll_offset](#method-set-scroll-offset)(offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [set_segment](#method-set-segment)(begin: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), end: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) |
| void | [set_selection_range](#method-set-selection-range)(start: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), end: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) |
| void | [set_shader_parameter](#method-set-shader-parameter)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [set_state_machine_input](#method-set-state-machine-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| void | [set_state_machine_open_url_policy](#method-set-state-machine-open-url-policy)(whitelist: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), require_user_interaction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) |
| void | [set_style](#method-set-style)(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [show](#method-show)() |
| void | [show_modal](#method-show-modal)() |
| void | [show_popover](#method-show-popover)(source: [HtmlElement](HTML-CSS-UI-Class-HtmlElement) = null) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [start_state_machine](#method-start-state-machine)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [state_machine_fire](#method-state-machine-fire)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | [state_machine_get_input](#method-state-machine-get-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [state_machine_load](#method-state-machine-load)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [state_machine_load_data](#method-state-machine-load-data)(json: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [state_machine_override_state](#method-state-machine-override-state)(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tick: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| void | [state_machine_post_pointer](#method-state-machine-post-pointer)(kind: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)) |
| void | [state_machine_reset_input](#method-state-machine-reset-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [state_machine_set_input](#method-state-machine-set-input)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)) |
| void | [state_machine_set_open_url_policy](#method-state-machine-set-open-url-policy)(whitelist: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), require_user_interaction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [state_machine_start](#method-state-machine-start)() |
| void | [state_machine_stop](#method-state-machine-stop)() |
| void | [stop_following](#method-stop-following)() |
| void | [stop_state_machine](#method-stop-state-machine)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [toggle_class](#method-toggle-class)(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), force: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [toggle_popover](#method-toggle-popover)(force: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null, source: [HtmlElement](HTML-CSS-UI-Class-HtmlElement) = null) |
| [CanvasItemMotion](https://docs.godotengine.org/en/stable/classes/class_canvasitemmotion.html) | [translate_to](#method-translate-to)(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [typewriter_advance](#method-typewriter-advance)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [typewriter_continue](#method-typewriter-continue)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [typewriter_restart](#method-typewriter-restart)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [typewriter_skip](#method-typewriter-skip)() |
| void | [update_canvas](#method-update-canvas)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [will_validate](#method-will-validate)() const |

## Property Descriptions

<a id="property-checked"></a>
### checked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `set_checked(value)`, `is_checked()`

Whether a checkbox or radio button is checked. Checking a radio button unchecks the others of its group (same `name`, same form). Setting it does not fire events.

<a id="property-css"></a>
### css: [HtmlCss](HTML-CSS-UI-Class-HtmlCss)

Accessors: `set_css(value)`, `get_css()`

The element's CSS properties as Object properties, for [Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html) and [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html): `tween_property(element, "css:opacity", 0.0, 0.3)`. See [HtmlCss](HTML-CSS-UI-Class-HtmlCss). Also reachable as `css/<property>` and `style/<property>` on the element itself.

<a id="property-current-time"></a>
### current_time: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_current_time(value)`, `get_current_time()`

The position of a video, audio or Lottie element, in milliseconds. Setting it seeks.

<a id="property-frame"></a>
### frame: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_frame(value)`, `get_frame()`

Returns the frame a `<lottie>` (or an `<img>` of a `.json` Lottie file) shows, as a frame of the animation (0 is its first). During playback that is a whole frame; after [`set_current_frame`](#method-set-current-frame) it is the exact one asked for. 0 when no animation is loaded.

<a id="property-fullscreen"></a>
### fullscreen: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `set_fullscreen(value)`, `is_fullscreen()`

Whether a video element fills the screen.

<a id="property-inner-html"></a>
### inner_html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_inner_html(value)`, `get_inner_html()`

The HTML of the element's content, as text. Setting it parses the text as HTML and replaces all children of the element with the result. Prints an error and leaves the children as they are if the text cannot be parsed.

<a id="property-model"></a>
### model: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)

Accessors: `set_model(value)`, `get_model()`

A model for the bindings of this element's descendants, taking the place of the view's [`HtmlView.model`](HTML-CSS-UI-Class-HtmlView#property-model) there (and of nothing for the element's own attributes, which belong to the scope around it). A component element already uses its script object as the model of its template; setting this on it overrides that. Set it to `null` to remove it. Its bindings are re-read when it is set.

<a id="property-muted"></a>
### muted: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `set_muted(value)`, `is_muted()`

Whether a video or audio element is silent.

<a id="property-outer-html"></a>
### outer_html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `get_outer_html()`

The HTML of the element itself, including its tag, its attributes, and its content, as text. Read-only.

<a id="property-playback-rate"></a>
### playback_rate: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_playback_rate(value)`, `get_playback_rate()`

How fast a video, audio or Lottie element plays: `1` is its own speed.

<a id="property-popover"></a>
### popover: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_popover(value)`, `get_popover()`

The popover kind of the element: `"auto"` (light dismiss, Escape or ui_cancel closes it, opening another unrelated one closes it), `"hint"` (a tooltip: opening one closes the other hints, not the auto popovers), `"manual"` (only the script closes it) or `""` for none. Sets the `popover` attribute; an empty string or `"none"` removes it.

<a id="property-preserves-pitch"></a>
### preserves_pitch: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)

Accessors: `set_preserves_pitch(value)`, `is_preserves_pitch()`

Returns `preservesPitch` of a `<video>`: `true` (the default, as in a browser) when its audio keeps its pitch at a [`playback_rate`](#property-playback-rate) other than 1. See [`preserves_pitch`](#property-preserves-pitch).

<a id="property-progress"></a>
### progress: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_progress(value)`, `get_progress()`

Where a Lottie element is in its animation, from `0` to `1`. Setting it seeks.

<a id="property-return-value"></a>
### return_value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_return_value(value)`, `get_return_value()`

A `<dialog>`'s return value: what [`close`](#method-close) last set. The `close` event carries it.

<a id="property-text-content"></a>
### text_content: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_text_content(value)`, `get_text_content()`

The text of the element and of all its descendants, without tags. Setting it replaces all children of the element with one text node. Setting an empty string leaves the element without children.

<a id="property-value"></a>
### value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)

Accessors: `set_value(value)`, `get_value()`

The live value of a form control. For `input` and `textarea` it is the text (and is also what the `value` attribute or the textarea's text content holds); for a range it is the sanitized number; for a `select` it is the value of the selected option. Setting it does not fire `input` or `change`.

<a id="property-volume"></a>
### volume: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

Accessors: `set_volume(value)`, `get_volume()`

The volume of a video or audio element, from `0` to `1`.

## Method Descriptions

<a id="method-add-class"></a>
### void add_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Adds `class_name` to the element's `class` attribute. Does nothing if the element already has that class. Prints an error if `class_name` is empty or contains a space.

<a id="method-add-event-listener"></a>
### void add_event_listener(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Adds a listener; the callable receives an [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) unless it takes no arguments. `type` is the event's name as the page's `on:` attributes spell it (`"click"`, `"pointerdown"`, and so on), or the name of a custom event that a script sends with [`dispatch_event`](#method-dispatch-event). A name that no event of the engine has but that is one slip away from one that does (`"clck"`, `"Click"`, `"onclick"`) prints a warning with the name that was probably meant, once; the listener is added all the same, so a custom event with a similar name still works. A name that is near no known one, such as `"inventory-full"` or `"clicked"`, is taken as a custom event and is not warned about.

<a id="method-animate"></a>
### [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation) animate(keyframes: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Starts an animation of CSS properties (Web Animations `element.animate()`) and returns it; `null` with an error when the keyframes or options are invalid.

**keyframes** is an Array of Dictionaries, each a keyframe with CSS properties and optionally `offset` (0 to 1, or `null` to space the keyframes out), `easing` and `composite` (`"replace"`, `"add"`, `"accumulate"`); or a Dictionary of Arrays (`{"opacity": [0, 1], "transform": ["none", "scale(2)"]}`). Property names may be CSS (`background-color`), camelCase or snake_case. A value is a CSS string, or a number (a bare number, px or deg, whichever the property takes), a [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) or a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html). A keyframe that gives only some properties leaves the others alone, and a property missing at the start or end uses the value underneath.

**options** is a duration in milliseconds, or a Dictionary of `duration` (ms or `"auto"`), `delay`, `endDelay`, `easing` (any CSS easing: `"ease-out"`, `"cubic-bezier(...)"`, `"steps(4)"`, `"linear(...)"`), `iterations` (a number or `INF`), `iterationStart`, `direction`, `fill` (`"none"` by default: the element goes back to its own style when the animation ends), `composite` and `id`.

```
var anim = menu.animate([
	{"transform": "translateX(-100%)", "opacity": 0},
	{"transform": "none", "opacity": 1},
], {"duration": 250, "easing": "ease-out", "fill": "forwards"})
await anim.finished
```

<a id="method-append-child"></a>
### void append_child(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Moves `child` to the end of this element.

<a id="method-blur"></a>
### void blur()

Removes focus from the element if it is the focused element. Does nothing if another element has focus.

<a id="method-burst"></a>
### [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) burst(look: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {})

Throws particles out of the element, above everything else on the screen. They take no clicks and are freed at the end.

```
burst("sparkle")
burst("coins", { "count": 40 })
burst(preload("res://steam.tscn"))
```

`look` is `"sparkle"`, `"confetti"`, `"puff"` or `"coins"`, or a [PackedScene](https://docs.godotengine.org/en/stable/classes/class_packedscene.html) with [CPUParticles2D](https://docs.godotengine.org/en/stable/classes/class_cpuparticles2d.html) or [GPUParticles2D](https://docs.godotengine.org/en/stable/classes/class_gpuparticles2d.html) nodes, each of which plays once.

For the built-in looks, `options` can have `count` (by default more for a larger area), `colors` (a [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html)), `texture`, `duration` (milliseconds, or a string such as `"0.8s"`), `strength` and `size` (factors), `direction` and `spread` (degrees).

Returns the node, which stays where it started, or `null` if the user has asked their system for less motion.

<a id="method-can-play-type"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) can_play_type(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

For a `<video>`: `canPlayType()` for the formats the engine plays, as Chrome answers for its own. `""` when it cannot, `"maybe"` for the container alone (`video/ogg` or `application/ogg`) and `"probably"` when the `codecs` it names are all ones the engine plays (Theora and Vorbis). This is what a `type` attribute on a `<source>` child is checked with.

<a id="method-check-validity"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) check_validity() const

Whether the control satisfies its constraints (`required`, `minlength`, `pattern`, the type, `min`, `max`, `step`, a custom message). On a `form`, whether every control in it does. Fires a cancelable `invalid` event on each control that does not.

<a id="method-click"></a>
### void click()

Dispatches a click as the mouse would, including the default action.

<a id="method-close"></a>
### void close(return_value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Closes a `<dialog>`: removes its `open` attribute, sets [`return_value`](#property-return-value) when one is given, gives the focus back to the element that had it before the dialog opened (unless the page moved it meanwhile) and fires `close` (not bubbling; [`HtmlEvent.return_value`](HTML-CSS-UI-Class-HtmlEvent#property-return-value) is the return value). Does nothing for a dialog that is not open.

<a id="method-closest"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) closest(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns the nearest element, starting with this one and going up through its ancestors, that matches the CSS selector `selector`, or `null` if none does. Prints an error and returns `null` if `selector` is not a valid selector.

<a id="method-dispatch-event"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) dispatch_event(event: [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent))

Dispatches an event; returns `false` if a listener called [`HtmlEvent.prevent_default`](HTML-CSS-UI-Class-HtmlEvent#method-prevent-default).

<a id="method-fire-state-machine-event"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) fire_state_machine_event(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Fires an Event input, which a transition with an Event guard waits for, and looks for the transition. `false` when there is no Event input of that name.

<a id="method-focus"></a>
### void focus()

Focuses the element if it can take focus.

<a id="method-follow"></a>
### void follow(target: [Object](https://docs.godotengine.org/en/stable/classes/class_object.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {})

Keeps this element on something in the world: a [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html), a [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) as the camera sees it, a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) or another element. For name tags, speech bubbles, health bars and timers. It is placed after everything has moved, so it is never a frame behind.

```
var tag = view.create_element("div")
tag.text_content = player.name
view.get_root_element().append_child(tag)
tag.follow(player, { "offset": Vector2(0, -40) })
```

Give the element `position: absolute; left: 0; top: 0` in the style sheet. Only its `translate` changes, so the page is not laid out again.

`options` can have:

- `offset`: a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) in the page's pixels, or a [Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html) in the 3D world.
- `anchor`: the point of the element that sits on the target, such as `"center"`, `"top"` or `"bottom-left"`, or a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) from 0 to 1. The default is `"bottom"`.
- `edge`: what happens when the target leaves the view. `"hide"` (the default), or `"stay"` at the edge.
- `margin`: how far from the edge it stays. The default is `8`.
- `full_size_distance`: in 3D, the distance from the camera at which the element has its own size. Further away it is smaller. `0`, the default, always keeps the size.
- `hidden_by`: in 3D, a collision mask. The element hides while something of it is between the camera and the target.

The style sheet can read the state: the attribute `data-follow` is `shown`, `edge` or `hidden`, and at the edge `--follow-angle` is the direction to the target, clockwise from the right:

```text
.tag[data-follow="edge"] .arrow { rotate: var(--follow-angle); }
```

When the target is freed the element hides, stops following, and a `followend` event is dispatched to it.

<a id="method-get-animations"></a>
### [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation)[] get_animations(subtree: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) const

The animations that are running or filling on this element (and its descendants when `subtree` is `true`), CSS animations and transitions included, in the order the browser's `getAnimations()` gives them: transitions, CSS animations, then script animations.

<a id="method-get-attribute"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns the value of the attribute `name`, or an empty string if the element has no such attribute. Attribute names are not case-sensitive.

<a id="method-get-binding-variable"></a>
### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) get_binding_variable(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

**Experimental:** this method may be changed or removed in future versions.

The value of a `bind:for` row variable visible at this element: the item (named in `bind:for="item in list"`), `index`, or the alias given as `bind:for="item, i in list"`. Returns `null` outside a row or for an unknown name. This is how an `on:click` handler learns which row was clicked: `event.current_target.get_binding_variable("item")`.

<a id="method-get-bounding-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_bounding_rect() const

The border box in the view, with scrolling applied but no transform (its layout position and size, as `offsetLeft` and `offsetWidth` give them). Runs a pending update first. For the box where it is drawn, see [`get_transformed_bounding_rect`](#method-get-transformed-bounding-rect).

<a id="method-get-canvas-image"></a>
### [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) get_canvas_image()

**Experimental:** this method may be changed or removed in future versions.

Returns the [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) of a `<canvas>`, made on the first call at the size of its `width` and `height` attributes (300x150 by default, transparent). Draw into it with `Image.fill_rect`, `Image.blit_rect` and the rest, then call [`update_canvas`](#method-update-canvas). This is the whole 2D drawing API: the canvas has no `getContext("2d")`.

<a id="method-get-canvas-texture"></a>
### [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) get_canvas_texture() const

**Experimental:** this method may be changed or removed in future versions.

Returns what a `<canvas>` shows: the texture it was given, the texture of its [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html), or the one of [`get_canvas_image`](#method-get-canvas-image). Null when it shows nothing.

<a id="method-get-child-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_child_count() const

Returns the number of child elements. Text nodes and comments are not counted.

<a id="method-get-children"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] get_children() const

Child elements, as an `Array[HtmlElement]`.

<a id="method-get-client-size"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_client_size() const

**Experimental:** this method may be changed or removed in future versions.

`clientWidth` and `clientHeight`: what the container shows of its content, which is its padding box less the scrollbars that take room.

<a id="method-get-component"></a>
### [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) get_component() const

The script instance of a component element, or `null` when the element is not a component or its component has no script.

<a id="method-get-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_computed_style(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns the computed value serialized like `getComputedStyle()`. Runs a pending update first.

<a id="method-get-computed-styles"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_computed_styles()

Returns the computed values of every supported CSS property of this element, as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) from property name to value text. Properties that have no value text are left out. Applies pending changes to the page first. Prints an error and returns an empty dictionary if the element is not valid.

<a id="method-get-current-frame"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_current_frame() const

Old name of [`frame`](#property-frame).

<a id="method-get-current-src"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_current_src() const

For a `<video>`: `currentSrc`, the file that plays, as written. It is the `src` attribute, or when there is none the first `<source>` child whose `media` query holds, whose `type` the engine can play and whose file loads. The choice is made once, when the video is first given its sources, as in a browser. Empty when none could be played.

<a id="method-get-default-computed-properties"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_default_computed_properties()

Returns the names of the CSS properties of this element whose computed value is the initial value, which a tool such as the Computed pane can hide. Applies pending changes to the page first. Prints an error and returns an empty array if the element is not valid.

<a id="method-get-duration"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_duration() const

Returns the length of a `<video>` or `<lottie>` (its segment) in milliseconds, or 0 when none is loaded.

<a id="method-get-files"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_files() const

The files chosen in an `input type="file"`, as paths (on the web, paths of copies in the engine's in-memory file system, named as the files were). Empty for any other element, and until a file is chosen.

<a id="method-get-first-child"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_first_child() const

Returns the first child element, or `null` if the element has no child elements.

<a id="method-get-frame-count"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_frame_count() const

Returns how many frames the whole animation of a `<lottie>` (or an `<img>` of a `.json` Lottie file) has (the last is one less), or 0 when none is loaded.

<a id="method-get-frame-rate"></a>
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html) get_frame_rate() const

Returns the frames per second the animation of a `<lottie>` (or an `<img>` of a `.json` Lottie file) was made at, or 0 when none is loaded.

<a id="method-get-frame-view"></a>
### [HtmlView](HTML-CSS-UI-Class-HtmlView) get_frame_view() const

Returns the [HtmlView](HTML-CSS-UI-Class-HtmlView) an `<iframe>` shows its document in, or null when the frame is not made yet or its depth is past [`HtmlView.max_iframe_depth`](HTML-CSS-UI-Class-HtmlView#property-max-iframe-depth). Use it to reach the elements of the inner document.

<a id="method-get-id"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_id() const

The `id` attribute.

<a id="method-get-inherited-declarations"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] get_inherited_declarations()

Returns the declarations this element inherits from its ancestors, nearest ancestor first, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of dictionaries, one for each ancestor that has any. Each has the keys `tag`, `id`, `classes`, `entries` (the declarations in the format of [`get_matched_declarations`](#method-get-matched-declarations); only properties that inherit are listed, and the declarations of the user agent are left out), `source` (where the ancestor is in its file), and `inline_value` (the text of its `style` attribute). Prints an error and returns an empty array if the element is not valid.

<a id="method-get-last-child"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_last_child() const

Returns the last child element, or `null` if the element has no child elements.

<a id="method-get-markers"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] get_markers() const

**Experimental:** this method may be changed or removed in future versions.

Returns the markers of the animation of a `<lottie>` (or an `<img>` of a `.json` Lottie file) as dictionaries with `name`, `begin` and `end` (frames). Empty when there are none.

<a id="method-get-matched-declarations"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] get_matched_declarations()

The declarations that matched this element, as dictionaries with `kind` ("link", "style", "inline" or "ua"), `selector`, `sheet_path`, `style_index`, `rule_index`, `property`, `value`, `important`, `overridden`, and where the declaration is: `file`, `line` and `column` (1-based; the document for a `<style>` element or a style attribute), plus `sheet_index` (into the sheets in cascade order, -1 for a style attribute or the user agent) and `declaration_index`, which with `rule_index` name the declaration to edit. A rule that matches but has no declaration (all removed, or all commented out) has one entry of its own with `rule_only` true, an empty `property` and a `declaration_index` of -1; so does a style attribute that holds none.

A declaration the cascade drops (an unknown property, a value that does not parse for it) is listed too, after the working ones, with `invalid` `true` and `invalid_reason` ("Unknown property name." or "Invalid property value."), so a tool can show it struck out with a warning.

<a id="method-get-next-sibling"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_next_sibling() const

Returns the next sibling element, or `null` if this is the last element of its parent.

<a id="method-get-parent"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_parent() const

Returns the parent element, or `null` if the element has none, which is the case for the document element.

<a id="method-get-part-computed-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_part_computed_style(part: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

The computed value of `property` for a scrollbar part of a scroll container. `part` is `::-webkit-scrollbar`, `::-webkit-scrollbar-thumb`, `-track`, `-button` or `-corner`, optionally followed by the states `:hover`, `:active`, `:vertical`, `:horizontal`, `:start` and `:end`. An empty string when no rule styles that part.

<a id="method-get-preserves-pitch"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) get_preserves_pitch() const

Old name of [`preserves_pitch`](#property-preserves-pitch).

<a id="method-get-previous-sibling"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_previous_sibling() const

Returns the previous sibling element, or `null` if this is the first element of its parent.

<a id="method-get-scroll-offset"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_scroll_offset() const

`scrollLeft` and `scrollTop`: where a scroll container is scrolled to.

<a id="method-get-scroll-position"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_scroll_position() const

**Experimental:** this method may be changed or removed in future versions.

Old name of [`get_scroll_offset`](#method-get-scroll-offset).

<a id="method-get-scroll-size"></a>
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_scroll_size() const

**Experimental:** this method may be changed or removed in future versions.

`scrollWidth` and `scrollHeight`: the size of the content, never less than [`get_client_size`](#method-get-client-size).

<a id="method-get-selected-text"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_selected_text() const

The text selected in a text field (`input` or `textarea`), or an empty string.

<a id="method-get-selection-range"></a>
### [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) get_selection_range() const

The selection of a text field as (start, end) character indices, like `selectionStart` and `selectionEnd`. Both are the caret position when nothing is selected.

<a id="method-get-shader-parameter"></a>
### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) get_shader_parameter(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

**Experimental:** this method may be changed or removed in future versions.

Returns the value [`set_shader_parameter`](#method-set-shader-parameter) gave a uniform, or `null` when script has not set it (the CSS value is then in effect: read it with [`get_computed_style`](#method-get-computed-style) of `-godot-shader-params`).

<a id="method-get-state-machine-ids"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_state_machine_ids() const

**Experimental:** this method may be changed or removed in future versions.

The ids of the state machines of the dotLottie file a `<lottie>` plays (its `s/` folder). Empty for a plain `.json`. Name one in the `state-machine` attribute, or pass it to [`state_machine_load`](#method-state-machine-load).

<a id="method-get-state-machine-input"></a>
### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) get_state_machine_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The value of an input of the state machine: a [float], [bool] or [String](https://docs.godotengine.org/en/stable/classes/class_string.html), or `null` when there is none of that name.

<a id="method-get-state-machine-inputs"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_state_machine_inputs() const

**Experimental:** this method may be changed or removed in future versions.

The inputs of the state machine, each name with its type: `"Numeric"`, `"String"`, `"Boolean"` or `"Event"`.

<a id="method-get-state-machine-state"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_state_machine_state() const

**Experimental:** this method may be changed or removed in future versions.

The name of the state the machine is in, empty when none runs. During a tweened transition it is still the state being left.

<a id="method-get-state-machine-status"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_state_machine_status() const

**Experimental:** this method may be changed or removed in future versions.

`"running"`, `"tweening"` (a tweened transition is blending) or `"stopped"`.

<a id="method-get-style"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_style(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns the inline style property `property` as it was written by [`set_style`](#method-set-style) or the `style` attribute, or an empty string if the element's own `style` does not set it (it says nothing about the cascade: use [`get_computed_style`](#method-get-computed-style) for what applies).

<a id="method-get-tag-name"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_tag_name() const

The lower-case tag name.

<a id="method-get-transformed-bounding-rect"></a>
### [Rect2](https://docs.godotengine.org/en/stable/classes/class_rect2.html) get_transformed_bounding_rect() const

The box of the border box's corners where they end up, with the transforms of the element and of its ancestors applied, including the motion along an `offset-path` (what `getBoundingClientRect()` reports). A 3D transform and a perspective count: the corners are projected, a child of an element that is not `preserve-3d` is flattened into it first, and a plane brought past the viewer's eye is mirrored, as Chrome does.

<a id="method-get-typewriter-count"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_typewriter_count() const

How many graphemes the element's text has, when it has a `-godot-typewriter`; 0 otherwise. A grapheme is what a reader counts as one character: a letter with its marks, an emoji sequence.

<a id="method-get-typewriter-revealed"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_typewriter_revealed() const

How many graphemes the typewriter has shown so far, in reading order (also for right to left and mixed text). Equals [`get_typewriter_count`](#method-get-typewriter-count) once it has finished or is skipped.

<a id="method-get-validation-message"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_validation_message() const

The message that says why the control is invalid, or an empty string when it is valid.

<a id="method-get-validity"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_validity() const

The validity state: the booleans `value_missing`, `type_mismatch`, `pattern_mismatch`, `too_long`, `too_short`, `range_underflow`, `range_overflow`, `step_mismatch`, `bad_input`, `custom_error` and `valid`.

<a id="method-get-video-player"></a>
### [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html) get_video_player() const

**Experimental:** this method may be changed or removed in future versions.

Returns the [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html) behind a `<video>`, for what the element does not offer (the audio bus, the stream itself). The page draws its texture; do not move or free it. Null when the audio server is not running.

<a id="method-get-virtual-range"></a>
### [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) get_virtual_range() const

For the scroll container of a list made with `bind:virtual`: the items that have rows built now, as the first index and one past the last. A window of 20 rows at the top of a list of 100,000 is `(0, 20)`. It is `(0, 0)` for an element that is not the container of a virtual list.

<a id="method-get-virtual-row"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) get_virtual_row(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

For the scroll container of a list made with `bind:virtual`: the element of the row for item `index`, or `null` when that item has no row built (it is out of the window) or this is not a virtual list's container. A row is rebound to another item as the list scrolls, so do not keep the element: ask again after a scroll.

<a id="method-has-attribute"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns `true` if the element has the attribute `name`, even if its value is empty. Attribute names are not case-sensitive.

<a id="method-has-class"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns `true` if the element's `class` attribute contains `class_name`.

<a id="method-has-ended"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_ended() const

Returns `true` once a `<video>` has played to its end (and does not `loop`). An `ended` event fires at that moment.

<a id="method-has-pointer-capture"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_pointer_capture(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html)) const

Returns `true` when this element has captured `pointer_id` (or has just asked to).

<a id="method-hide-popover"></a>
### void hide_popover()

Hides a showing popover, and the popovers opened from it above it first. Fires `beforetoggle` (not cancelable) and `toggle`, and gives the focus back to what had it before the popover showed, when it was inside.

<a id="method-insert-adjacent-html"></a>
### void insert_adjacent_html(position: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), html: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Parses `html` as a fragment and puts the result at one of four places around this element, as the DOM method of the same name does: `"beforebegin"` (as the previous sibling), `"afterbegin"` (as the first children), `"beforeend"` (as the last children) or `"afterend"` (as the next sibling). The position is not case sensitive. The fragment may be text and elements, and is parsed as the children of the element it goes into.

It is the cheap way to add to a long list or a log. Only the fragment is parsed, and only the nodes it makes are styled and laid out: nothing already in the page is read again, which [`inner_html`](#property-inner-html) on the parent (it replaces everything it holds) cannot say. One new line in a log of 5,000 costs what it does in a log of 250.

Prints an error and does nothing if `position` is none of the four, or if the position is before or after an element that has no parent element (the root). An empty `html` does nothing.

<a id="method-insert-before"></a>
### void insert_before(child: [HtmlElement](HTML-CSS-UI-Class-HtmlElement), reference: [HtmlElement](HTML-CSS-UI-Class-HtmlElement))

Inserts `child` as a child of this element, before `reference`. If `reference` is `null`, `child` becomes the last child. An element that already has a parent is moved. Prints an error and does nothing if `child` is not valid or belongs to another [HtmlView](HTML-CSS-UI-Class-HtmlView), if `reference` is not a child of this element, or if `child` is this element or one of its ancestors.

<a id="method-is-following"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_following() const

Returns whether [`follow`](#method-follow) keeps this element on something.

<a id="method-is-inert"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_inert() const

Whether the element is inert: it, or an ancestor, has the `inert` attribute, a modal dialog or [`HtmlView.inert`](HTML-CSS-UI-Class-HtmlView#property-inert) left it out, or its screen is below the top of an [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack).

<a id="method-is-modal"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_modal() const

Whether this is a `<dialog>` opened with [`show_modal`](#method-show-modal) (it matches `:modal`).

<a id="method-is-open"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_open() const

Whether this is a `<dialog>` with the `open` attribute.

<a id="method-is-paused"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_paused() const

Returns `true` when a `<video>` is not playing: it has not started, was paused, or has ended.

<a id="method-is-popover-open"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_popover_open() const

Whether this popover is showing (it matches `:popover-open`).

<a id="method-is-same"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_same(other: [HtmlElement](HTML-CSS-UI-Class-HtmlElement)) const

Returns `true` if `other` is the same element.

<a id="method-is-typewriter-running"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_typewriter_running() const

Whether the element has a `-godot-typewriter` that has not finished (it may be waiting, see [`is_typewriter_waiting`](#method-is-typewriter-waiting)).

<a id="method-is-typewriter-waiting"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_typewriter_waiting() const

Whether the typewriter has stopped at a `data-pause="input"` and waits for [`typewriter_continue`](#method-typewriter-continue) or [`typewriter_advance`](#method-typewriter-advance).

<a id="method-is-valid"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_valid() const

Returns `true` while the element still exists: its view is alive and it has not been removed, or replaced by [`inner_html`](#property-inner-html), [`text_content`](#property-text-content), a data binding or another page. An element made by [`HtmlView.create_element`](HTML-CSS-UI-Class-HtmlView#method-create-element) is valid before it is inserted.

<a id="method-load-state-machine"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) load_state_machine(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Makes the state machine `id` of the file the one a `<lottie>` plays, replacing (and stopping) the one that ran. It does not start; see [`state_machine_start`](#method-state-machine-start). `false` when the file has none of that name, or it is not one dotLottie can run (duplicate state names, a guard against an input that is not there and so on: the reason goes to the log). A machine is dotLottie's description of an interactive animation: states that play a marker, transitions that wait for input values or fired events, and interactions that read the pointer on named layers. It follows dotlottie-rs 0.1.x, as dotlottie-web plays it. While one runs it has the element's clock: `autoplay`, `loop`, `speed`, `segment` and `marker` stop applying until [`state_machine_stop`](#method-state-machine-stop) puts back what they said. The element's own mouse events feed it (the position over the picture, as drawn, is worked out from the box, undoing the scrolling and the CSS transforms of the element and everything above it), and it answers with the `statemachine*` events: `statemachinestart`, `statemachinestop`, `statemachinetransition` ([`HtmlEvent.old_state`](HTML-CSS-UI-Class-HtmlEvent#property-old-state), [`HtmlEvent.new_state`](HTML-CSS-UI-Class-HtmlEvent#property-new-state)), `statemachinestateenter` ([`HtmlEvent.new_state`](HTML-CSS-UI-Class-HtmlEvent#property-new-state)), `statemachinestateexit` ([`HtmlEvent.old_state`](HTML-CSS-UI-Class-HtmlEvent#property-old-state)), `statemachineinput` ([`HtmlEvent.input_name`](HTML-CSS-UI-Class-HtmlEvent#property-input-name), [`HtmlEvent.old_value`](HTML-CSS-UI-Class-HtmlEvent#property-old-value), [`HtmlEvent.new_value`](HTML-CSS-UI-Class-HtmlEvent#property-new-value)), `statemachinefired`, `statemachinecustom`, `statemachineerror` and `statemachineinternal` ([`HtmlEvent.message`](HTML-CSS-UI-Class-HtmlEvent#property-message)).

<a id="method-load-state-machine-data"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) load_state_machine_data(json: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

The same for a definition written out as JSON text, the format of a dotLottie `s/<id>.json`.

<a id="method-matches"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) matches(selector: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns `true` if the element matches the CSS selector `selector`. Prints an error and returns `false` if `selector` is not a valid selector.

<a id="method-notify-bound-changed"></a>
### void notify_bound_changed(attribute: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Announces that this element's own script changed, in place, data that the page handed it with `bind:attr.name` (or `name="{{ }}"`) on this element: a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) or [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) the component edits in place. What that binding reads is marked changed, so the other bindings of the page that read the same data update (and a debug build does not warn about a change that was not announced). `attribute` is the attribute's name; empty means every attribute binding on this element. Unlike [`notify_changed`](#method-notify-changed), which is about this element's own model, this is about the data it was given by the page around it. The `ui-tree` component of the game UI kit calls it after it expands a node, checks a node or edits a cell, so a game that binds `nodes` to its own list has nothing to do.

<a id="method-notify-changed"></a>
### void notify_changed(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Like [`HtmlView.notify_changed`](HTML-CSS-UI-Class-HtmlView#method-notify-changed) for the bindings that read this element's model: the object set with [`model`](#property-model), or the script object of a component element. `path` is relative to that model.

<a id="method-notify-list-changed"></a>
### void notify_list_changed(path: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Like [`HtmlView.notify_list_changed`](HTML-CSS-UI-Class-HtmlView#method-notify-list-changed) for the bindings that read this element's model: the object set with [`model`](#property-model), or the script object of a component element. `path` is relative to that model.

<a id="method-on-draw"></a>
### void on_draw(callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html))

**Experimental:** this method may be changed or removed in future versions.

Draws inside this element: `callback` is called with one argument, an [HtmlDrawContext](HTML-CSS-UI-Class-HtmlDrawContext) that has [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html)'s `draw_*` calls, and what it draws is part of the page: over the element's background, under its border, text and children, in the page's stacking order, under the clips of the elements around it and in their layers. The origin is the top left of the element's border box. The callback is called when the page paints this element (the first time, after [`queue_draw`](#method-queue-draw), and again when the element moves, resizes or restyles). It draws what the state of the script is then, as `_draw()` does, and does not change the page. Pass an empty [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) to take the drawing away. A view that has an element with a callback cannot be reused with [`HtmlView.release_to_pool`](HTML-CSS-UI-Class-HtmlView#method-release-to-pool). A `<godot-slot>` is the way to put a whole Control in the page; this is for drawing that must sit in the page's own order and clips.

<a id="method-override-state-machine-state"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) override_state_machine_state(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tick: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Moves the machine to a state at once, with no transition and no guard looked at; with `tick` it then looks for a transition out of it.

<a id="method-pause"></a>
### void pause()

Pauses a `<video>` or `<lottie>`. Fires a `pause` event.

<a id="method-play"></a>
### void play()

Starts, or resumes, a `<video>` or `<lottie>` (one that has finished starts again). Does nothing when nothing is loaded (see `src`). Fires a `play` event.

<a id="method-play-effect"></a>
### [CanvasItemMotion](https://docs.godotengine.org/en/stable/classes/class_canvasitemmotion.html) play_effect(effect: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {})

Plays a short effect on this element: `"bounce"`, `"pop"`, `"shake"`, `"pulse"`, `"flash"`, or one added with `CanvasItemMotion.register_effect`.

`options` can have `duration` and `delay` in milliseconds (or strings such as `"0.5s"`), `strength` (default `1.0`), `direction` (a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) for bounce and shake) and `repeat` (how many times, `0` until cancelled).

The effect is added to the element's own transform and filter, so it is never left displaced, also when it plays again before it ended.

Playing the same effect again starts it over, and the first one ends with `CanvasItemMotion.finished` `false`. Different effects add up.

If the player asked the system for less motion, only `"flash"` plays.

<a id="method-play-sound"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) play_sound(event: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Old name of [`play_ui_sound_for`](#method-play-ui-sound-for).

<a id="method-play-ui-sound-for"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) play_ui_sound_for(event: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Plays this element's `-godot-sound-``event` sound: `event` is `"hover"`, `"press"`, `"focus"`, `"open"`, `"close"`, `"change"`, `"drag"`, `"drop"` `"error"` or `"type"`. Returns `true` when the element has a sound for it. Like [`HtmlView.play_ui_sound`](HTML-CSS-UI-Class-HtmlView#method-play-ui-sound) it ignores the rate limit.

<a id="method-post-pointer-event"></a>
### void post_pointer_event(kind: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Tells the state machine of a `<lottie>` the pointer did something at `position`, in the view's coordinates (like a mouse event's): `kind` is `"down"`, `"up"`, `"move"`, `"enter"`, `"exit"` or `"click"`. Real mouse events do this by themselves; this is for scripts and tests. An interaction with a `layerName` reacts when the position is inside that layer's bounding box as it is drawn.

<a id="method-query-selector"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement) query_selector(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The first descendant matching the selector, or `null`.

The markup of a confined mod (see [HtmlMod](HTML-CSS-UI-Class-HtmlMod)) is searched only when the element is the mod's component element or part of that markup, or the caller is the mod's own script.

<a id="method-query-selector-all"></a>
### [HtmlElement](HTML-CSS-UI-Class-HtmlElement)[] query_selector_all(selectors: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Returns every descendant element that matches the CSS selector `selectors`, in document order, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [HtmlElement](HTML-CSS-UI-Class-HtmlElement). The array is empty if none match. Prints an error and returns an empty array if `selectors` is not a valid selector.

The markup of a confined mod (see [HtmlMod](HTML-CSS-UI-Class-HtmlMod)) is searched only when the element is the mod's component element or part of that markup, or the caller is the mod's own script.

<a id="method-queue-draw"></a>
### void queue_draw()

**Experimental:** this method may be changed or removed in future versions.

Old name of [`queue_redraw`](#method-queue-redraw).

<a id="method-queue-redraw"></a>
### void queue_redraw()

Asks for the callback of [`on_draw`](#method-on-draw) to be called again at the next update, for a changed state, as `CanvasItem.queue_redraw` does. Only this element's part of the page is built again, but the painter records it together with the elements next to it that it keeps in one group, so a callback may also be called when a neighbour asked, and must draw the same picture for the same state. Does nothing when the element has no callback.

<a id="method-release-pointer-capture"></a>
### void release_pointer_capture(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Ends this element's capture of `pointer_id`.

<a id="method-remove"></a>
### void remove()

Takes the element and its descendants out of the document, as `remove()` does in a browser. The handle stays valid and [`append_child`](#method-append-child) or [`insert_before`](#method-insert-before) can put the element back. It is destroyed when the last handle to it or to one of its descendants is gone (at the end of the frame).

A component in it has `_removed` called now, and a new script instance with `_ready` when it is put back. Bindings of a removed element stay live until it is destroyed. To destroy an element's content at once, set [`inner_html`](#property-inner-html) on its parent.

<a id="method-remove-attribute"></a>
### void remove_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes the attribute `name` from the element. Does nothing if the element has no such attribute. Attribute names are not case-sensitive.

<a id="method-remove-class"></a>
### void remove_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes `class_name` from the element's `class` attribute. Does nothing if the element does not have that class.

<a id="method-remove-event-listener"></a>
### void remove_event_listener(type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), callback: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), capture: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Removes a listener that was added with [`add_event_listener`](#method-add-event-listener). `type`, `callback`, and `capture` must be the same as when it was added. Does nothing if there is no such listener.

<a id="method-report-validity"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) report_validity()

Like [`check_validity`](#method-check-validity), and focuses the first invalid control and shows its message in a bubble under it (the `::-godot-validation-bubble` part).

<a id="method-request-submit"></a>
### void request_submit()

Submits the form as a submit button would: not while a control is invalid (the first one is shown instead), otherwise by firing `submit`.

<a id="method-reset-form"></a>
### void reset_form()

Fires `reset` on the form and, unless it is canceled, puts the values, the checked state and the selection of its controls back to what they were when the page loaded.

<a id="method-reset-state-machine-input"></a>
### void reset_state_machine_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Puts a Numeric, String or Boolean input back to the value the definition gave it.

<a id="method-scroll-by"></a>
### void scroll_by(delta: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0)

**Experimental:** this method may be changed or removed in future versions.

Scrolls by `delta` from where the container is going, so two smooth calls add up.

<a id="method-scroll-into-view"></a>
### void scroll_into_view()

Scrolls the containers around the element until it is visible.

<a id="method-scroll-to"></a>
### void scroll_to(position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), behavior: [ScrollBehavior](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior) = 0)

**Experimental:** this method may be changed or removed in future versions.

Scrolls this scroll container to `position` (the document, for `html` and `body`), instantly or with an animation (see [`HtmlView.ScrollBehavior`](HTML-CSS-UI-Class-HtmlView#enum-scrollbehavior)). A container with `scroll-snap-type` ends on a snap position. `scroll` fires as it moves and `scrollend` when it is over.

<a id="method-scroll-to-index"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) scroll_to_index(index: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), align: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "start")

For the scroll container of a list made with `bind:virtual`: scrolls so that item `index` is in view, and builds the rows around it before returning. `align` is `"start"` (the item at the top), `"center"`, `"end"` or `"nearest"` (the least scroll that shows it). Returns `false` when this is not the container of a virtual list or `index` is outside the list. A plain [`scroll_to`](#method-scroll-to) works too, but it needs the row height; this one knows it. Pair it with [`get_virtual_row`](#method-get-virtual-row) to focus the row afterwards.

<a id="method-set-attribute"></a>
### void set_attribute(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets the attribute `name` to `value`, adding it if the element does not have it. Attribute names are not case-sensitive. The element's style, its component, and its `bind:` bindings react to the change.

<a id="method-set-canvas-texture"></a>
### void set_canvas_texture(texture: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html))

**Experimental:** this method may be changed or removed in future versions.

Makes a `<canvas>` show `texture`, live: a [ViewportTexture](https://docs.godotengine.org/en/stable/classes/class_viewporttexture.html), an [ImageTexture](https://docs.godotengine.org/en/stable/classes/class_imagetexture.html) or anything else that is a [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html). The canvas is sized like a replaced element: its `width` and `height` attributes, else the texture's size, else 300x150; `object-fit` and `object-position` apply. Pass `null` to empty it. Only valid on a `<canvas>`.

<a id="method-set-canvas-viewport"></a>
### void set_canvas_viewport(viewport: [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html), resize_to_box: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Makes a `<canvas>` show what a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) renders (a live 3D scene, a minimap). The viewport is not owned by the page: add it to the scene tree somewhere and set its `SubViewport.render_target_update_mode` to `SubViewport.UPDATE_ALWAYS`. Without `width` and `height` attributes the canvas takes the viewport's size.

<a id="method-set-current-frame"></a>
### void set_current_frame(frame: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Old name of [`frame`](#property-frame).

<a id="method-set-custom-validity"></a>
### void set_custom_validity(message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Makes the control invalid with `message`, until it is set to an empty string.

<a id="method-set-files"></a>
### void set_files(paths: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), emit_events: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true)

Chooses `paths` in an `input type="file"`, as if the player had picked them: the field shows the file name (or the count), and `input` and `change` are dispatched when `emit_events` is `true`. This is how a page's own chooser answers [`HtmlView.file_dialog_requested`](HTML-CSS-UI-Class-HtmlView#signal-file-dialog-requested); dropping files on the field does the same. For a field with `file-mode="save"` or `file-mode="folder"` (`webkitdirectory`) the one path is the file to write or the folder. A path outside [`HtmlView.allowed_roots`](HTML-CSS-UI-Class-HtmlView#property-allowed-roots) is refused (and left out of `paths`) when the view is [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox)ed; if none is left the field is unchanged.

<a id="method-set-marker"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) set_marker(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Plays only the part of the animation a marker names (the `marker` attribute, set from script here) and goes back to its start. Returns `false` when the animation has no marker of that name or none is loaded. See [`get_markers`](#method-get-markers).

<a id="method-set-pointer-capture"></a>
### void set_pointer_capture(pointer_id: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Sends the pointer events (and the mouse events of the mouse) of `pointer_id` to this element until the pointer is released, wherever the pointer goes: the way to build a slider thumb or a joystick. Call it from a `pointerdown` listener. `gotpointercapture` follows; `lostpointercapture` when the pointer lifts or [`release_pointer_capture`](#method-release-pointer-capture) is called. A touch is captured by the element it lands on without asking. The pointer must be down: the mouse has id 1 and a touch 2 plus its finger index.

<a id="method-set-scroll-offset"></a>
### void set_scroll_offset(offset: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

Scrolls a scroll container so that [`get_scroll_offset`](#method-get-scroll-offset) is `offset`, at once. It is held to the scrollable range.

<a id="method-set-segment"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) set_segment(begin: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), end: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

**Experimental:** this method may be changed or removed in future versions.

Plays only the frames from `begin` to `end` of the animation of a `<lottie>` (or an `<img>` of a `.json` Lottie file) and goes back to the start of that part. An `end` at or before `begin` means the rest of the animation. Returns `false` when no animation is loaded.

<a id="method-set-selection-range"></a>
### void set_selection_range(start: [int](https://docs.godotengine.org/en/stable/classes/class_int.html), end: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

Selects the characters from `start` to `end` of a text field and puts the caret at `end`.

<a id="method-set-shader-parameter"></a>
### void set_shader_parameter(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

**Experimental:** this method may be changed or removed in future versions.

Sets a uniform of the shader this element draws with through the CSS property `-godot-material` or `-godot-effect` (the uniforms of an effect are `radius` and `glow_color` for `glow`, `progress` and `edge_color` for `dissolve`, `position` and `shine_color` for `shine`, `amount` for `colorize` and `strength` for `crt`), through `filter: url(...)` or `filter: shader(...)` with a shader or a ShaderMaterial, or through `background-image: shader(...)`. The value wins over the same uniform set by `-godot-shader-params`, by the arguments of `shader()`, by the element's `--shader-*` custom properties and by the material resource. A [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) works for a sampler uniform. Passing `null` takes the script's value back, and the CSS or resource value applies again. Does nothing when the element has none of those.

<a id="method-set-state-machine-input"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) set_state_machine_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

Sets an input of the state machine and looks for a transition. A number sets a Numeric input, a [bool] a Boolean one, a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) a String one. `false` when no input of that name and type exists. Fires `statemachineinput` when the value changes.

<a id="method-set-state-machine-open-url-policy"></a>
### void set_state_machine_open_url_policy(whitelist: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), require_user_interaction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true)

Which URLs an `OpenUrl` action of the state machine may open: `"*"` for any, or patterns such as `"*.example.com/*"`. Nothing is allowed until a list is given. With `require_user_interaction` it only opens after a press or a click. An allowed address is opened with `OS.shell_open`, as dotlottie-web calls `window.open` in a browser, and then no event is made; only `http`, `https` and `mailto` addresses are opened, and any other is reported as a `statemachineinternal` event ([`HtmlEvent.message`](HTML-CSS-UI-Class-HtmlEvent#property-message) is `"OpenUrl: <url>"`) for the page to deal with. The action's target is not used.

<a id="method-set-style"></a>
### void set_style(property: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Sets an inline style property, spelled as in CSS (`"background-color"`, or a custom property such as `"--hp"`); an empty `value` removes it. `value` is a CSS value as text (`"40%"`, `"rgb(255 0 0 / 50%)"`); a number needs its unit, so `"40"` is not a width. A property the engine does not have, or a value it cannot parse, is ignored as `CSSStyleDeclaration.setProperty()` ignores it, and the style keeps what it had; it prints one warning for each property and value (naming the call, and the property that was probably meant, so `"backgroundColor"` points to `"background-color"`) and is listed by [`HtmlView.get_css_warnings`](HTML-CSS-UI-Class-HtmlView#method-get-css-warnings) with `"source": "script"`. Reading it back with [`get_style`](#method-get-style) answers what was written, and [`get_computed_style`](#method-get-computed-style) what the cascade made of it.

<a id="method-show"></a>
### void show()

Opens a `<dialog>` in place (sets `open`) and focuses its first `autofocus` element, else its first focusable one. The rest of the page stays live.

<a id="method-show-modal"></a>
### void show_modal()

Opens a `<dialog>` as a modal: everything outside it becomes inert (no focus, no hit testing, no events; `:-godot-inert` matches, so a rule can dim it), Tab and the D-pad stay inside (the dialog wraps by default), and Escape, `ui_cancel` and the back button close it. Modals stack: the last one opened is the active one. Modal dialogs are `position: fixed` with a very high `z-index` rather than in a top layer, so one inside an element with a `transform` or `opacity` is clipped and ordered by that element.

<a id="method-show-popover"></a>
### void show_popover(source: [HtmlElement](HTML-CSS-UI-Class-HtmlElement) = null)

Shows an element that has the `popover` attribute in the top layer, above the page whatever its ancestors clip, transform or stack. It fires a cancelable `beforetoggle` ([`HtmlEvent.old_state`](HTML-CSS-UI-Class-HtmlEvent#property-old-state) `"closed"`, [`HtmlEvent.new_state`](HTML-CSS-UI-Class-HtmlEvent#property-new-state) `"open"`), closes the `auto` popovers it is not nested in, focuses its `autofocus` element, and fires `toggle` at the start of the next update. `source` is the element that invoked it (what a `popovertarget` button is): it keeps the popover open when it is inside another popover, and is the popover's implicit anchor for `position-area` (and for `anchor()` with `position-anchor: auto`). Does nothing when the popover is already showing.

<a id="method-start-state-machine"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) start_state_machine()

Starts the loaded state machine: the animation takes the first state's settings and the machine takes the clock. Fires `statemachinestart` and the enter events of the first state. The `state-machine` attribute does this by itself when the file has loaded.

<a id="method-state-machine-fire"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) state_machine_fire(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Old name of [`fire_state_machine_event`](#method-fire-state-machine-event).

<a id="method-state-machine-get-input"></a>
### [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) state_machine_get_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

**Experimental:** this method may be changed or removed in future versions.

Old name of [`get_state_machine_input`](#method-get-state-machine-input).

<a id="method-state-machine-load"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) state_machine_load(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Old name of [`load_state_machine`](#method-load-state-machine).

<a id="method-state-machine-load-data"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) state_machine_load_data(json: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Old name of [`load_state_machine_data`](#method-load-state-machine-data).

<a id="method-state-machine-override-state"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) state_machine_override_state(state: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tick: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

**Experimental:** this method may be changed or removed in future versions.

Old name of [`override_state_machine_state`](#method-override-state-machine-state).

<a id="method-state-machine-post-pointer"></a>
### void state_machine_post_pointer(kind: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))

**Experimental:** this method may be changed or removed in future versions.

Old name of [`post_pointer_event`](#method-post-pointer-event).

<a id="method-state-machine-reset-input"></a>
### void state_machine_reset_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

**Experimental:** this method may be changed or removed in future versions.

Old name of [`reset_state_machine_input`](#method-reset-state-machine-input).

<a id="method-state-machine-set-input"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) state_machine_set_input(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), value: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html))

**Experimental:** this method may be changed or removed in future versions.

Old name of [`set_state_machine_input`](#method-set-state-machine-input).

<a id="method-state-machine-set-open-url-policy"></a>
### void state_machine_set_open_url_policy(whitelist: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), require_user_interaction: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true)

**Experimental:** this method may be changed or removed in future versions.

Old name of [`set_state_machine_open_url_policy`](#method-set-state-machine-open-url-policy).

<a id="method-state-machine-start"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) state_machine_start()

**Experimental:** this method may be changed or removed in future versions.

Old name of [`start_state_machine`](#method-start-state-machine).

<a id="method-state-machine-stop"></a>
### void state_machine_stop()

**Experimental:** this method may be changed or removed in future versions.

Old name of [`stop_state_machine`](#method-stop-state-machine).

<a id="method-stop-following"></a>
### void stop_following()

Ends [`follow`](#method-follow). The element stays where it is.

<a id="method-stop-state-machine"></a>
### void stop_state_machine()

Stops the state machine and puts back the loop, speed, mode and segment the element had. Fires `statemachinestop`.

<a id="method-toggle-class"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) toggle_class(class_name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), force: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null)

Toggles a class, or forces it on or off. Returns whether the class is now present.

<a id="method-toggle-popover"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) toggle_popover(force: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) = null, source: [HtmlElement](HTML-CSS-UI-Class-HtmlElement) = null)

Shows the popover when it is hidden and hides it when it is showing. With `force` `true` it only shows, with `false` it only hides. Returns whether it is showing afterwards.

<a id="method-translate-to"></a>
### [CanvasItemMotion](https://docs.godotengine.org/en/stable/classes/class_canvasitemmotion.html) translate_to(target: [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {})

Moves this element to `target` over a moment: another element, in this or any other [HtmlView](HTML-CSS-UI-Class-HtmlView), a [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html), a [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) as the camera sees it, or a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) in the canvas the view is in. A target that moves is followed to the end. One that goes away is where it last was.

```
# Fly the coins to the counter, which goes up as each arrives.
shop.translate_to(counter, { "count": 10, "stagger": 50, "spread": 40, "on_land": func(_i): money += 1 })
```

`options` can have:

- `duration`: in milliseconds (`500`), or as a string such as `"0.5s"`. The default is `500`.
- `delay`: the time before it starts.
- `easing`: a CSS easing (`"linear"`, `"ease-in"`, `"cubic-bezier(0.2, 0, 0, 1)"`), a [Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html) transition such as `"ease-out-back"` or `"ease-in-quad"`, a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html), or a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) from `0.0`-`1.0` to a position on the way. The default is `"ease-in-out"`.
- `arc`: how far the path bends, in pixels. Positive bends up.
- `scale`, `rotation` (radians) and `opacity`: what it has changed to when it arrives, relative to how it is now.
- `from`: a position or a thing to start from instead.
- `clone`: `true` moves a picture of it, above everything else in the window, and leaves the original alone. The picture takes no input and goes away when it arrives. It goes on even if the original is freed.
- `count`: several pictures (up to 256), `stagger` milliseconds apart, each straying up to `spread` pixels from the path.
- `on_land`: a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) called as each arrives, with its number.

Without `clone` it moves by its `translate` property, so its place in the layout stays.

If the player asked the system for less motion, it arrives in the next frame, without flying.

<a id="method-typewriter-advance"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) typewriter_advance()

The player's accept, for a dialogue: goes on if the typewriter waits for input, otherwise shows the rest of the text at once (also past later waits). Returns `true` when it did one of those, `false` when the text was already whole, so the game can go to its next line. When a typewriter nested in this one is typing, the press is its: it shows its text (or goes on at its wait) and this one goes on after it.

<a id="method-typewriter-continue"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) typewriter_continue()

Lets a typewriter that waits at a `data-pause="input"` go on. Returns `true` when it was waiting.

<a id="method-typewriter-restart"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) typewriter_restart()

Starts the element's `-godot-typewriter` (and the clock of its `-godot-text-effect`, so fade-in and pop play again) from the beginning. Changing the element's text does the same by itself. Returns `false` when the element has neither.

<a id="method-typewriter-skip"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) typewriter_skip()

Shows all of the text at once, including what lies behind a wait for input, and sends `typewriterend` with the key `"skipped"`. Returns `false` when the typewriter was not running.

<a id="method-update-canvas"></a>
### void update_canvas()

**Experimental:** this method may be changed or removed in future versions.

Uploads the changes made to the [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) from [`get_canvas_image`](#method-get-canvas-image) so the canvas shows them.

<a id="method-will-validate"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) will_validate() const

Whether the constraints apply to this element: not disabled, not hidden, not a button, not read-only.

---
*Generated from `modules/html_ui/doc_classes/HtmlElement.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
