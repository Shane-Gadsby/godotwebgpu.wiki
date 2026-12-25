**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

**Experimental:** this class may be changed or removed in future versions.

Every page of a folder in every state, look, colour scheme and text scale, as pictures: the gallery of the HTML UI screen and its golden tests. Editor only.

## Description

A Storybook for game UI. [`scan`](#method-scan) reads a folder (the UI kit's `screens/` and `components/`, or any folder of `.html` pages), and [`make_cells`](#method-make-cells) lists the combinations to look at. A *cell* is one page in one state (`rest`, `hover`, `focus`, `pressed`, `disabled` or `pad_focus`), look (a style sheet of the folder's `styles/`, a theme variant the page has rules for), colour scheme and text scale. The state is held on the page's first element to use (its `autofocus` element, else the first button, link or input; mark another with `data-gallery-target`) with [`HtmlView.set_forced_state`](HTML-CSS-UI-Class-HtmlView#method-set-forced-state), so no pointer or keyboard is needed; `disabled` sets the attribute on it, and `pad_focus` is focus with the input device a gamepad, so the page's `<godot-input>` prompts show the pad's glyphs.

Pages are drawn as they are: the page's own `html-sample-model` block feeds its bindings (as in the editor's preview), and a script that fills a screen is not run. A component is shown by a sample page next to its template, `ui-meter.sample.html` for `ui-meter.html`.

The editor's **HTML Gallery** dock draws the cells as a grid and marks the ones that differ from their golden. A test does the same with the same class:

```
var gallery := HtmlUIGallery.new()
root.add_child(gallery)
gallery.scan("res://ui_kit")
gallery.cell_rendered.connect(func(cell, image):
    assert(gallery.compare_cell(cell, image, "res://tests/gallery/golden"), gallery.get_last_failure()))
gallery.queue_cells(gallery.make_standard_cells())
await gallery.queue_finished
```

