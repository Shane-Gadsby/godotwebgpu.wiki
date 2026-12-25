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
| Toolbar | The file's path, a **device** menu (1920 x 1080, 1280 x 720, 390 x 844 phone, or custom width and height), a **zoom** menu (Fit, 25 percent to 200 percent), the **Design** switch and the **Source** toggle |
| Preview (centre) | The page, laid out and drawn by the same code as in the game. Hover highlights an element, a click selects it, and a box-model overlay shows its margin, border, padding and content |
| HTML dock (left, below Scene) | The element tree and the palette of common elements. Select, and drag to move an element inside or beside another. **Delete**, **Duplicate**, **Up** and **Down** act on the selection, and the element list inserts a new element inside or after it (or double-click a row). Godot's dock system places, floats and remembers it like any other dock |
| Inspector | The selected element, as a selected node is: `id` and `class`, its text when it holds only text, the beginner's groups for text, box, layout and look, and every other attribute. An edit writes one declaration into the element's `style` attribute (clearing the value takes it out) |
| Panel (right) | Tabs for **Styles**, **Computed**, **Layout**, **Changes**, **Events** and **Accessibility**, and **Design** while the Design switch is on (an **Attributes** tab exists but is hidden, because the Inspector shows attributes) |
| Source (bottom panel) | The text of the file in the script editor's own code editor, shown with the **Source** toggle: the **Edit**, **Search** and **Go To** menus, find and replace, Go to Line, zoom with Ctrl and the mouse wheel, the line commands, bookmarks, the text editor settings (word wrap included), and one undo history per file. Typing there reparses the page after a short pause |

The preview is the real thing, including hover, `:active`, focus and animations, so you can try a state by using it. The
device menu sets the size of the page's viewport, which is what `@media (width ...)` and `vw` read, so it is how you check a
phone layout.

## Styles panel

The Styles panel works like the one in a browser's developer tools. For the selected element it lists every rule that
matches, from the most specific down, each with its selector and where it came from:

- the element's own **style attribute**;
- a rule in a `<style>` block of the page;
- a rule in a linked **stylesheet** (shown by file name);
- the **user agent** defaults, which are read-only.

A declaration that another one overrides is shown in grey, as are the user agent's. Double-click a value to edit it and press
Enter to write it; clearing the value removes the declaration. Type a property name and a value at the bottom and press
**Add inline** to put a new property into the element's `style` attribute. Editing a declaration from a linked `.css` file edits that file, so the next element
that uses the rule changes too, as in a browser, but permanently.

A box-model diagram under the list shows the selected element's size and its margin, border and padding in pixels.

A rule the editor cannot patch safely is listed but not editable, and the status line says why.

## Attributes and text

The **Attributes** tab lists the element's attributes. Edit a value in place, remove an attribute, or add a new name and
value. The text box above the list sets the element's text when it holds only text. Class names are an ordinary
`class` attribute here.

## Designing on the canvas

The **Design** switch in the toolbar puts a designer over the preview, as in a vector editor. Click, Shift-click or drag a
marquee to select; drag a selected element to move it (an element placed by offsets moves by offsets, with snapping guides,
and anything else is dragged to another place in the page; hold Alt to copy), drag the handles to size it, the grips to
change padding and margin, and the bars between the children of a flex or grid container to change the gap. Align and
distribute from the **Design** tab, and drop a new element from the palette onto the page. Every gesture is a text patch of
your files and one undo step, like every other edit on this screen. A property goes into the strongest rule that already
sets it, else into a rule for the element's id or class (made if there is none), else into its `style` attribute.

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
