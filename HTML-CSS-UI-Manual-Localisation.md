In this tutorial you will make a screen that changes language at run time, including a language that reads right to left.

> **Note:** Pages now translate themselves. The text of a page, and its `placeholder`, `title`, `alt` and `aria-label` attributes, are looked up in Godot's translations as a `Control`'s text is, `data-tr` names a key, and `lang` and the layout's direction follow the locale. A new project needs none of the script below. The sample still works, and shows how to do it by hand when you turn the automatic translation off (`auto_translate_mode`, `auto_lang` and `auto_direction` on the view).

You will learn:

- how to translate page text with Godot's own `tr()` and `TranslationServer`;
- how to re-translate when the locale changes;
- how `lang` and `:lang()` let the CSS follow the language;
- how to make a layout read right to left.

![The screen in English](images/html-ui/loc-en.png)

![The same screen in French](images/html-ui/loc-fr.png)

![The same screen in Arabic: the text is shaped, and the whole layout is mirrored](images/html-ui/loc-ar.png)

## What works today

| Feature | State |
| --- | --- |
| Godot's translation files, `tr()`, `tr_n()`, `TranslationServer.set_locale()` | Work from your script. You write the translated text into the page |
| Complex scripts, ligatures, right to left text, fallback fonts | Work: text is shaped by the engine's text server, as in Godot's own controls |
| `lang` attribute and the `:lang()` selector | Work |
| Mirroring a layout with `direction: rtl` | Works |
| Automatic translation of the text in a page | Works, and is on by default. `translate="no"` leaves an element alone |
| Plurals and message context written in the page | Work: `data-tr-plural` with `data-tr-n`, and `data-tr-context` |
| `lang` and `dir` on the root element | Follow the locale by themselves |
| Number, currency, percent, date and relative time formats | Work in `{{ }}` and `bind:` expressions: `format_number()`, `format_currency()`, `format_percent()`, `format_date()`, `format_relative_time()` |
| Fallback fonts by language | Set in **Project Settings > Html Ui > Text** |

## 1. The page: keys, with a default

`loc/loc.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="loc.css">
</head>
<body>
	<main class="screen">
		<h1 data-tr="TITLE">Lantern Run</h1>
		<p data-tr="WELCOME">Welcome back.</p>

		<div class="buttons">
			<button class="btn primary" data-tr="PLAY">Play</button>
			<button class="btn" data-tr="OPTIONS">Options</button>
		</div>

		<p id="score" class="score"></p>

		<div class="langs">
			<button class="chip" data-locale="en" on:click="_on_language">English</button>
			<button class="chip" data-locale="fr" on:click="_on_language">Français</button>
			<button class="chip" data-locale="ar" on:click="_on_language">العربية</button>
		</div>
	</main>
</body>
</html>
```

Every element with text has a `data-tr` attribute naming its translation key, and the English text as the default content. If the script never runs, or a key is missing, the page still reads sensibly. `data-tr` is also what the automatic translation reads, so the same page works without the script.

`loc/loc.css`:

```css
html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
.screen { width: 26rem; margin: 0 auto; padding-top: 2rem; }
h1 { margin: 0 0 0.25rem; font-size: 2.2rem; }
p { color: #b8c3e6; }

.buttons { display: flex; gap: 0.75rem; margin: 1.25rem 0; }
.btn, .chip { padding: 0.5rem 1.1rem; font-size: 1rem; color: #eaf0ff; background: #232b47; border: 2px solid #36426e; border-radius: 0.4rem; }
.btn.primary { color: #261a00; background: #ffb02e; border-color: #ffb02e; font-weight: bold; }
.langs { display: flex; gap: 0.5rem; margin-top: 2rem; }
.chip { border-radius: 999px; font-size: 0.9rem; padding: 0.3rem 0.9rem; }
.chip:hover { border-color: #ffb02e; }

/* The page's language is an attribute, so :lang() styles per language. */
:lang(ar) h1 { letter-spacing: 0; }
:lang(fr) .btn.primary { text-transform: uppercase; }
```

## 2. The script

`loc/loc.gd`:

