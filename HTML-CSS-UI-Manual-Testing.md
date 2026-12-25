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

## Recording a session into a test

`HtmlUIRecorder` listens to the input that reaches a view or a stack and writes an `HtmlUITester` script that names
elements by `id`, `data-test`, role and name, or tag and class, and only last by their place (`# fragile`, listed in
`get_warnings()`).

```gdscript
var rec := HtmlUIRecorder.create(shop)  # an HtmlView or an HtmlScreenStack
rec.start()
# ... play ...
rec.stop()
rec.save("res://tests/recordings/shop_flow.gd")
# In a test (run() returns false when a step fails; see get_failures()):
var ok: bool = load("res://tests/recordings/shop_flow.gd").run(HtmlUITester.create(shop))
```

The waits are written for you. Give elements an `id` or `data-test` first. A click lands on the element's centre, so a
slider needs a step by hand. The debugger's HTML UI tab has a **Record** button for the running game, which writes the
script into `res://tests/recordings/` and opens it. Templates built with `html_ui_tester=no` have no recorder.

## Model history

`view.model_history_enabled = true` (experimental, off by default) makes each announcement of the model an entry of
`get_model_history()`, with the members that changed and the bindings that ran and their file and line.
`model_history_step(-1)`, `(1)` and `model_history_step_to(seq)` put the model back and the page shows it. Members are
script variables not starting with `_`, or a Dictionary's keys; an Object member is the same object, and a model set on
an element is not followed. DevTools has a `ModelHistory` domain of the engine's own with the same.
