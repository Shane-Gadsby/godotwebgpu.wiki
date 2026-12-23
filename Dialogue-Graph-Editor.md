The **Dialogue** main screen: a `.talk` file as text and as a node graph at once, with problems, a play preview and a project-wide find. Everything you can write in the text you can make in the graph, and the other way round.

Double-click a `.talk` or `.cast` file in the FileSystem dock to open it here, or press **New conversation...** on the screen's start page. **Node > Open in the script editor** opens the same file as plain text in the script editor, which highlights it and marks problem lines in the gutter but has no graph.

## The screen

| Area | What it does |
| --- | --- |
| Toolbar: **Save**, **Play** | **Play** runs the conversation from the node under the text cursor (or `start`) |
| **Node** menu | New node, rename, move the selected lines into a new node, delete, **Tidy the graph**, **Add line IDs**, open in the script editor, import dialogue |
| **Translate** menu | Line IDs for every conversation, translation templates, recording scripts and pickups ([Localisation and Voice](Dialogue-Localisation-and-Voice)) |
| **Review** menu | Play it many times (coverage), compare with the git version or another file ([Testing Tools](Dialogue-Testing-Tools)) |
| **Text**, **Graph**, **Panel** | Show or hide each part. Writers can hide the graph, designers the text |
| Problem count, **Find** field | The count opens the Problems tab. **Find** searches every `.talk` file in the project |
| Bottom panel | **Problems**, **Play** (the preview with its variables), **Find**, and the **Coverage** and **Changes** tabs of the Review menu |

## Text and graph are one file

The two views do not hold two copies. They show one tree.

- A **graph edit** changes the tree in place, writes it out as text, and patches the text pane by the part that differs, so your text cursor and scroll position stay where they were.
- A **typed edit** is parsed after 0.3 seconds of rest and the graph refreshes. A graph node whose text did not change keeps its controls, so the graph does not flicker or lose your place while you type.
- After every graph edit the text is parsed again and compared with the tree. If they ever differ, the edit is undone and a message says so. A graph edit cannot write a file the parser would read differently.
- **Undo and redo** are the editor's. They work by whole text, so a typed edit and a graph edit undo in the order you made them.
- **Node positions** are kept at the end of the file in `//@layout` lines. A file with none is laid out in columns from `start`, but nothing is saved until you move a node or run **Tidy the graph**, so opening a file never changes it.

```text
//@layout start 0 0
//@layout keeper 420 0
//@next-id 15
```

`//@next-id` records the highest line ID number given, so an ID is not reused after a line is deleted. A tool that writes `.talk` files can leave both footer lines alone.

## Building a conversation in the graph

Everything below is the graph alone: no typing in the text pane.

1. **Right-click empty space** and choose **New node here...**, and name it `start`.
2. The node is a card of rows, one for each statement in it, with three buttons at the foot: **+ Line**, **+ Choice** and **+ More...** (an `if`, `set`, `do`, `cue`, jump, call or comment).
3. A **line** row has the speaker (a menu of the declared speakers, **New speaker...** to add one), a mood field and the text. A **choice** row has the text and a **[ ]** button for the rest.
4. Press **...** on a row for **Add below** and the other kinds, **Add inside** (a reply under a choice, a line under an `if`), **Move up** and **Move down**, **Details...**, **Move this and what follows into a new node...** and **Delete**.
5. A **jump** or **call** row has an output dot. **Drag it onto another node** to set its target, or **onto empty space** to make a new node and wire it. A jump to `END` ends the conversation.
6. A node with a jump is wired to its target. Right-click a jump to the next node in another file and choose **Open that file**.
7. The **Cast and speakers** card holds the `speaker` declarations and `use cast` lines of the file. **+ Speaker** declares someone who can speak, **+ Cast file** uses the speakers of a `.cast` file.

The **Details** dialog is where the modifiers live:

