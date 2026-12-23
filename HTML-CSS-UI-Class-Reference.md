Every class the HTML and CSS UI module adds, in the layout of Godot's own class reference. These pages are
generated from the module's documentation XML, the same text the editor's built-in help shows (press F1 and
search for the class).

| Class | Summary |
| --- | --- |
| [CssStyleSheet](HTML-CSS-UI-Class-CssStyleSheet) | A `.css` file loaded as text. |
| [HtmlAnimation](HTML-CSS-UI-Class-HtmlAnimation) | One animation of an [HtmlView](HTML-CSS-UI-Class-HtmlView): the Web Animations `Animation` and its effect in one object. |
| [HtmlComponent](HTML-CSS-UI-Class-HtmlComponent) | Optional base class for the script of an HTML component. |
| [HtmlCss](HTML-CSS-UI-Class-HtmlCss) | The CSS properties of one [HtmlElement](HTML-CSS-UI-Class-HtmlElement) as Object properties, so a [Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html) or an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) can drive them. |
| [HtmlDataTransfer](HTML-CSS-UI-Class-HtmlDataTransfer) | The data of one drag and drop in an [HtmlView](HTML-CSS-UI-Class-HtmlView), shared by every drag event. |
| [HtmlDocument](HTML-CSS-UI-Class-HtmlDocument) | A `.html` file loaded as text. |
| [HtmlElement](HTML-CSS-UI-Class-HtmlElement) | A script handle to one element of an [HtmlView](HTML-CSS-UI-Class-HtmlView). |
| [HtmlEvent](HTML-CSS-UI-Class-HtmlEvent) | A DOM event delivered to listeners and `on:` handlers of an [HtmlView](HTML-CSS-UI-Class-HtmlView). |
| [HtmlGlyphFx](HTML-CSS-UI-Class-HtmlGlyphFx) | One glyph of a text, as an [HtmlTextEffect](HTML-CSS-UI-Class-HtmlTextEffect) sees it. |
| [HtmlInputGlyphs](HTML-CSS-UI-Class-HtmlInputGlyphs) | The glyphs `<godot-input>` draws for keys and buttons, per device family. |
| [HtmlPointer3D](HTML-CSS-UI-Class-HtmlPointer3D) | A laser pointer for [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) panels: an XR controller, a gaze, a pinch or any aimed [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html). |
| [HtmlScreenStack](HTML-CSS-UI-Class-HtmlScreenStack) | A stack of [HtmlView](HTML-CSS-UI-Class-HtmlView) screens: the top one is active, the ones below are inert and keep their focus. |
| [HtmlSoundTheme](HTML-CSS-UI-Class-HtmlSoundTheme) | The named sounds an [HtmlView](HTML-CSS-UI-Class-HtmlView) plays for hover, press, focus, dialogs, value changes, drags and errors. |
| [HtmlTextEffect](HTML-CSS-UI-Class-HtmlTextEffect) | A text effect written in a script, for `-godot-text-effect`. |
| [HtmlUITester](HTML-CSS-UI-Class-HtmlUITester) | Drives an [HtmlView](HTML-CSS-UI-Class-HtmlView) the way a player does, for a game's own tests. |
| [HtmlView](HTML-CSS-UI-Class-HtmlView) | Shows an HTML document laid out and painted with CSS. |
| [HtmlView3D](HTML-CSS-UI-Class-HtmlView3D) | An [HtmlView](HTML-CSS-UI-Class-HtmlView) page on a surface in the 3D world: a panel, a curved screen or any mesh with UVs. |
| [HtmlViewTransition](HTML-CSS-UI-Class-HtmlViewTransition) | A running view transition of an [HtmlView](HTML-CSS-UI-Class-HtmlView): the page animating from its old state to its new one. |
| [LottieTexture](HTML-CSS-UI-Class-LottieTexture) | A Lottie animation as a [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html), for 2D and 3D, with no [HtmlView](HTML-CSS-UI-Class-HtmlView) needed. |
| [StyleBoxCss](HTML-CSS-UI-Class-StyleBoxCss) | The [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html) a `Theme.stylesheet` makes for a box that a [StyleBoxFlat](https://docs.godotengine.org/en/stable/classes/class_styleboxflat.html) cannot show. |

## Editor internals

These classes belong to the editor's HTML and CSS tooling: the UI main screen and the script editor's support for
`.html` and `.css` files (completion, hover, navigation, problems, breadcrumbs, rename). They exist only in the
editor, and are registered so that the editor's own scenes and the module's tests can reach their signals. A game
or a plugin has no need of them.

| Class | Summary |
| --- | --- |
| [EditorHtmlLanguage](HTML-CSS-UI-Class-EditorHtmlLanguage) | The HTML and CSS language service of the editor: the project index of names that completion, navigation, and the color swatches read. Editor only, internal. |
| [HtmlBreadcrumbBar](HTML-CSS-UI-Class-HtmlBreadcrumbBar) | The bar under an `.html` or `.css` text that shows where the caret is, as a trail of elements or rules. Editor only, internal. |
| [HtmlBreadcrumbs](HTML-CSS-UI-Class-HtmlBreadcrumbs) | Keeps the breadcrumb trail of a code editor and places its [HtmlBreadcrumbBar](HTML-CSS-UI-Class-HtmlBreadcrumbBar). Editor only, internal. |
| [HtmlCodeColors](HTML-CSS-UI-Class-HtmlCodeColors) | Color swatches at the end of the lines of an `.html` or `.css` text. Editor only, internal. |
| [HtmlCodeEditor](HTML-CSS-UI-Class-HtmlCodeEditor) | The HTML and CSS language support of one code editor: it holds the analyzed document the other helpers read. Editor only, internal. |
| [HtmlCodeHighlighter](HTML-CSS-UI-Class-HtmlCodeHighlighter) | The syntax highlighter of .html, .htm and .css files in the script editor and the HTML UI screen's Source view. Editor only, internal. |
| [HtmlCodeHover](HTML-CSS-UI-Class-HtmlCodeHover) | Hover documentation in the code of an .html or .css text. Editor only, internal. |
| [HtmlCodeNavigation](HTML-CSS-UI-Class-HtmlCodeNavigation) | Go to declaration, find usages, and rename in the code of an `.html` or `.css` text. Editor only, internal. |
| [HtmlCodeProblems](HTML-CSS-UI-Class-HtmlCodeProblems) | The problems found in an `.html` or `.css` text, underlined and listed. Editor only, internal. |
| [HtmlGoToDialog](HTML-CSS-UI-Class-HtmlGoToDialog) | The dialog that searches the symbols or the files of the project's HTML and CSS and goes to the one you choose. Editor only, internal. |
| [HtmlOutlineProvider](HTML-CSS-UI-Class-HtmlOutlineProvider) | The structure of an .html or .css file in the script editor's outline panel. Editor only, internal. |
| [HtmlRenameDialog](HTML-CSS-UI-Class-HtmlRenameDialog) | The dialog that renames a name in the project's HTML and CSS, with a preview of every change. Editor only, internal. |
| [HtmlUsagesPanel](HTML-CSS-UI-Class-HtmlUsagesPanel) | The bottom panel that lists where a name is used in the project's HTML and CSS, grouped by file. Editor only, internal. |
| [ThemeVariantPreview](HTML-CSS-UI-Class-ThemeVariantPreview) | Project > Tools > Preview Theme Variant: shows the editor's running scenes in another theme variant or font scale without changing the project. Editor only, internal. |
