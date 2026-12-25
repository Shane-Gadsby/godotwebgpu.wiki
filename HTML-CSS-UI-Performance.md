What a page costs to style, lay out and paint, what is incremental, and how to keep a screen cheap.

## The numbers

Measured natively on the module's perf test, a game screen of a HUD, a ten-column inventory grid and a list of rows:

| Work | Time |
| --- | --- |
| Style and layout of the whole page, 1,219 elements, from scratch | 6.5 ms |
| Style and layout after a localised edit (a class toggled, a text changed, a bar's width set) | 0.007 to 0.04 ms |

The first is the cost of opening a screen, or of a change that touches everything (a viewport resize, a stylesheet reload).
The second is the cost of what a game does every frame: update a health bar, flash a slot, change a counter. Those cost
microseconds, so you can drive a HUD from script without thinking about it.

The web template grows by 271 KB brotli (2.7 percent) for the wasm, and a project that has no `HtmlView` pays nothing at run
time.

## How a frame goes

`HtmlView` runs four stages, and each runs only when something changed:

```
DOM changes --> style --> layout --> paint --> canvas items
```

- **Style** recomputes only the elements whose rules, classes, attributes or inherited values changed. Selector matching uses
  an ancestor Bloom filter, and elements whose cascade picks the same declarations under the same parent style share one
  computed style, so a long list of alike rows is cheap.
- **Layout** is incremental where it can be confined: a change is laid out again inside the nearest enclosing box that has
  a fixed pixel width and height (a block, flex or grid container in the normal flow), because nothing outside such a box
  can see a change inside it. A change that could leak out, or that is not under any fixed-size box, lays out the whole
  page. That is why fixed-size panels, slots and bars make edits cheap.
- **Paint** produces a display list that is turned into canvas items, so culling, batching and the renderer's own cost are
  those of ordinary 2D nodes.
- Transitions and animations run on the style values they change and cost only the stages that value touches: `opacity` and
  `transform` need no layout.

Incremental style and incremental layout are tested to give exactly the result of a full pass
(`--test --test-case="*[HtmlUI][Perf]*"`), so they are an optimisation you cannot see, not a different layout.

## Keeping it cheap

- **Change what changed.** Update the page when game state changes, not every frame. A `set_style("width", ...)` on a bar
  costs microseconds; rebuilding a list with `inner_html` every frame costs a full layout of that list.
- **Prefer classes to inline styles** for the look, and `transform` and `opacity` for movement and fades. Animating `width`,
  `margin` or `top` lays out on every frame; animating `transform` does not.
- **Fixed sizes make edits local.** Put a fixed `width` and `height` on the panels, slots and bars that change, so a change
  inside one is laid out inside it and nothing else. An element that sizes to its content inside a content-sized parent can
  send the change up the whole chain (see below).
- **Do not create thousands of rows.** A list of a few hundred rows is fine. For more, keep a window of visible rows and
  rewrite their text as the list scrolls, or page it.
- **Cache `HtmlElement` handles** in `_ready()` rather than calling `query_selector()` per update.
- **Avoid reading layout straight after writing it.** `get_bounding_rect()` after a change forces layout at that point.
  Batch the writes, call `update_now()` once, then read.
- **Big shadows and gradients are paint cost, not layout cost.** Dozens of large blurred `box-shadow`s on a Mobile or web
  target are drawn like any other 2D shader work; keep them to the elements that need them.
- **An idle view costs next to nothing.** A view with nothing changed or timed does no work of its own each frame. Focus, an animation or a transition, video, polled bindings, text effects, input prompts, an HDR 2D viewport and a screen reader keep it working every frame.
- **Fonts:** one `@font-face` per weight you use. Every distinct family, weight and size is shaped and cached once.

## Offscreen passes, and switches for comparing

A rounded `overflow: hidden` clip holding only boxes, text, images and simple layers takes no offscreen pass, nor does
a `filter` of colour functions that cannot clamp (`brightness` up to 1, `grayscale`, `saturate` and `contrast` up to 1,
`invert`). Another clip, a blur, a drop shadow, a mask, a material or a blend mode keeps it.

Each shortcut has an environment switch (`0` turns it off; editor and debug templates only): `GODOT_HTML_UI_ORDER`
(draw reordering), `_ATLAS` (image atlas), `_SHADOW_RING`, `_COPY_RECT` (copy only a layer's rectangle),
`_QUIET_LAYERS` (render still layers once), `_GROW` (grow the data texture in place), `_SHADER_CLIP` and `_FOLD_FILTER`
(the two above), and `_IMG_SHADOW`.

## On the web

The module runs the same code in the wasm build, in the no-threads, threaded and separate render thread exports. Style and
layout run on the main thread with the game's scripts; paint submits canvas items, which the render thread (when separate)
draws. On a phone, the costs above are several times larger, so the same rules count for more: fixed sizes, few elements
changing at once, `transform` for movement.

## Pictures that change, and the image cache

A picture file that changes on disk (a save thumbnail or avatar in `user://`, mod art) is read again by itself:
its modified time and length are looked at about once a second, and a missing picture is tried again when the file
turns up. Every view that uses it lays out and paints again. A file rewritten at the same length inside one second
looks unchanged; call `view.reload_image("user://thumb.png")` for that.

Loaded pictures are kept up to the project setting `html_ui/images/cache_megabytes` (64). Over that, pictures no
view draws are dropped, least recently used first. A picture a view draws is never dropped, and `0` keeps nothing
that is not drawn.

## Views made during play

A new view costs the load, the parse and the first style and layout. A view that is made again and again and is
driven by its model alone (damage numbers, name tags, pickups) can be kept:

```gdscript
var tag := HtmlView.from_pool("res://ui/damage_number.html")  # a kept view of the page, or a new one
tag.model = {"amount": 12, "crit": true}
tag.size = Vector2(120, 40)
add_child(tag)
# When it has done its job (an animationend, a timer):
if not tag.release_to_pool():
    tag.queue_free()
```

A pooled view is the same as a new one for the same model, and costs about a quarter less to make. After
`release_to_pool()` returns `true` the view belongs to the pool: do not use or free it. A view that was given input,
had its page changed by script, or has children, a script or signal connections is not taken, and
`get_pool_refusal()` says why. Pages with form controls, media, `<canvas>`, `<iframe>`, `<godot-slot>`, components,
`bind:html`, `bind:value` or `bind:checked` are never pooled. `HtmlView.clear_pool()` frees the kept views.

## Style edits and script writes

Editing a `<style>` or a theme variable restyles only what the changed rules match (`sheet_edits` and
`sheet_edit_marked` in `get_update_stats()`; `sheet_rebuilds` counts the whole jobs). Keep rules that a script changes
in their own sheet, outside `@media`. A number, length or colour that a script or Tween writes to an inline style is
patched in place, so animating one from script is cheap.

## Keeping glyphs between runs

A web page with large text spends part of its first frames making MSDF glyphs. The project setting `html_ui/text/glyph_cache_folder` (empty, so off, by default) keeps them, and the next run puts them back before the first draw, which saved about 60 ms on a page with a large heading and menu. The text looks exactly the same.

- A `user://` folder helps returning visitors. It is the browser's IndexedDB on the web.
- A `res://` folder helps a first visit too. Fill it by running from the editor on the same engine build as the export template, and add `*.msdfcache` to the export preset's filters for non-resource files.

## Source positions

Every view remembers where each element, text node and attribute came from in the page's source, for DevTools and for the line numbers in binding warnings. A game that never opens those tools can turn off the `html_ui/debug/keep_source_spans` project setting (on by default). This saves about 44 bytes per element: a view of 401 elements went from 1,527,269 to 1,509,637 bytes (1.2%, measured in an editor build on x86-64). The page behaves the same, but warnings then give no line number and DevTools cannot show source positions or edit the page's HTML file. The editor's own previews always keep them.

## Layout accuracy

A faster layout would be worth little if it were wrong, so the other number to know is the parity one. Every box of 288
fixture pages (block, inline, flex, grid, positioning, floats, forms and whole game screens) is compared with Chrome 159's
`getBoundingClientRect()`, text fragments included, and all 288 match within 0.5 px. The harness is
`modules/html_ui/tests/parity/run.sh`.

## Still to come

- Incremental layout under auto-sized ancestors. An edit inside an ancestor whose size depends on its content lays out the
  ancestor chain; making that as local as the fixed-size case is open.
- Style sharing across more siblings than it covers today.

## See also

- [HTML + CSS UI](HTML-CSS-UI)
- [HTML + CSS UI Scripting](HTML-CSS-UI-Scripting)
- [HTML + CSS UI CSS Support](HTML-CSS-UI-CSS-Support)
