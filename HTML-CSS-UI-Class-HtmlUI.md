**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

What the HTML UI shares between all views: formatting for the locale, fonts, hyphenation and the input device.

## Description

A singleton. It holds the settings and helpers that are not about one [HtmlView](HTML-CSS-UI-Class-HtmlView): the `format_*` calls that pages also use in their bindings, the fallback and emoji fonts, hyphenation dictionaries, and which input device the player used last.

## Methods

| Returns | Method |
| --- | --- |
| void | [clear_fallback_fonts](#method-clear-fallback-fonts)() |
| void | [clear_hyphenation_dictionaries](#method-clear-hyphenation-dictionaries)() |
| void | [ensure_input_actions](#method-ensure-input-actions)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_currency](#method-format-currency)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), currency: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "symbol", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_date](#method-format-date)(unix_time: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "medium", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_number](#method-format-number)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_percent](#method-format-percent)(fraction: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [format_relative_time](#method-format-relative-time)(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), unit: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "long", numeric: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "always", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const |
| [GamepadFamily](HTML-CSS-UI-Class-HtmlUI#enum-gamepadfamily) | [get_gamepad_family](#method-get-gamepad-family)() const |
| [InputDevice](HTML-CSS-UI-Class-HtmlUI#enum-inputdevice) | [get_input_device](#method-get-input-device)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_input_device_locked](#method-is-input-device-locked)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_system_fonts_enabled](#method-is-system-fonts-enabled)() const |
| void | [set_emoji_font](#method-set-emoji-font)(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)) |
| void | [set_fallback_fonts](#method-set-fallback-fonts)(fonts: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)[], language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") |
| void | [set_hyphenation_dictionary](#method-set-hyphenation-dictionary)(language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), patterns: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [set_input_device](#method-set-input-device)(device: [InputDevice](HTML-CSS-UI-Class-HtmlUI#enum-inputdevice), gamepad_family: [GamepadFamily](HTML-CSS-UI-Class-HtmlUI#enum-gamepadfamily) = 0) |
| void | [set_input_device_locked](#method-set-input-device-locked)(locked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |
| void | [set_system_fonts_enabled](#method-set-system-fonts-enabled)(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)) |

## Signals

<a id="signal-input-device-changed"></a>
### input_device_changed(device: [InputDevice](HTML-CSS-UI-Class-HtmlUI#enum-inputdevice), gamepad_family: [GamepadFamily](HTML-CSS-UI-Class-HtmlUI#enum-gamepadfamily))

Emitted when the player changes to another kind of device, or to a gamepad of another family.

## Enumerations

<a id="enum-inputdevice"></a>
### enum InputDevice

<a id="constant-input-device-keyboard"></a>
- **INPUT_DEVICE_KEYBOARD** = `0`  
  Keyboard and mouse.
<a id="constant-input-device-gamepad"></a>
- **INPUT_DEVICE_GAMEPAD** = `1`  
  A gamepad.
<a id="constant-input-device-touch"></a>
- **INPUT_DEVICE_TOUCH** = `2`  
  A touch screen.

<a id="enum-gamepadfamily"></a>
### enum GamepadFamily

<a id="constant-gamepad-family-generic"></a>
- **GAMEPAD_FAMILY_GENERIC** = `0`  
  A gamepad of no known family, or no gamepad.
<a id="constant-gamepad-family-xbox"></a>
- **GAMEPAD_FAMILY_XBOX** = `1`  
  An Xbox gamepad.
<a id="constant-gamepad-family-playstation"></a>
- **GAMEPAD_FAMILY_PLAYSTATION** = `2`  
  A PlayStation gamepad.
<a id="constant-gamepad-family-switch"></a>
- **GAMEPAD_FAMILY_SWITCH** = `3`  
  A Nintendo Switch gamepad.

## Method Descriptions

<a id="method-clear-fallback-fonts"></a>
### void clear_fallback_fonts()

Forgets every list set by [`set_fallback_fonts`](#method-set-fallback-fonts) and by the project settings, and the face set by [`set_emoji_font`](#method-set-emoji-font) (the face built in with `html_ui_emoji_font=yes`, when the engine has one, comes back).

<a id="method-clear-hyphenation-dictionaries"></a>
### void clear_hyphenation_dictionaries()

Forgets every dictionary registered with [`set_hyphenation_dictionary`](#method-set-hyphenation-dictionary) and read from the project setting; the built-in English ones stay.

<a id="method-ensure-input-actions"></a>
### void ensure_input_actions()

Adds the `html_ui_scroll_left/right/up/down` (right stick) and `html_ui_cursor_left/right/up/down` (left stick) actions to the [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) when it lacks them. A view does it when it enters the tree. They are ordinary actions: rebind them, or change their dead zone, in the project's Input Map.

<a id="method-format-currency"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_currency(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), currency: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "symbol", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const

Writes an amount of money the way `Intl.NumberFormat` does with `style: "currency"`. `currency` is an ISO 4217 code (`"USD"`, `"EUR"`, `"JPY"` ...). `style` is `"symbol"` (`$1,234.50`, `1.234,50 €`, `R$ 1.234,50`; the local symbol where the locale's own currency is meant, so `$` for Canadian dollars in `en_CA` and `CA$` elsewhere), `"narrow"` (`$` for every dollar), `"code"` (`USD 1,234.50`), `"name"` (`1,234.50 US dollars`; English names in every locale) or `"accounting"` (negative amounts in parentheses in English, Japanese, Chinese, Korean, Hindi and Thai). The number of decimals is the currency's (none for yen and won, three for the Kuwaiti dinar), the digits and separators are the locale's, and the symbol goes where the locale puts it. A currency this build has no data for is written as its code. Binding expressions can call it, as `format_currency(price, "EUR")`.

<a id="method-format-date"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_date(unix_time: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "medium", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const

Writes a time stamp in the local time zone. `unix_time` is in seconds, unlike the other times of the HTML UI, which are milliseconds: Unix time counts seconds, so the value of `Time.get_unix_time_from_system` or `FileAccess.get_modified_time` goes in as it is. `style` is `"short"` (`12/12/2026`, `12.12.2026`, `2026/12/12`), `"medium"` (`12 Dec 2026`), `"long"`, `"iso"`, `"time"` or `"datetime"`. Month names, `AM` and `PM` are looked up in the translation catalog (message contexts `month` and `time`), so a project translates them like any other text. In a binding, call it as `format_date(stamp, "long")`.

<a id="method-format-number"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_number(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = -1, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const

Writes `value` with the group and decimal separators and the digits of `locale` (the project's locale when empty): `1,234.5`, `1.234,5`, `12,34,567` in India, Arabic-Indic digits for `ar`. `decimals` `-1` keeps the value's own decimals. Binding expressions can call it, as `format_number(score)`, and are evaluated again when the locale changes.

<a id="method-format-percent"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_percent(fraction: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), decimals: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 0, locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const

Writes `fraction * 100` and a percent sign the way `locale` does (`26%`, `26 %` in German and French).

<a id="method-format-relative-time"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) format_relative_time(value: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), unit: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), style: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "long", numeric: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "always", locale: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") const

Writes a distance in time the way `Intl.RelativeTimeFormat` does: `format_relative_time(-3, "day")` is `3 days ago`, `format_relative_time(2, "hour")` is `in 2 hours`. A negative `value` is in the past. `unit` is `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter` or `year` (plural spellings too). `style` is `"long"`, `"short"` (`in 3 hr.`) or `"narrow"` (`in 3h`); a language with no short or narrow names writes its long ones. `numeric` `"auto"` writes `yesterday`, `tomorrow`, `next year`, `now` ... where the language has a word for it. English, German, French, Spanish, Italian, Portuguese, Dutch, Russian, Japanese, Chinese and Korean have their own words; any other locale writes English with its own digits. Binding expressions can call it.

<a id="method-get-gamepad-family"></a>
### [GamepadFamily](HTML-CSS-UI-Class-HtmlUI#enum-gamepadfamily) get_gamepad_family() const

Returns the family of the gamepad the player used last, which picks its glyphs.

<a id="method-get-input-device"></a>
### [InputDevice](HTML-CSS-UI-Class-HtmlUI#enum-inputdevice) get_input_device() const

Returns the kind of device the player used last, which decides the glyphs `<godot-input>` draws and the `input()` media feature. See [`input_device_changed`](#signal-input-device-changed).

<a id="method-is-input-device-locked"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_input_device_locked() const

Returns `true` while the device in use is held by [`set_input_device_locked`](#method-set-input-device-locked).

<a id="method-is-system-fonts-enabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_system_fonts_enabled() const

Whether pages use the platform's fonts: the setting is on and the platform has any (always false in a web export).

<a id="method-set-emoji-font"></a>
### void set_emoji_font(font: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html))

Sets the color emoji face (the project setting `html_ui/text/emoji_font` is its path); `null` forgets it. Emoji presentation text (an emoji character that is emoji by default, one followed by U+FE0F, a keycap, a flag, a skin tone or a ZWJ sequence) is drawn by a color font only, never by a text font that happens to have the character: the face given here, or on a desktop the platform's own emoji font (Noto Color Emoji, Apple Color Emoji, Segoe UI Emoji). A web export has no system fonts, so without this face emoji text falls back to monochrome glyphs from the page's fonts where they have the character and to a box with its code point where they do not. A bitmap or COLR color font such as Noto Color Emoji works; it is tried after every other fallback face, so characters the page's fonts have stay in the page's font. An engine built with the scons option `html_ui_emoji_font=yes` (off by default, about 10 MB) carries Noto Color Emoji as this face until the project setting or this method names another; `null` then leaves emoji with no face.

<a id="method-set-fallback-fonts"></a>
### void set_fallback_fonts(fonts: [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)[], language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "")

Sets the fonts that draw the glyphs the page's own fonts lack, such as CJK, Arabic, Hebrew, Thai and the Indic scripts. With an empty `language` it is the list for all text; with `"ja"`, `"zh-Hans"`, `"zh-Hant"`, `"ko"` and so on, the fonts to try first for text in that language (from `lang` on the element or an ancestor), which is how the same Han character gets the Japanese or the Chinese form. The project settings `html_ui/text/fallback_fonts` and `html_ui/text/fallback_fonts_by_language` give the same lists as font paths. A web export has no system fonts, so list the faces your languages need. Editor builds add the engine's own Noto faces last.

<a id="method-set-hyphenation-dictionary"></a>
### void set_hyphenation_dictionary(language: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), patterns: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Gives `hyphens: auto` a dictionary for text in `language` (the `lang` of the element or an ancestor; `"de"` also serves `de-AT`). `patterns` is a TeX hyphenation pattern file as the hyph-utf8 project ships them (`hyph-de-1996.pat.txt` and so on), one pattern a line, such as `.ach4` or `a1b`; lines starting with `%` are comments. American and British English (`en`, `en-US`, `en-GB`) are built in; every other language is not hyphenated until its patterns are registered here or named in the project setting `html_ui/text/hyphenation_dictionaries` (language to the path of a pattern file). A word of a language without a dictionary is never hyphenated, as in a browser without that language's dictionary. The rules are the browser's: a word of at least five letters, two letters kept before the hyphen and three after it (`hyphenate-limit-chars` can ask for more), and in English a capitalized word is left alone.

<a id="method-set-input-device"></a>
### void set_input_device(device: [InputDevice](HTML-CSS-UI-Class-HtmlUI#enum-inputdevice), gamepad_family: [GamepadFamily](HTML-CSS-UI-Class-HtmlUI#enum-gamepadfamily) = 0)

Says which device the player is using, instead of waiting for their next event, for example at start or from a settings menu. `gamepad_family` counts for a gamepad only. With [`set_input_device_locked`](#method-set-input-device-locked) it stays.

<a id="method-set-input-device-locked"></a>
### void set_input_device_locked(locked: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

While `true`, what the player presses and moves no longer changes the device in use, so `<godot-input>` prompts and `:-godot-device()` stay as [`set_input_device`](#method-set-input-device) left them: a console build that only ever shows its pad's glyphs, a tutorial that shows one family. [`set_input_device`](#method-set-input-device) itself still works.

<a id="method-set-system-fonts-enabled"></a>
### void set_system_fonts_enabled(enabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Turns the platform's fonts on or off for pages (the project setting `html_ui/text/system_fonts`, on by default). Off, generic and installed families resolve to the theme's default font and no glyph comes from the system, so text looks the same on every platform and the same as a web export (which never has system fonts). Fonts the page loads with `@font-face` and the fallback lists are switched off from the system fallback too, so call this before the first page is laid out.

---
*Generated from `modules/html_ui/doc_classes/HtmlUI.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
