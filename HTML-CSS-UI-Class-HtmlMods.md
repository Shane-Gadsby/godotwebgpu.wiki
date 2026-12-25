**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**Experimental:** this class may be changed or removed in future versions.

Finds and loads mods for [HtmlView](HTML-CSS-UI-Class-HtmlView) pages, and holds the developer's policy for the scripts mods ship.

## Description

A mod is a folder with a `mod.json` manifest, usually under `user://mods` (the project setting `html_ui/mods/folder`). It can hold pages, style sheets, components and the scripts of both. See [HtmlMod](HTML-CSS-UI-Class-HtmlMod) for the manifest.

**The developer decides what a mod's scripts may do, never the mod.** A mod's manifest only says what it asks for. The policy is one of [`ScriptPolicy`](#enum-scriptpolicy): [`SCRIPTS_NONE`](#constant-scripts-none) (the default: scripts are not loaded at all), [`SCRIPTS_SANDBOXED`](#constant-scripts-sandboxed) (scripts run in GDScript's safe mode, with limits), and [`SCRIPTS_FULL`](#constant-scripts-full) (scripts run as the game's own code, with engine access: for mods you wrote or reviewed). A policy is set for a mod id, for a *source* (every mod under a folder), or for all mods; the id wins over the source, the longest source folder wins over a shorter one, and the default is the project setting `html_ui/mods/default_script_policy`.

```
HtmlMods.set_source_policy("res://official_mods", HtmlMods.SCRIPTS_FULL)
HtmlMods.set_source_policy("user://mods/workshop", HtmlMods.SCRIPTS_NONE)
for mod in HtmlMods.scan():
    if mod.is_valid():
        print(mod.get_name(), " ", mod.get_version())
var mod := HtmlMods.load_mod("user://mods/dark-shop")
mod.load_page($HtmlView, "shop")
```

The pages of a mod are always sandboxed views (see [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox)), whatever the script policy: a page's own expressions are not scripts. On a web export [`SCRIPTS_FULL`](#constant-scripts-full) is refused unless the project setting `html_ui/mods/allow_full_on_web` is on, because a full script there can reach `JavaScriptBridge.eval()`, which runs any JavaScript in the game's page.

## Methods

| Returns | Method |
| --- | --- |
| void | [clear_policies](#method-clear-policies)() static |
| [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) | [get_default_script_policy](#method-get-default-script-policy)() static |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_mods_folder](#method-get-mods-folder)() static |
| [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) | [get_script_policy](#method-get-script-policy)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| [HtmlMod](HTML-CSS-UI-Class-HtmlMod) | [load_mod](#method-load-mod)(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static |
| [HtmlMod](HTML-CSS-UI-Class-HtmlMod)[] | [scan](#method-scan)(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static |
| void | [set_default_script_policy](#method-set-default-script-policy)(policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static |
| void | [set_mod_policy](#method-set-mod-policy)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static |
| void | [set_mod_script_policy](#method-set-mod-script-policy)(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static |
| void | [set_source_policy](#method-set-source-policy)(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static |
| void | [set_source_script_policy](#method-set-source-script-policy)(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static |

## Enumerations

<a id="enum-scriptpolicy"></a>
### enum ScriptPolicy

<a id="constant-scripts-none"></a>
- **SCRIPTS_NONE** = `0`  
  Scripts are not loaded at all, not even compiled (a script's `static var` initializers run when it compiles). The mod's pages, style sheets, files and components without scripts work. The default. A mod without [`SCRIPTS_FULL`](#constant-scripts-full) is confined: its components are shown only in views with [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox) on, and outside the mod's own pages their markup is inert (no `bind:`, `{{ }}` or `on:`, so it cannot read or call the game).
<a id="constant-scripts-sandboxed"></a>
- **SCRIPTS_SANDBOXED** = `1`  
  Scripts run in GDScript's safe mode: no engine classes, singletons, files, resources or nodes, and of [HtmlElement](HTML-CSS-UI-Class-HtmlElement), [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) and [HtmlComponent](HTML-CSS-UI-Class-HtmlComponent) only an allow list of methods. They run only in views with [`HtmlView.sandbox`](HTML-CSS-UI-Class-HtmlView#property-sandbox) on. This stops a script from reaching outside; it only *limits* one that tries to hog the game: scripts that pass a limit (the project settings `html_ui/mods/sandbox/*`: script size, loop turns and calls per call, time per frame, memory, printed lines, refused operations) are switched off, see [`HtmlMod.is_disabled`](HTML-CSS-UI-Class-HtmlMod#method-is-disabled). A call that would make a very large String or array is refused, and so is comparing, hashing, printing or copying containers that hold each other so often that it would take too long (over 4 Mi elements in one go). Only source is loaded, never compiled `.gdc` files, and a script that is too long or nested too deeply (128 levels of brackets and blocks, a tree of 512, 256 inner classes, or constants and variables whose initializers add up to a depth of 4096) does not compile. There are no RIDs: an object cannot be turned into one. The memory figure is an estimate, and compiling is not timed. A mod that asks for sandboxed scripts runs confined even under [`SCRIPTS_FULL`](#constant-scripts-full). Needs the GDScript module.
<a id="constant-scripts-full"></a>
- **SCRIPTS_FULL** = `2`  
  Scripts run as the game's own code, with full engine access: `OS`, files, the scene tree. Only for mods you wrote or have reviewed. On a web export it needs the project setting `html_ui/mods/allow_full_on_web`.

## Constants

<a id="constant-mod-api-version"></a>
- **MOD_API_VERSION** = `1`  
  The version of the mod format this engine reads. A manifest with a higher `"api"` number is refused.

## Method Descriptions

<a id="method-clear-policies"></a>
### void clear_policies() static

Forgets every policy set in code: the mod ids, the sources and the default set by [`set_default_script_policy`](#method-set-default-script-policy). The project setting applies again.

<a id="method-get-default-script-policy"></a>
### [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) get_default_script_policy() static

The policy for a mod that no id and no source names: the one set with [`set_default_script_policy`](#method-set-default-script-policy), else the project setting `html_ui/mods/default_script_policy` ([`SCRIPTS_NONE`](#constant-scripts-none) unless changed).

<a id="method-get-mods-folder"></a>
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_mods_folder() static

The folder [`scan`](#method-scan) looks in without an argument: the project setting `html_ui/mods/folder`, `user://mods` by default.

<a id="method-get-script-policy"></a>
### [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy) get_script_policy(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

What the developer set for the mod `id` that lives in `folder`: its own policy, else the one of the longest source folder that holds `folder`, else the default. This is the configured policy; what a mod really gets is [`HtmlMod.get_policy`](HTML-CSS-UI-Class-HtmlMod#method-get-policy), after the platform's limits.

<a id="method-load-mod"></a>
### [HtmlMod](HTML-CSS-UI-Class-HtmlMod) load_mod(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) static

Reads the manifest in `folder` and registers the mod's components under the tag `id-name`. A component's script is loaded only when the policy allows it. Returns `null` when the folder has no `mod.json`. A mod with a bad manifest is returned too, with [`HtmlMod.is_valid`](HTML-CSS-UI-Class-HtmlMod#method-is-valid) false and the reasons in [`HtmlMod.get_messages`](HTML-CSS-UI-Class-HtmlMod#method-get-messages).

<a id="method-scan"></a>
### [HtmlMod](HTML-CSS-UI-Class-HtmlMod)[] scan(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) = "") static

Reads the manifest of every mod folder in `folder` (default [`get_mods_folder`](#method-get-mods-folder)), sorted by folder name. Nothing is registered and no script is loaded, so it is safe to run on mods the player has just installed, to list them.

<a id="method-set-default-script-policy"></a>
### void set_default_script_policy(policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static

Sets the policy for every mod that no id and no source names.

<a id="method-set-mod-policy"></a>
### void set_mod_policy(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static

Old name of [`set_mod_script_policy`](#method-set-mod-script-policy).

<a id="method-set-mod-script-policy"></a>
### void set_mod_script_policy(id: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static

Sets the policy of the mod with this id. It wins over the policy of the mod's source folder. Use it to pin one reviewed mod to [`SCRIPTS_FULL`](#constant-scripts-full) in a folder otherwise given less.

<a id="method-set-source-policy"></a>
### void set_source_policy(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static

Old name of [`set_source_script_policy`](#method-set-source-script-policy).

<a id="method-set-source-script-policy"></a>
### void set_source_script_policy(folder: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), policy: [ScriptPolicy](HTML-CSS-UI-Class-HtmlMods#enum-scriptpolicy)) static

Sets the policy of every mod whose folder is inside `folder` (the game's own mods, a workshop folder). A longer source folder wins over a shorter one.

---
*Generated from `modules/html_ui/doc_classes/HtmlMods.xml` by `modules/html_ui/docs/make_wiki_class_ref.py`. Edit the XML, not this page.*
