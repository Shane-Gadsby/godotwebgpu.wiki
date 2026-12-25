The **UI** main screen: a live preview of an `.html` file with a DOM tree, a Styles panel, attributes and events, and the
source text, where every edit is written back to your files.

Open an `.html` file (double-click it in the FileSystem dock, or drag it into an `HtmlView`'s `document` property and edit
it) and the **UI** tab at the top of the editor shows it. It is a main screen like 2D, 3D and Script, and it can float as
its own window.

## The source stays the truth

Nothing the UI screen does keeps a hidden copy of the page. Each change (setting a style, adding an attribute, moving an
element) is turned into a **text patch** of your `.html` or `.css` file, the file is saved and the preview reloaded.

- A patch touches only the bytes it changes. Comments, blank lines, odd indentation, your quote style, the order of
  attributes and the file's line endings survive. A style value you retype to what it already is leaves the file
  byte-identical.
- A new declaration goes into the rule in your own indentation and with your `:` spacing and `;` style. A new attribute goes
  after the last one, on its own line when your tag has one attribute per line.
- Each edit is one **undo** step on the editor's undo history (Ctrl+Z), including edits to a linked `.css` file.
- If you change the file in another editor, the screen notices and reloads it.

So it is safe to use it on pages you also edit by hand, and to commit the result: the diff is only what you changed.

## Your first page

With no page open, **Create HTML Page...** writes an `.html` and a `.css` of the same name (never over an existing
file), sets it as the `document` of the selected `HtmlView` in one undo step and opens it. Files dragged from the
FileSystem dock onto the page or the element tree go into it (an image becomes `<img>`, a component's `.html` its
element, a `.css` a link), and an `.html` dragged into the 2D editor makes an `HtmlView`. The palette has check box,
slider, select, textarea, label, link, dialog (inserted `open` so you can design it) and template. Ctrl+C, X and V copy,
cut and paste elements in the page and the tree, keeping their text as written, also between pages and into Source.

## Layout of the screen

| Area | What it does |
| --- | --- |
| Toolbar | The file's path, the icon tools **Pick Element**, **Design**, **Move and Resize** and **Snap**, the **Matrix** button, a **device** menu (1920 x 1080, 1280 x 720, 390 x 844 phone, or custom) and a **zoom** menu |
| Preview | The page, which has the whole main screen, laid out and drawn by the same code as in the game. Hover highlights, a click selects, and a box-model overlay shows margin, border, padding and content |
| HTML dock (left, below Scene) | The element tree with a filter, **Delete**, **Duplicate**, **Up** and **Down**, and the element palette |
| Inspector | The selected element, as a selected node is |
| HTML Source (bottom panel) | The file's text in the script editor's own code editor, with the file menu and the caret position above it |
| HTML Styles (bottom panel) | Tabs for **Styles** (rules beside the box model), **Computed**, **Layout**, **Changes**, **Events**, **Warnings**, **Animations**, **Design** and **Accessibility** |

Source and the styles are tabs of Godot's bottom panel. The panel is closed when a page opens; click a tab, or press
Ctrl+Alt+S (Source) or Ctrl+Alt+1 (Styles). Like any dock they can be moved or floated, and Editor > Editor Layout
remembers. Ctrl+Alt+B floats the Source into a window you can put beside the page.

The preview is the real thing, including hover, `:active`, focus and animations. The device size is what
`@media (width ...)` and `vw` read, so it is how you check a phone layout.

### The HTML dock

A normal Godot dock: move, float or close it, and reopen it from **Editor > Docks > HTML** or the command "Open HTML
Elements Dock". It comes to the front with the UI screen, and selection follows both ways. Drag a row to move an element,
right-click for the page's menu, filter by tag, id or class, and use **+** (Ctrl+Shift+A) to add an element inside the
selected one. Selecting an `HtmlView` in the Scene dock opens its page without changing screens.

### The Inspector

The selected element's **Id** and **Classes**, then **Text**, **Box**, **Layout** and **Look** groups, then **Raw
Attributes** (every other attribute, with remove and add). A colour is a picker beside the CSS text; a length is a number
and a unit, **auto**, or **other** for anything CSS allows. A change writes one declaration into the element's `style`
attribute, and the revert arrow removes it. Stylesheet rules are edited in the Styles tab.

### Shortcuts and menus

Every action is one command with a shortcut and a command palette entry (type `html ui`), listed under **HTML UI** in
Editor Settings > Shortcuts, and in the right-click menus. An action that cannot run is greyed with the reason.

