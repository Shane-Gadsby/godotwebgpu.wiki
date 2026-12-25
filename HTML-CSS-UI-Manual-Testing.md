Testing a page without playing it: `HtmlUITester` drives a view like a player, finds elements by CSS selector, clicks,
types, presses actions, waits and compares pictures with golden images. Most of it runs with `--headless`; pictures
need a window. A target may also be `{"role": "button", "name": "Buy"}`, the accessibility tree's role and name, which
survives a change of markup. `HtmlUITester.create_for_stack(stack)` drives the top screen of an `HtmlScreenStack`, with
`wait_for_screen()` and `assert_screen()`.

## The component gallery

`HtmlUIGallery` (editor builds) shows every page of a folder alone in each of its states and compares the pictures with
golden images. The **HTML Gallery** dock (command **Open HTML Gallery Dock**) shows them in a grid, with a caption
that turns green, red or yellow when the golden matches, differs or is missing, and **Write Goldens**.

A cell is a page in a state (rest, hover, focus, pressed, disabled, pad focus), a style, a theme variant, a colour
scheme and a text scale. A component needs a sample page `<tag>.sample.html` beside its template and script. A state is
held on the `autofocus` element, else the first button, link or input (`data-gallery-target` picks another).

From script: `scan(folder)`, `make_standard_cells()` or `make_cells()`, `queue_cells()` with `cell_rendered`,
`compare_cell()`, and `inspect_cell()` with no window. For the engine's own UI kit,
`modules/html_ui/tests/gallery/run.sh` runs it (`--pictures`, `--update-goldens`).
