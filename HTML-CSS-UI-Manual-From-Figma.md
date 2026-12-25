# From Figma to a working screen

Figma's Dev Mode and the Figma-to-code plugins (Anima, Builder.io Visual Copilot, Locofy, FigmaToCode) write HTML and CSS, and `HtmlView` draws HTML and CSS, so a designer's screen can reach your game without being rebuilt by hand. It isn't a one-click importer, so expect to tidy the output as you would for a website. It was checked with hand-written pages that follow each tool's documented output, compared with Chrome.

## Colours and sizes

1. Export your variables from Figma as `.tokens.json` (one file for each mode). Tokens Studio and other W3C Design Tokens files work too.
2. **Project > Tools > Import Design Tokens...** (also on the **Tokens** tab of the UI screen, and in the command palette).
3. Pick the files and the style sheet. With the UI kit added, it offers `res://ui_kit/tokens.css`.
4. Read what will change, then **Import**. On the UI screen it's one undo step.

`color.surface.default` becomes `--color-surface-default`, the name Dev Mode's CSS uses (a web code syntax on the variable wins). A token matching a kit name sets the kit's property (`color.accent` sets `--ui-accent`) and keeps its own name as an alias. Changed values are written where they are, so your comments stay, and the files you picked are remembered, so next time you only press **Import**.

A dark mode goes under `[data-theme="dark"]` (offered when the mode is named dark); set `data-theme="dark"` on `<html>`. Figma writes sizes as plain numbers, so the importer adds `px`, except for opacity, weight, ratios and scales.

## The layout

- **Download fonts and images.** Nothing is fetched from the web, so a Google Fonts link or a plugin's CDN image draws nothing. `get_css_warnings()` and the editor report every such address (`http:`, `https:` or `//`, in a `<link>`, `@import`, `url()`, `<img>`, `<source>`, `<video>`, `<audio>` or `<input type="image">`) as `remote-file`, with its line. `data:` URIs work.
- **Tailwind output** needs building: run the Tailwind CLI and link the CSS.
- **Absolute positioning** means the frame had no auto layout. Turn it on in Figma so the screen resizes with the window.
- **Make clickable things `button`s**, so keyboard and gamepad focus work.

## What doesn't work

| In the export | What happens |
|---|---|
| `leading-trim`, `text-edge` | Ignored, as in Chrome: delete them |
| `text-box-trim`, `text-box-edge` | Ignored, so the text box is taller than in the design |
| `text-decoration-skip-ink` | Ignored: underlines don't break around descenders |
| `mix-blend-mode: plus-darker` | Ignored, as in Chrome |
| Corner smoothing | Figma exports a plain `border-radius` |
