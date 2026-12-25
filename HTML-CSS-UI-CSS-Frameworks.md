The built style sheet of a CSS framework can be used as it is: `<link rel="stylesheet" href="res://ui/tailwind.css">`.
Build it first (Tailwind needs its command line tool run over your pages).

The button, card, form, navbar, alert and grid components of these four were laid out next to Chrome and match to
within half a pixel (colours and painting were not compared):

| Framework | Not supported |
| --- | --- |
| Tailwind CSS 4 | nothing in the components checked |
| Open Props 1.7 | nothing |
| Pico CSS 2 | rules meant for other browsers |
| daisyUI 5 | `::part()`, `corner-shape`, selectors grown past `html_ui/limits/max_selector_complexity` |

Other engines' prefixes (`::-moz-*`, `::-ms-*`) are dropped, as in Chrome, and hints such as `-webkit-font-smoothing`
are accepted and do nothing. `get_css_warnings()` and `godot --headless --path <project> --html-check` list what a sheet
drops. A sheet that asks for `system-ui` gets the machine's font; set `font-family` yourself when widths must match.

See also [CSS Support](HTML-CSS-UI-CSS-Support).
