A step by step guide to building game interfaces with `HtmlView`: menus, HUDs, inventories and settings screens written in HTML and CSS, driven from GDScript.

This manual is written in the style of the Godot documentation. Each page starts with what you will learn, goes through numbered steps with complete code, and ends with links to the class reference. Every code sample on these pages was run in a scratch project with this fork's editor, and every screenshot is the result of that run, taken from the game window.

The older pages, [HTML and CSS UI](HTML-CSS-UI), [Scripting](HTML-CSS-UI-Scripting), [CSS Support](HTML-CSS-UI-CSS-Support), [Editor](HTML-CSS-UI-Editor), [Performance](HTML-CSS-UI-Performance) and the [Jam Cheatsheet](HTML-CSS-UI-Jam-Cheatsheet), stay as the overview and the reference. This manual is the tutorial side: read it in order the first time, then come back to the page you need.

## What you need

- The editor from this fork (the `html_ui` module is part of it). A standard Godot editor has no `HtmlView` node.
- A project that uses Forward+, Mobile or Compatibility on desktop, or Forward+ on the web.
- Some HTML and CSS helps, but you do not need much. Every page explains the properties it uses, and any CSS guide (for example [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS)) answers the rest. Where the module supports a property, it behaves as Chrome does.

> **Note:** There is no JavaScript and no browser inside the engine. The page describes how the screen looks and where things are, and GDScript decides what happens. That split is the one idea to take from this manual.

## The pages

| Page | You will learn |
| --- | --- |
| [Your first HTML UI](HTML-CSS-UI-Manual-First-UI) | Make a main menu from nothing: a scene with an `HtmlView`, a page, a stylesheet and a script |
| [Layout recipes](HTML-CSS-UI-Manual-Layout-Recipes) | A HUD in four corners, an inventory grid, a settings list, a dialog, and a screen that adapts to its size |
| [Styling and theming](HTML-CSS-UI-Manual-Styling-and-Theming) | A whole theme in custom properties, button states, transitions, animations and your own fonts |
| [Events and input](HTML-CSS-UI-Manual-Events-and-Input) | `on:` handlers, listeners, event delegation, the keyboard, gamepad focus and touch |
| [Forms and settings screens](HTML-CSS-UI-Manual-Forms-and-Settings) | Read and write sliders, checkboxes, selects and text fields, and keep them in a `ConfigFile` |
| [Components](HTML-CSS-UI-Manual-Components) | Your own tags, with attributes, slots, scoped styles and a script |
| [Mods that ship scripts](HTML-CSS-UI-Manual-Mods) | Mod folders, the script policy, the sandbox and what it does not promise |
| [Hosting Godot nodes](HTML-CSS-UI-Manual-Hosting-Godot-Nodes) | A 3D preview and a minimap inside the page with `<godot-slot>` |
| [Changing the page from script](HTML-CSS-UI-Manual-Changing-the-Page-from-Script) | The `HtmlElement` API, and building lists from data |
| [Localisation](HTML-CSS-UI-Manual-Localisation) | What works today for translated text, languages and right to left scripts |
| [Animating from GDScript](HTML-CSS-UI-Manual-Animating-from-GDScript) | Tweens, class driven transitions and `transitionend` |
| [Debugging](HTML-CSS-UI-Manual-Debugging) | Find out why an element is where it is, with the UI editor screen and from script |
| [Exporting to the web](HTML-CSS-UI-Manual-Exporting-to-the-Web) | Get the page, its stylesheets and its fonts into the export |
| [Performance tips](HTML-CSS-UI-Manual-Performance-Tips) | Measured costs, and what to do about them |
| [Migrating from Control-based UI](HTML-CSS-UI-Manual-Migrating-from-Control-UI) | Where each Container, Theme and signal goes |
| [From Figma to a working screen](HTML-CSS-UI-Manual-From-Figma) | Bringing a designer's screen and design tokens in |

## Conventions

- Files in the examples use paths such as `menu/menu.html`. Put them in a folder of your project and the relative links between them (`href="menu.css"`) keep working.
- GDScript samples use tabs, as the editor does.
- A scene for a screen has an `HtmlView` as its root, anchored to the full rectangle, with the `.html` file in its `document` property. The first tutorial shows how. The other pages say "make a screen" and mean the same thing.
- Class pages are generated from the module's documentation: [HtmlView](HTML-CSS-UI-Class-HtmlView), [HtmlElement](HTML-CSS-UI-Class-HtmlElement), [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent), [HtmlComponent](HTML-CSS-UI-Class-HtmlComponent), [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) and [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet).

## What is not here yet

The manual describes what works in the editor of this fork today. Some things that you may expect from a browser are not there yet, and the manual leaves them out rather than promise them. The list of what is missing, kept up to date, is at the end of [CSS Support](HTML-CSS-UI-CSS-Support#not-supported).

## See also

- [HTML and CSS UI](HTML-CSS-UI), the overview
- [HTML + CSS UI Scripting](HTML-CSS-UI-Scripting), the reference for the script side
- [HTML + CSS UI CSS Support](HTML-CSS-UI-CSS-Support), the reference for the CSS side
