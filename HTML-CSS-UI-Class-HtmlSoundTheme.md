**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

**Experimental:** this class may be changed or removed in future versions.

The named sounds an [HtmlView](HTML-CSS-UI-Class-HtmlView) plays for hover, press, focus, dialogs, value changes, drags and errors.

## Description

A style sheet says *when* a sound plays and which one: `button { -godot-sound-hover: tick; -godot-sound-press: click }`. A sound theme says what `tick` and `click` are. Assign one to [`HtmlView.sound_theme`](HTML-CSS-UI-Class-HtmlView#property-sound-theme), or set it for every view with the project setting `html_ui/audio/sound_theme`. A view's theme is asked first; a name it does not have is looked up in the project's. A `url(res://sounds/tick.ogg)` value skips the theme.

The sounds play on the bus named by [`bus`](#property-bus), the view's [`HtmlView.sound_bus`](HTML-CSS-UI-Class-HtmlView#property-sound-bus) or the project setting `html_ui/audio/bus` (`"UI"` by default, `Master` if the project has no such bus), so a settings screen can offer a UI volume slider. They are played with [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html), which on a web export uses the Sample driver like any other sound.

The same sound is not started again within [`min_interval`](#property-min-interval), and no more than [`max_polyphony`](#property-max-polyphony) copies of it overlap, so a held D-pad or a pointer swept over a row of buttons does not machine-gun.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) | [bus](#property-bus) | `&""` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_polyphony](#property-max-polyphony) | `2` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [min_interval](#property-min-interval) | `80.0` |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [sounds](#property-sounds) | `{}` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [volume_db](#property-volume-db) | `0.0` |

## Methods

| Returns | Method |
| --- | --- |
| [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme) | [get_active](#method-get-active)() static |
| [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme) | [get_default](#method-get-default)() static |
| [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) | [get_sound](#method-get-sound)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_sound_names](#method-get-sound-names)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [has_sound](#method-has-sound)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| void | [remove_sound](#method-remove-sound)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_sound](#method-set-sound)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), stream: [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html)) |

## Property Descriptions

<a id="property-bus"></a>
### bus: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) = `&""`

Accessors: `set_bus(value)`, `get_bus()`

The bus the theme's sounds play on, when the view sets none and the project has a bus of that name. Empty uses the project setting `html_ui/audio/bus`.

<a id="property-max-polyphony"></a>
### max_polyphony: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = `2`

Accessors: `set_max_polyphony(value)`, `get_max_polyphony()`

How many copies of one sound may play at the same time; a request past that is dropped.

<a id="property-min-interval"></a>
### min_interval: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `80.0`

Accessors: `set_min_interval(value)`, `get_min_interval()`

The shortest time, in milliseconds, between two plays of the same sound. A request sooner than that is dropped.

<a id="property-sounds"></a>
### sounds: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = `{}`

Accessors: `set_sounds(value)`, `get_sounds()`

Sound names to [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html)s (or to paths of them).

<a id="property-volume-db"></a>
### volume_db: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.0`

Accessors: `set_volume_db(value)`, `get_volume_db()`

Gain added to every sound the theme plays, in decibels.

## Method Descriptions

<a id="method-get-active"></a>
### [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme) get_active() static

The theme the project setting `html_ui/audio/sound_theme` names, or `null`.

<a id="method-get-default"></a>
### [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme) get_default() static

Old name of [`get_active`](#method-get-active).

<a id="method-get-sound"></a>
### [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) get_sound(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The stream named `name`, or `null`. A name whose value is a path is loaded when asked for.

<a id="method-get-sound-names"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_sound_names() const

The names in the theme.

<a id="method-has-sound"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) has_sound(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

Whether the theme has a sound named `name`.

<a id="method-remove-sound"></a>
### void remove_sound(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes the sound named `name`.

<a id="method-set-sound"></a>
### void set_sound(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), stream: [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html))

Names `stream` `name`; `null` removes it.

---
*Generated from `modules/html_ui/doc_classes/HtmlSoundTheme.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