```gdscript
extends HtmlView

var score := 12480


func _ready() -> void:
	_add_translations()
	_translate()


# In a real project you import a CSV or .po file in Project Settings > Localization. Built here so the sample is one folder.
func _add_translations() -> void:
	var en := Translation.new()
	en.locale = "en"
	en.add_message("TITLE", "Lantern Run")
	en.add_message("WELCOME", "Welcome back.")
	en.add_message("PLAY", "Play")
	en.add_message("OPTIONS", "Options")
	en.add_message("SCORE", "Score: %s")
	TranslationServer.add_translation(en)

	var fr := Translation.new()
	fr.locale = "fr"
	fr.add_message("TITLE", "Course de la lanterne")
	fr.add_message("WELCOME", "Content de vous revoir.")
	fr.add_message("PLAY", "Jouer")
	fr.add_message("OPTIONS", "Options")
	fr.add_message("SCORE", "Score : %s")
	TranslationServer.add_translation(fr)

	var ar := Translation.new()
	ar.locale = "ar"
	ar.add_message("TITLE", "سباق الفانوس")
	ar.add_message("WELCOME", "أهلاً بعودتك.")
	ar.add_message("PLAY", "ابدأ")
	ar.add_message("OPTIONS", "الخيارات")
	ar.add_message("SCORE", "النقاط: %s")
	TranslationServer.add_translation(ar)


func _on_language(event: HtmlEvent) -> void:
	TranslationServer.set_locale(event.current_target.get_attribute("data-locale"))
	# A Control gets NOTIFICATION_TRANSLATION_CHANGED for this (see below), so _translate() runs by itself.


func _notification(what: int) -> void:
	if what == NOTIFICATION_TRANSLATION_CHANGED and is_node_ready():
		_translate()


# The page holds the translation keys, and the script writes the translated text into it.
func _translate() -> void:
	for element in query_selector_all("[data-tr]"):
		element.text_content = tr(element.get_attribute("data-tr"))
	get_element_by_id("score").text_content = tr("SCORE") % score

	var locale := TranslationServer.get_locale()
	var root := get_document_element()
	root.set_attribute("lang", locale.get_slice("_", 0))
	var rtl := TextServerManager.get_primary_interface().is_locale_right_to_left(locale)
	root.set_style("direction", "rtl" if rtl else "ltr")
```

How it works:

- **Translations.** The sample builds `Translation` objects in `_add_translations()` so that it is a single folder. In your project, import a CSV or a `.po` file, and add it in **Project Settings > Localization > Translations**. Then there is no setup code at all.
- **`_translate()`** loops over every `[data-tr]` element and puts `tr(key)` into its `text_content`. A format string such as `"Score: %s"` goes through `%` after `tr()`.
- **The notification.** `HtmlView` is a `Control`, and every `Control` gets `NOTIFICATION_TRANSLATION_CHANGED` when the locale changes. Re-translating there means a language chooser needs one line: `TranslationServer.set_locale(...)`. The `is_node_ready()` check keeps the notification at start-up from running before the page is there.
- **`lang`.** `_translate()` sets `lang` on `<html>`, so `:lang(fr)` and `:lang(ar)` rules apply. In the CSS the French primary button is upper case, and the Arabic title has no letter spacing (letter spacing breaks the joined letters of Arabic). This is how to give a language its own look or its own font: `:lang(ja) { font-family: "Noto Sans JP", sans-serif; }`.
- **Right to left.** `TextServer.is_locale_right_to_left()` says whether the locale is, and the script sets `direction: rtl` on `<html>`. The whole page mirrors: the flex rows run from the right, the text lines up on the right and the language chips go the other way. Nothing in the CSS mentions left or right, which is the reason to use `flex` and `text-align: start` (the default) rather than `left`.

> **Note:** With `auto_direction` on, the default, the view sets `dir` on the root element from the locale, and the page mirrors without this line.

> **Warning:** Arabic and other scripts need a font that has the glyphs. The screenshots used a system font on a desktop. On the web, system fonts are not available to the engine: declare an `@font-face` for each script you ship, and see the [Styling and theming](HTML-CSS-UI-Manual-Styling-and-Theming#5-fonts) page.

## Tips

- Keep keys in the page as `data-tr`, and the English text with them: a designer reads the page without running the game.
- Text with a value in it (`Score: 12480`) is a key plus a format. Do not build it from translated pieces, as the order of words differs between languages.
- Test your longest language early. A layout built on flex and `min-width` copes with text that is 40 percent longer; a fixed `width` does not.
- Use `tr_n("ONE_ITEM", "MANY_ITEMS", count)` for plurals.

## What you learned

- Put keys in the page, translate in script, and listen for `NOTIFICATION_TRANSLATION_CHANGED`.
- `lang` and `:lang()` give each language its own style.
- `direction: rtl` on `<html>` mirrors a flex and grid layout.

## See also

- Godot's [Internationalizing games](https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html)
- [CSS Support](HTML-CSS-UI-CSS-Support#text) for text properties
- Class reference: [HtmlElement.set_attribute()](HTML-CSS-UI-Class-HtmlElement#method-set-attribute)
- [Manual index](HTML-CSS-UI-Manual)
