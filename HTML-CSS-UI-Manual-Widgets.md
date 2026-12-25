Tabs, split panes, menus and trees. The first three need no script: give the elements their ARIA roles and the engine
adds the keyboard, gamepad and pointer behaviour of the ARIA authoring practices and keeps the attributes up to date.
In a web browser these roles only name the elements to a screen reader.

## Tabs

```html
<div role="tablist" aria-label="Sections">
    <button role="tab" id="t-video" aria-selected="true" aria-controls="p-video">Video</button>
    <button role="tab" id="t-audio" aria-controls="p-audio">Audio</button>
</div>
<section role="tabpanel" id="p-video" aria-labelledby="t-video">Video settings</section>
<section role="tabpanel" id="p-audio" aria-labelledby="t-audio" hidden>Audio settings</section>
```

Arrows along the list, Home and End change the tab; the shoulder buttons and Ctrl+PageUp/PageDown change it from the
list, its panels and the rest of the page. `data-activation="manual"` on the list only moves the focus with the arrows,
and Enter or Space selects. The list gets a cancelable `change` event with the new index in `detail` and `new_value`.

## Split panes

A focusable `role="separator"` between two flex children:

```html
<div class="split">
    <div id="left"></div>
    <div role="separator" tabindex="0" aria-orientation="vertical" aria-valuenow="30"
         aria-valuemin="10" aria-valuemax="80" aria-label="Resize the list"></div>
    <div id="right" style="flex: 1; min-width: 0"></div>
</div>
```

Drag it, or use the arrows (`data-step` percent, 5), Home, End and Enter (collapse and restore). On a pad, A grabs it,
the D-pad moves it and A or B lets go. `aria-valuenow` is the first pane's size in percent; `data-persist="name"` keeps
it between runs.

## Menus

```html
<div role="menubar" aria-label="Main">
    <button role="menuitem" popovertarget="file-menu" aria-haspopup="menu">File</button>
</div>
<div id="file-menu" role="menu" popover>
    <button role="menuitem">New</button>
    <button role="menuitemcheckbox" aria-checked="true">Show grid</button>
    <button role="menuitem" popovertarget="recent-menu" aria-haspopup="menu">Recent</button>
</div>
<div id="recent-menu" role="menu" popover><button role="menuitem">Level 1</button></div>
```

Arrows, Home, End, type-ahead, Escape and the B button work as in a desktop menu; a submenu opens beside its menu.
Check and radio items toggle `aria-checked` and get a `change` event (a separator ends a radio group).

## Trees with columns: `<ui-tree>`

A UI kit component (**Project > Tools > Add UI Kit...**), the counterpart of `Tree`, built on a virtual list so it
stays fast with 100,000 nodes.

```html
<ui-tree label="Inventory" bind:attr.nodes="items" bind:attr.columns="columns" checkboxes multiple></ui-tree>
```

```css
ui-tree { height: 20rem; }
```

`nodes` is an Array of Dictionaries (`id`, `name`, `children`, `expanded`, `checked` and one key per column).
`columns` is an Array of Dictionaries (`key`, `title`, `width`, `min_width`, `editable`, `sortable`, `resizable`). Call
`refresh()` after changing the data yourself; the tree writes `expanded`, `checked` and edited cells back. Attributes:
`label`, `checkboxes`, `multiple`, `sortable="false"`, `resizable="false"`.

The keys are those of an ARIA treegrid (arrows, Home, End, Page Up and Down, `*`, type-ahead, Space, Enter, F2 to
edit), and the header sorts and resizes. Signals on the component: `selection_changed`, `activated`, `toggled`,
`edited`, `checked`, `sorted`, `column_resized`. Rows are 32 px; there is no drag to reorder, no cell-to-cell keyboard
movement and no icons or buttons in cells.

A grid of your own made of `div`s can say its size and position to a screen reader with `aria-rowcount`,
`aria-colcount`, `aria-rowindex`, `aria-colindex`, `aria-level`, `aria-posinset` and `aria-setsize`.