Drawing needs a window (under `xvfb-run` in CI); [`inspect_cell`](#method-inspect-cell) builds a cell with none. `modules/html_ui/tests/gallery/run.sh` runs both for the kit.

## Properties

| Type | Name | Default |
| --- | --- | --- |
| [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | [cell_size](#property-cell-size) | `Vector2i(1280, 720)` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [image_scale](#property-image-scale) | `0.5` |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [output_dir](#property-output-dir) | `"user://html_ui_gallery_output"` |

## Methods

| Returns | Method |
| --- | --- |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [apply_cell](#method-apply-cell)(view: [HtmlView](HTML-CSS-UI-Class-HtmlView), cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) |
| void | [clear_queue](#method-clear-queue)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [compare_cell](#method-compare-cell)(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), image: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), golden_dir: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.004, update: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false) |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [get_entries](#method-get-entries)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_entry](#method-get-entry)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_golden_path](#method-get-golden-path)(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), golden_dir: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_last_failure](#method-get-last-failure)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_problems](#method-get-problems)() const |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [get_queue_size](#method-get-queue-size)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_root](#method-get-root)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_state_names](#method-get-state-names)() static |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [inspect_cell](#method-inspect-cell)(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_rendering](#method-is-rendering)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [make_cells](#method-make-cells)(options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] | [make_standard_cells](#method-make-standard-cells)(entries: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = PackedStringArray()) const |
| void | [queue_cell](#method-queue-cell)(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) |
| void | [queue_cells](#method-queue-cells)(cells: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[]) |
| void | [restore_input_device](#method-restore-input-device)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [scan](#method-scan)(root: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |

## Signals

<a id="signal-cell-failed"></a>
### cell_failed(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

A cell could not be drawn (a run with no renderer, a page that is gone).

<a id="signal-cell-rendered"></a>
### cell_rendered(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), image: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html))

A cell was drawn: `image` is its picture, scaled by [`image_scale`](#property-image-scale).

<a id="signal-queue-finished"></a>
### queue_finished(rendered: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))

The queue is empty. `rendered` is the number of cells drawn since it was last empty.

## Property Descriptions

<a id="property-cell-size"></a>
### cell_size: [Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) = `Vector2i(1280, 720)`

Accessors: `set_cell_size(value)`, `get_cell_size()`

The size a page is laid out and drawn at.

<a id="property-image-scale"></a>
### image_scale: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = `0.5`

Accessors: `set_image_scale(value)`, `get_image_scale()`

The picture of a cell is the page at [`cell_size`](#property-cell-size) scaled by this, so the goldens of a kit stay small (`0.5` holds a 1280x720 page in 640x360).

<a id="property-output-dir"></a>
### output_dir: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = `"user://html_ui_gallery_output"`

Accessors: `set_output_dir(value)`, `get_output_dir()`

Where [`compare_cell`](#method-compare-cell) writes the picture and the diff of a mismatch, in a folder of the page's id. Empty is `$HTML_UI_TEST_OUTPUT/gallery`, else `user://html_ui_gallery_output`.

## Method Descriptions

<a id="method-apply-cell"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) apply_cell(view: [HtmlView](HTML-CSS-UI-Class-HtmlView), cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))

Builds `cell` on `view`: loads the page (a component of the page is registered first, and the page's `html-sample-model` block feeds its bindings), adds the style sheet of the cell's look over the page's own, sets the theme variant, colour scheme and text scale, and holds the state on the element the page offers (see [`get_entries`](#method-get-entries), `target`). Returns `{state, found, target, device}`, or an empty dictionary (and an error) for a cell of a page this gallery does not hold. The input device stays set for the state (a gamepad for `pad_focus`) until [`restore_input_device`](#method-restore-input-device).

<a id="method-clear-queue"></a>
### void clear_queue()

Stops drawing and forgets the cells that are waiting. The input device is given back.

<a id="method-compare-cell"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) compare_cell(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), image: [Image](https://docs.godotengine.org/en/stable/classes/class_image.html), golden_dir: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tolerance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.004, update: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = false)

Compares `image` with the golden of `cell`, `golden_dir/<cell id>.png`, as [`HtmlUITester.compare_golden`](HTML-CSS-UI-Class-HtmlUITester#method-compare-golden) does: `tolerance` is the share of pixels that may differ. With `update` the picture is written as the golden. A mismatch writes the picture and a diff to [`output_dir`](#property-output-dir)/&amp;lt;page>/ and returns `false`; [`get_last_failure`](#method-get-last-failure) says why.

<a id="method-get-entries"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] get_entries() const

The pages found by [`scan`](#method-scan), each as `{id, kind, title, path, tag, styles, variants, target, scheme_aware}`. `kind` is `screen` (a page in a `screens` folder), `component` (a sample page) or `page`. `styles` are the sheets of the nearest `styles/` folder, `variants` the theme variants the page's style sheets have rules for, `target` the element the states other than rest act on (empty when the page has nothing to act on), and `scheme_aware` says the page has rules for a colour scheme.

<a id="method-get-entry"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_entry(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

One of [`get_entries`](#method-get-entries) by its id, or an empty dictionary.

<a id="method-get-golden-path"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_golden_path(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), golden_dir: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The path of the golden picture of `cell`: `golden_dir/<cell id>.png`.

<a id="method-get-last-failure"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_last_failure() const

What the last [`compare_cell`](#method-compare-cell) found wrong, or an empty string.

<a id="method-get-problems"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_problems() const

What [`scan`](#method-scan) could not use: a folder that is not there, a component with no sample page.

<a id="method-get-queue-size"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) get_queue_size() const

The cells that are waiting or being drawn.

<a id="method-get-root"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_root() const

The folder of the last [`scan`](#method-scan).

<a id="method-get-state-names"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_state_names() static

The states of a cell: `rest`, `hover`, `focus`, `pressed`, `disabled` and `pad_focus`.

<a id="method-inspect-cell"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) inspect_cell(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))

Builds `cell` on a view that is not drawn, so a run with no window can check it, and returns what [`apply_cell`](#method-apply-cell) returns with `id`, `forced` (see [`HtmlView.get_forced_state`](HTML-CSS-UI-Class-HtmlView#method-get-forced-state)), `theme_variant`, `text_scale`, `color_scheme` and `disabled_present`. The input device is given back.

<a id="method-is-rendering"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_rendering() const

`true` while a cell is being drawn.

<a id="method-make-cells"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] make_cells(options: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) = {}) const

The cells of a combination. `options` may hold `entries` (page ids; all when missing), `states` (names; all), `styles` (`""` is the page's own look, a name is a sheet of the page's `styles/` folder, `"*"` is the page's own look and every sheet), `variants` (the same, for the page's theme variants), `schemes` (`""`, `"light"`, `"dark"`) and `scales` (text scales, `1.0` by default). A cell is `{id, entry, state, style, variant, scheme, scale}`; the id (for example `screens/pause_menu/hover--scifi--x1.5`) is also the path of its golden. A state other than rest is left out for a page with nothing to act on.

<a id="method-make-standard-cells"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[] make_standard_cells(entries: [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) = PackedStringArray()) const

The set the golden tier holds, for the pages in `entries` (all when empty): each page at rest in its own look, in every style of its `styles/` folder, in each of its theme variants other than dark and light, in dark and light when it is `scheme_aware`, and at 1.5 times the text; and every other state in its own look.

<a id="method-queue-cell"></a>
### void queue_cell(cell: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))

Adds `cell` to the queue. The gallery must be in the scene tree. Cells are drawn one at a time, each in a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html) of its own at [`cell_size`](#property-cell-size), and [`cell_rendered`](#signal-cell-rendered) gives the picture.

<a id="method-queue-cells"></a>
### void queue_cells(cells: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)[])

Adds every cell of `cells` to the queue.

<a id="method-restore-input-device"></a>
### void restore_input_device()

Gives back the input device that [`apply_cell`](#method-apply-cell) found.

<a id="method-scan"></a>
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) scan(root: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Reads the folder `root` and its sub-folders (not the ones that begin with a dot, `addons`, `tests` or `node_modules`) and returns the number of pages. A page is an `.html` file. A component is a page `<tag>.sample.html` next to its template `<tag>.html` and script `<tag>.gd`; the template stands in the gallery by its sample page, and a template with no sample is listed in [`get_problems`](#method-get-problems).

---
*Generated from `modules/html_ui/doc_classes/HtmlUIGallery.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