| Field | Applies to | Written as |
| --- | --- | --- |
| Only if | line, choice | `[if Player.coins >= 3]` |
| Once | line, choice | `[once]` |
| Fallback | choice | `[fallback]` |
| Locked, Reason | choice | `[locked "Costs 3 coins"]` |
| Cooldown, Actor cooldown, Priority, Weight, Interrupt, Hold | a pool and its lines | the [bark rules](Dialogue-Actors-and-Barks#bark-rules) |
| Translator note | line, choice | a `//:` line above it |
| Tags | line, choice | `#id:mar-0001 #camera:wide` |

The button on a line or choice shows `[ ]` when it has no modifiers and `[*]` when it has some. The **ID** of each line shows at the end of its row, or "no ID" when it has none. `id` keys translations and voice-over, so leave it be.

Pools (the barks) are cards too. Their menu has **Bark rules...**, and a pool's lines have the same **[ ]** button. A node's `when` guard is a field in its header.

## Problems

The **Problems** tab lists what the checker found, with the line and column. Clicking one moves the text and the graph to it. A **Fix** button repairs the common ones:

| Problem | The fix |
| --- | --- |
| A jump to a node that does not exist (`target.unknown`) | Makes the node |
| A speaker nobody declared (`speaker.undeclared`) | Declares the speaker |
| A line with no ID (`line.no_id`) | Adds line IDs |
| An ID used twice (`line.id_duplicate`) | Gives the second a new ID |

The full list of codes is on the [Talk Syntax](Dialogue-Talk-Syntax#checker-codes) page. The same checker runs from the command line as `--dialogue-check`.

## Play

**Play** runs a `DialogueRunner` from the node under the cursor (or from a node's own **Play from here**). The panel lists:

- the path taken: the lines and choices as they come, with **Next** to go on and a button for each choice (a locked one shows its reason), and `-- finished (end)` when it is over;
- a **Name / Value** table of every `Name.member` the file reads or sets. Each is a mock until you type a value, so you can try a branch by setting `Player.coins` to 5;
- **Visits**, the visit count of each node, so you can see what `seen()` will say;
- **Play again** (starts the same node, keeping what was said and set) and **Forget everything** (a fresh game: what was said, chosen and set, and the values).

The preview's text menu has the pseudo-localisation modes (**Text as written**, **Accents**, **Long text**, **Accents and long text**), to check a box against longer languages. The UI kit's talk box is not drawn in the preview: the list and the buttons are enough to try a conversation, and the box needs the kit's tokens.

## Find

Type in the toolbar's **Find** field and press Enter. It searches every `.talk` file in the project (the open one as it is in the editor, unsaved edits included). Double-click a result to open it at the line.

## Size

A graph lays out and draws every control each time the view changes. A node of typical shape (two lines, two choices, a `set` and two jumps) costs about 49 controls. A file of up to about 100 nodes is comfortable. A file of a few hundred nodes is slow to open and to pan. For a larger conversation split it into several files (`file:node` jumps and `use cast` are made for that), use **Find** and the text pane to move around, and keep the graph for the part you are working on.

## Doing the same from code

Every graph operation is one `DialogueResource` edit method, and the graph is a thin layer over them. A tool, a test or an importer builds a conversation the same way:

```gdscript
var talk := DialogueResource.new()
talk.add_speaker("keeper", "Marra")
var start := talk.add_node("start")
talk.add_line(start, "keeper", "The lantern is failing.", "tired")
var ask := talk.add_choice(start, "I will.")
talk.add_line(ask, "keeper", "Then take it.")
talk.add_jump(ask, "END")
talk.assign_line_ids("lan")
talk.set_node_position("start", Vector2(40, 20))
print(talk.write())
```

See [Internals](Dialogue-Internals) for the full list of edit methods.

## See also

- [Dialogue](Dialogue)
- [Talk Syntax](Dialogue-Talk-Syntax)
- [Testing Tools](Dialogue-Testing-Tools)
- [Internals](Dialogue-Internals)
