In this guide you will export a project that uses `HtmlView` and make sure its pages, stylesheets, fonts and components come with it.

You will learn:

- why the export may miss a stylesheet or a font, and the two ways to fix that;
- what else a page needs in an export;
- how to check what went into the pack;
- what is different on the web.

This page is about the HTML UI part of an export. The export itself (the Web preset, the WebGPU templates, shader baking, thread options) is on [Exporting with WebGPU](Engine-Additions-WebGPU-Export) and [Web Export Options](Engine-Additions-Web-Export-Options).

## What an export includes

An export packs the files it can find by following references: a scene names its script, its `HtmlDocument` and so on. A `.html` file referenced by a scene is included. But a page names its stylesheet by a path in an attribute (`<link href="menu.css">`), a stylesheet names its fonts and images by a path in `url(...)`, and a component is found by its folder. Nothing in the project's resource graph points at those, so an export that packs "selected scenes and their dependencies" leaves them out.

This was checked by exporting a pack of a project with the menu from the first tutorial. With **Export selected scenes (and dependencies)**, the pack had `menu.html` and `menu.gd`, and not `menu.css`. With **Export all resources in the project**, it had `menu.css`, the fonts and the component files. The result in the game is a page with no style at all, and a missing font falling back to another. There is no error at export time.

## 1. Choose how to include them

Open **Project > Export**, select your Web preset and go to the **Resources** tab. There are two ways.

### The simple one

Set **Export Mode** to **Export all resources in the project**. Everything that Godot recognises as a resource, which includes every `.html` and `.css` file, is packed, and so are imported fonts and images. Use `exclude` filters for what you do not want (design files, test pages).

### The exact one

Keep **Export selected scenes (and dependencies)** and add what the pages reference to **Filters to export non-resource files/folders**, in the preset's include filter. It takes comma separated patterns:

```
menu/*.css, fonts/*, components/*, ui/*.css
```

Include:

| What | Why it is missed |
| --- | --- |
| `*.css` of every folder with a page | Named by `<link href>` or `@import`, not by a scene |
| Font files (`*.woff2`, `*.ttf`, `*.otf`) | Named by `@font-face src: url(...)` |
| Images used by `url(...)` or `<img src>` | Named in the page or the stylesheet |
| `components/*` (or your `html_ui/components/folder`) | Found by scanning the folder: see [Components](HTML-CSS-UI-Manual-Components) |
| Any file that your script opens with a path built in a string, such as `load("res://ui/" + name + ".html")` | Named only in a string |

## 2. Check what went in

A preview in a browser tells you quickly whether the style is there: a page with no stylesheet is plain black on white. To check the pack itself, export it and list the paths:

```
godot --headless --path . --export-pack "Web" /tmp/check.pck
strings -n 6 /tmp/check.pck | grep -E "\.(css|html|woff2)$|components/"
```

Anything that a page or a stylesheet names must be in the list. For a web export the same file is `<name>.pck` next to the `.html` of the export.

> **Tip:** Make this part of the build. A missing `.css` is easy to miss on your machine, where the file is in the project folder when you run from the editor, and only shows in the export.

## 3. What is different on the web

- **It runs.** `HtmlView` works in the WebGPU Forward+ export with no threads, with threads, and with the separate render thread, in Chrome. Firefox is checked. Safari and iOS are not tested. The web template grows by about 271 KB brotli, and a project that has no `HtmlView` pays nothing at run time.
- **Fonts.** The browser's fonts are not available to the engine. Ship every font you use as a file and declare it with `@font-face` (see [Styling and theming](HTML-CSS-UI-Manual-Styling-and-Theming#5-fonts)), including the scripts of any language you translate into.
- **Touch.** A tap is a `click`, a drag scrolls with inertia, and a text field opens the platform's virtual keyboard.
- **Text input.** Input method editors (for Chinese, Japanese and Korean) and the exact behaviour of the virtual keyboard in text fields have had less testing than the rest.
- **Performance.** Style and layout run on the main thread with your scripts, and on a phone they cost several times what they do on a desktop. See [Performance tips](HTML-CSS-UI-Manual-Performance-Tips).
- **`user://`.** `ConfigFile` and the other `user://` files live in the browser's storage on the web, so a settings file like the one in [Forms and settings screens](HTML-CSS-UI-Manual-Forms-and-Settings) persists between visits in the same browser.

## What you learned

- Scenes pull in their `.html` file. Stylesheets, fonts, images and components have to be added.
- **Export all resources** or an include filter fixes it, and a listing of the pack proves it.
- Ship your fonts, and keep the web's limits in mind.

## See also

- [Exporting with WebGPU](Engine-Additions-WebGPU-Export), [Web Export Options](Engine-Additions-Web-Export-Options), [Web Platform](Engine-Additions-Web-Platform)
- [HTML and CSS UI](HTML-CSS-UI#where-it-runs), where it runs
- [Manual index](HTML-CSS-UI-Manual)

## Warming up the code

The browser compiles each piece of WebAssembly code the first time it runs, so the first page an `HtmlView` shows is slower than the next by that compile (about 35 ms for a menu). The project setting `html_ui/web/warm_up` can run three small pages through the same code while the browser is idle, once the engine has drawn a few frames. It is Never by default: the pages take time of their own, and only a game with idle time before its first page gains. Automatic runs them when the export found a use of the module, Always whenever you ask.