| Action | Default key |
| --- | --- |
| Show or hide Source / float Source beside the page | Ctrl+Alt+S / Ctrl+Alt+B |
| Next / previous file in Source | Ctrl+Alt+PageDown / PageUp |
| Pick element / Design / Move and resize / Snap | Ctrl+Alt+I / D / M / N |
| Preview at 1920 x 1080, 1280 x 720, phone | Ctrl+Alt+Shift+1 / 2 / 3 |
| Zoom to fit / 100% / in / out | Ctrl+Alt+0 / Ctrl+Alt+Shift+0 / Ctrl+Alt+= / Ctrl+Alt+- |
| Show the Styles ... Design panels | Ctrl+Alt+1 to 9 |
| Duplicate / delete element; add inside | Ctrl+D / Delete; Ctrl+Shift+A |
| Copy / cut / paste element | Ctrl+C / X / V |
| Move element up / down | Alt+Up / Alt+Down |
| Wrap in a box / select parent / add class / show in Source | Ctrl+Alt+G / Ctrl+Shift+Up / Ctrl+Alt+C / Ctrl+Alt+E |
| Go to declaration / find usages / rename / docs / quick fix | Ctrl+B / Alt+F7 / Shift+F6 / Ctrl+F1 / Alt+Enter |

Ctrl is Command on macOS.

## Styles

The **Styles** tab of HTML Styles works like a browser's developer tools. It lists the element's own `style` attribute,
then every matching rule, strongest first, with file and line (click to open the source). Rules inside `@media`,
`@supports`, `@layer` and `@container` show the condition. Overridden declarations are struck through, inherited ones are
under **Inherited from**, and user agent defaults are read-only.

- The tick beside a declaration switches it off (commented out in the file) and on.
- Click a name or value to edit: Enter writes, Esc restores, Tab writes and moves on. A list offers properties, values
  and `var(--name)`; Ctrl+Space opens it.
- Colours have a swatch, **+ New rule** starts a rule, the top box filters, and **:hov** forces `:hover`, `:active` or
  `:focus`.

A rule the editor cannot patch safely is listed but not editable, and the status line says why. Every change is one undo
step.


## Designing on the canvas

The **Design** tool in the toolbar puts a designer over the preview, as in a vector editor. Click, Shift-click or drag a
marquee to select; drag a selected element to move it (an element placed by offsets moves by offsets, with snapping guides,
and anything else is dragged to another place in the page; hold Alt to copy), drag the handles to size it, the grips to
change padding and margin, and the bars between the children of a flex or grid container to change the gap. Align and
distribute from the **Design** tab, and drop a new element from the palette onto the page. Every gesture is a text patch of
your files and one undo step, like every other edit on this screen. A property goes into the strongest rule that already
sets it, else into a rule for the element's id or class (made if there is none), else into its `style` attribute.

## Layout presets and components

**Pin to...** on the Design tab places the selection like `Control`'s anchor presets, and **Make it a...** turns it into
a row, column, centred box or grid, writing into the element's rule. **Extract Component** turns the selection into a
component (`.html`, `.css` and a script stub in the components folder) and replaces it with the new tag.

## Events

The **Events** tab lists every event type (`click`, `mouseover`, `keydown`, `input`, `submit` and the rest). **Connect** on a
row does two things at once:

1. writes `on:<type>="_on_<id>_<type>"` onto the element, and
2. adds a method stub `func _on_<id>_<type>(event: HtmlEvent) -> void:` to the script of the `HtmlView` that shows this
   document (or of its scene's owner), the way the Signals dock adds a stub.

An existing handler shows its method name, which you can edit; **Disconnect** removes the attribute and leaves the
method in the script.

## Preview matrix

The **Matrix** button on the toolbar (Ctrl+Alt+X, Cmd+Option+X on macOS, or **Preview Matrix** in the command palette) shows
the open page in a grid of live previews. An edit shows in every cell, a click selects the element in all of them, and a
double-click goes back to the single preview at that cell's size.

**Show a set...** fills the grid with screen sizes (TV safe zone, ultrawide, handheld, notched phone), themes, languages
(long and right-to-left pseudo-locales, the project's translations), accessibility settings (200% text, high contrast,
reduced motion), states of the selected element, or input prompts. **Add Cell** adds a size, and a cell's **⋮** menu changes
that cell alone. Text that does not fit its box is outlined in red and counted. There are at most 12 cells, those out of
sight are paused, and each project keeps its own matrix. **Design** and **Pick Element** go back to the single preview.

## Tips

- Keep the preview at **Fit** while designing and switch to 100 percent when you check one-pixel details.
- Try the 390 x 844 preset before you commit to a layout; media queries respond to it.
- Write the CSS in a linked file, not in `<style>`, if several screens share it: the Styles panel then edits the shared
  file and all of them change.
- The panel needs an `HtmlView` in the build. If the preview says the class is not available, the editor was built without
  the module.

## See also

- [HTML + CSS UI](HTML-CSS-UI)
- [HTML + CSS UI Scripting](HTML-CSS-UI-Scripting)
- [HTML + CSS UI CSS Support](HTML-CSS-UI-CSS-Support)
