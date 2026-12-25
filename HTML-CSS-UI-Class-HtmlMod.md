**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

**Experimental:** this class may be changed or removed in future versions.

A mod for [HtmlView](HTML-CSS-UI-Class-HtmlView) pages: a folder with a manifest, read by [HtmlMods](HTML-CSS-UI-Class-HtmlMods).

## Description

Made by [`HtmlMods.scan`](HTML-CSS-UI-Class-HtmlMods#method-scan) and [`HtmlMods.load_mod`](HTML-CSS-UI-Class-HtmlMods#method-load-mod). The folder holds a `mod.json`:

```text
{
  "id": "dark-shop",
  "name": "Dark shop",
  "version": "1.2.0",
  "api": 1,
  "scripts": "full",
  "pages": { "shop": { "html": "pages/shop.html", "script": "pages/shop.gd" } },
  "sheets": ["theme.css"],
  "components": { "card": { "html": "components/card.html", "script": "components/card.gd" } }
}
```

`id` is lower case letters, digits, `-` and `_`, starting with a letter. `api` is the mod format the mod was written for ([`HtmlMods.MOD_API_VERSION`](HTML-CSS-UI-Class-HtmlMods#constant-mod-api-version)). `scripts` is what the mod *asks* for, `"none"` (the default), `"sandboxed"` or `"full"`; it is never what the mod gets, which is the developer's policy ([`HtmlMods.get_script_policy`](HTML-CSS-UI-Class-HtmlMods#method-get-script-policy)). A mod that ships scripts and does not ask for them has them left out. A page or a component is a file name, or an object with `"html"` and an optional `"script"` (`.gd` or `.gdb`). Every path is inside the mod's folder; one that is not is left out and told in [`get_messages`](#method-get-messages).

A page's script becomes the page's model, so `on:click="buy(3)"` calls it. A component is registered under the tag `id-name` (`dark-shop-card`), so a mod cannot shadow a tag of the game or of another mod, and a view that shows a mod expands only that mod's components and the game's (for a mod without the [`HtmlMods.SCRIPTS_FULL`](HTML-CSS-UI-Class-HtmlMods#constant-scripts-full) policy, only those [`grant_component`](#method-grant-component) names). A mod cannot contain scenes or resources, which can carry scripts.

A mod that does not get [`HtmlMods.SCRIPTS_FULL`](HTML-CSS-UI-Class-HtmlMods#constant-scripts-full) is confined, whether it ships scripts or not. Its components are shown only in views with [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox) on. Anywhere but the mod's own pages ([`load_page`](#method-load-page)) the markup of its templates, and what its sandboxed scripts write as HTML, is inert: nothing in it is bound, its `on:` attributes never run, its links are not reported, and its `for`, `popovertarget` and submit buttons act only on its own elements. Its scripts listen with [`HtmlElement.add_event_listener`](HTML-CSS-UI-Class-HtmlElement#method-add-event-listener). What the game puts in a component's `slot` stays the game's own. A confined mod's page cannot call the script of the scene its view is in. No sandboxed page may call a method whose name starts with `_` (see [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox)), a mod's own private methods included: its markup names public ones. Each try counts against a sandboxed mod's limit of refused operations.

What else a confined mod's markup is kept from: it places the game's components only after [`grant_component`](#method-grant-component); events from it reach the game's handlers only when they are the player's input (pointer, mouse, touch, key, wheel, focus and gesture events), with the mod's component as their target, while `change`, `input`, `submit` and the rest stop there; its controls are no part of a form of the game's; its style sheets go only into sandboxed views ([`add_style_sheets`](#method-add-style-sheets)); and what the game binds (`bind:attr.name`) into a sandboxed component of its own reaches the script as copies, with objects, [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)s and [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html)s `null`.

On a page of the game's a confined mod's component also stays inside its own box. The component element is given paint and layout containment (`contain: layout style paint`), so nothing in it paints or is clicked outside it, `position: fixed` is fixed to the component and `z-index` counts inside it; an inline component is laid out as `inline-block` and a table as a block. The component's own style sheets apply inside it only, may set on the component element what changes its size and contents but not what moves it, stacks it or paints outside it (`min-*`, `max-*`, `vertical-align`, `position`, `margin`, `z-index`, `transform`, `box-shadow`, `outline`, `filter`, `animation` and the like), register no `@property`, and keep their `@layer` names to themselves. Its markup opens no popover over the page. Its sandboxed scripts set no `id`, `name`, `class` or style on an element the game wrote, the component element included, and do not animate one. The game's queries ([`HtmlView.get_element_by_id`](HTML-CSS-UI-Class-HtmlView#method-get-element-by-id), [`HtmlView.query_selector`](HTML-CSS-UI-Class-HtmlView#method-query-selector)) do not find its elements.

To cap a confined component's size, give the component element `max-width` and `max-height` in your own CSS, in pixels or viewport units: they limit its whole border box, the mod cannot override them, and its padding and borders are cut to fit inside. Without them the component is as large as it asks. The picker of a `<select>` the mod wrote opens over your page, so it and its options are styled by the user agent's and your sheets only, and inherit from where the component sits. Your sheets also style what is inside the component: a mod that uses your class names gets your rules.

The sheets the game adds with [`add_style_sheets`](#method-add-style-sheets) are confined the same way.

## Methods

| Returns | Method |
| --- | --- |
| `Error` | [add_style_sheets](#method-add-style-sheets)(view: [HtmlView](HTML-CSS-UI-Class-HtmlView)) |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_component_names](#method-get-component-names)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_component_tag](#method-get-component-tag)(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const |
| [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) | [get_configured_policy](#method-get-configured-policy)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_disabled_reason](#method-get-disabled-reason)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_folder](#method-get-folder)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_grant_names](#method-get-grant-names)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_granted_components](#method-get-granted-components)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_id](#method-get-id)() const |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [get_manifest](#method-get-manifest)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_messages](#method-get-messages)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_name](#method-get-name)() const |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) | [get_page_names](#method-get-page-names)() const |
| [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) | [get_policy](#method-get-policy)() const |
| [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) | [get_requested_policy](#method-get-requested-policy)() const |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_version](#method-get-version)() const |
| `Error` | [grant](#method-grant)(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), object: [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)) |
| void | [grant_component](#method-grant-component)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_disabled](#method-is-disabled)() const |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [is_valid](#method-is-valid)() const |
| `Error` | [load_page](#method-load-page)(view: [HtmlView](HTML-CSS-UI-Class-HtmlView), page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [revoke](#method-revoke)(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)) |
| void | [revoke_component](#method-revoke-component)(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) |
| void | [unload](#method-unload)() |

## Method Descriptions

<a id="method-add-style-sheets"></a>
### `Error` add_style_sheets(view: [HtmlView](HTML-CSS-UI-Class-HtmlView))

Adds the style sheets of the manifest's `sheets` to `view`, a view of the game's. A mod without the [`HtmlMods.SCRIPTS_FULL`](HTML-CSS-UI-Class-HtmlMods#constant-scripts-full) policy needs [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox) on, and `ERR_UNAUTHORIZED` is returned otherwise: a `url()` in them could load a resource that carries a script. Its sheets are dropped again if the sandbox is turned off. A [`HtmlMods.SCRIPTS_FULL`](HTML-CSS-UI-Class-HtmlMods#constant-scripts-full) mod's sheets can restyle, cover or hide anything in the view: add them only where the mod may change how your page looks.

Without that policy the sheets style only what the mod wrote inside its own components, as their component sheets do: not the game's elements, not the picker of a `<select>` the mod wrote, and on a component element only what a component sheet may set there. Their `@keyframes` and `@font-face` lose to the game's of the same name, they register no `@property`, and their `@layer` names are their own. Nothing is confined while the view shows the mod's own page ([`load_page`](#method-load-page)). A mod that themed the game's elements this way no longer does: the game links such a sheet itself, if it trusts it.

Use this method, never [`HtmlView.add_stylesheet_string`](HTML-CSS-UI-Class-HtmlView#method-add-stylesheet-string) with the file's text, which the view would take as the game's own.

<a id="method-get-component-names"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_component_names() const

The names of the components the manifest lists, sorted.

<a id="method-get-component-tag"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_component_tag(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) const

The tag a page of the mod writes for the component `name` (`id-name`), or an empty String.

<a id="method-get-configured-policy"></a>
### [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) get_configured_policy() const

What the developer set for this mod (see [`HtmlMods.get_script_policy`](HTML-CSS-UI-Class-HtmlMods#method-get-script-policy)).

<a id="method-get-disabled-reason"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_disabled_reason() const

Why the sandboxed scripts of this mod were switched off, or an empty string.

<a id="method-get-folder"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_folder() const

The mod's folder.

<a id="method-get-grant-names"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_grant_names() const

The names [`grant`](#method-grant) was called with and that have not been taken back.

<a id="method-get-granted-components"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_granted_components() const

The tags [`grant_component`](#method-grant-component) was called with and that have not been taken back.

<a id="method-get-id"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_id() const

The manifest's `id`, empty when the manifest is not valid.

<a id="method-get-manifest"></a>
### [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) get_manifest() const

The manifest as it was read.

<a id="method-get-messages"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_messages() const

What is wrong with the mod or was left out of it: a bad manifest, a path outside the folder, scripts the policy refuses. A page of the mod shows the same in its console.

<a id="method-get-name"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_name() const

The manifest's `name`, or the id.

<a id="method-get-page-names"></a>
### [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) get_page_names() const

The names of the pages the manifest lists, sorted.

<a id="method-get-policy"></a>
### [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) get_policy() const

What the developer's policy allows the mod's scripts after the platform's limits ([`HtmlMods.SCRIPTS_FULL`](HTML-CSS-UI-Class-HtmlMods#constant-scripts-full) is refused on a web export unless the project allows it, and [`HtmlMods.SCRIPTS_SANDBOXED`](HTML-CSS-UI-Class-HtmlMods#constant-scripts-sandboxed) needs the GDScript module). A mod that asks for sandboxed scripts runs them sandboxed whatever this says.

<a id="method-get-requested-policy"></a>
### [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) get_requested_policy() const

What the manifest asks for in `scripts`. A request only: it never raises what the mod gets.

<a id="method-get-version"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_version() const

The manifest's `version`.

<a id="method-grant"></a>
### `Error` grant(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), object: [Object](https://docs.godotengine.org/en/stable/classes/class_object.html))

Hands this mod's sandboxed scripts an object of the game's, as its API. A script that declares a member variable called `name` (`var api`, without a type, or typed [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) or [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)) finds it there: in instances already made and in new ones before `_init()` runs. Fails with `ERR_INVALID_PARAMETER` when `object` has no script, or `name` is not an identifier or starts with `_`.

```gdscript
# The game. ModApi is a script of the game's; only what it declares is usable.
var mod := HtmlMods.load_mod("user://mods/dark-shop")
mod.grant("api", ModApi.new())
mod.load_page(view, "shop")

# The mod's script.
var api
func buy(id):
    api.buy(id)
```

The script does not get the object but a stand-in with:

- the methods and signals the object's own script declares, none starting with `_`. No properties, and nothing of the engine class it extends.
- values that cross copied: arrays, dictionaries and packed arrays the script changes are its own copy, and arrays it passes in are copies too.
- no way to the rest of the game: an object returned or sent with a signal is `null` unless it was granted to this mod too (then it is that grant's stand-in), and a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) or [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) of the game's is `null`. A method that `await`s returns `null`: report its result with a signal.

A [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) the script passes in (a callback) is wrapped, so that what the game calls it with is filtered the same way. An object of the mod's own passed in arrives as itself, and comes back as `null`.

A grant gives the mod everything those methods can do with any argument, so write them as for a player who is trying to cheat: check types and ranges, and never take a path, a method name or an expression from the mod. The method runs as the game's code: markup it writes with [`HtmlElement.inner_html`](HTML-CSS-UI-Class-HtmlElement#property-inner-html), handlers, bindings and game components included, is trusted like any other the game writes, so never put a string from the mod into markup (use [`HtmlElement.text_content`](HTML-CSS-UI-Class-HtmlElement#property-text-content)). A callback of the mod's that the method calls still writes as the mod. A grant is to this [HtmlMod](HTML-CSS-UI-Class-HtmlMod) only, and does nothing for a mod whose scripts are not sandboxed ([`get_policy`](#method-get-policy)).

<a id="method-grant-component"></a>
### void grant_component(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Lets the markup of a mod without the [`HtmlMods.SCRIPTS_FULL`](HTML-CSS-UI-Class-HtmlMods#constant-scripts-full) policy place the component `tag`, one of the game's or another mod's. Without this such a mod places only its own components. The component does what you wrote it to do with whatever attributes the mod gives it. Call it before the mod's page or component is shown.

<a id="method-is-disabled"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_disabled() const

True when the mod's sandboxed scripts passed a limit and no longer run. See the project settings `html_ui/mods/sandbox/*`. [`HtmlMods.load_mod`](HTML-CSS-UI-Class-HtmlMods#method-load-mod) on the folder again gives them another go.

<a id="method-is-valid"></a>
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) is_valid() const

Whether the manifest has a usable `id` and `api`. A mod that is not valid registers nothing and has no pages.

<a id="method-load-page"></a>
### `Error` load_page(view: [HtmlView](HTML-CSS-UI-Class-HtmlView), page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Shows the page `page` in `view`: the view becomes sandboxed with the mod's folder as its only root, it expands only this mod's components and the game's, the mod's style sheets are added, and the page's script, when the policy lets scripts load, is the view's [`HtmlView.model`](HTML-CSS-UI-Class-HtmlView#property-model) (otherwise the model is cleared). What the mod lost to the policy is told in the view's console. Call it once per view and mod: the style sheets are added each time.

<a id="method-revoke"></a>
### void revoke(name: [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html))

Takes back what [`grant`](#method-grant) gave as `name`. The mod's variables are set to `null`, and what its scripts kept (the stand-in, a method taken from it, a signal connection) does nothing from then on. An object that is freed leaves its grant just as useless.

<a id="method-revoke-component"></a>
### void revoke_component(tag: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Takes back what [`grant_component`](#method-grant-component) granted. Components already shown stay.

<a id="method-unload"></a>
### void unload()

Unregisters the mod's components. Views that show them keep what they have until they load another page. Every grant is taken back (see [`grant`](#method-grant)).

---
*Generated from `modules/html_ui/doc_classes/HtmlMod.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
