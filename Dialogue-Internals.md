How the dialogue module is built, and the rules that keep its parts in step. Read this before you change `modules/dialogue/`, write a tool that edits `.talk` files, or want to know why something behaves as it does. For using the system, start at [Dialogue](Dialogue).

## The shape of it

```text
 .talk text ──parse──> Tree (statements) ──write──> .talk text
                        │      ▲
                        │      └── DialogueResource edit API (graph, importers, tools)
                        │
                        ├──> DialogueRunner (frame stack, Expression scope, memory) ──signals──> UI, game
                        │         ▲                │
                        │         │ DialogueObserver (the fuzzer)
                        │         └── DialogueBarks (a private runner, the pool ranking)
                        ├──> checker (get_problems, --dialogue-check)
                        └──> localisation, diff, lip sync, staging (read the tree or listen to the runner)
```

| Layer | Files | Job |
| --- | --- | --- |
| The tree | `dialogue_tree.{h,cpp}` | `DialogueTalk::Stmt` and `Tree`, the parser, the writer, the checker, `highlight_line()`. Everything about the file format is here, with no scene or runner types |
| The resource | `dialogue_resource.{h,cpp}` | `DialogueResource` (a `Tree` plus its text), the edit API, the resource format loader and saver |
| The runner | `dialogue_runner.{h,cpp}` | `DialogueRunner` (a frame stack over the tree), `DialogueScope`, the pool weighing barks use |
| Barks | `dialogue_barks.*`, `dialogue_actor.*` | `DialogueBarks` (the engine singleton) and `DialogueActor` (the node) |
| Voice and mouths | `dialogue_voice_bank.*`, `dialogue_lipsync*.{h,cpp}` | Recording lookup by line ID, lip sync tracks |
| Staging | `dialogue_staging.*` | Opt-in answers to cues |
| Review | `dialogue_check.*`, `dialogue_fuzz.*`, `dialogue_diff.*` | The command line checker, the fuzzer, the story diff |
| Import | `dialogue_import*.{h,cpp}` | `DialogueImporter`, one file for each format |
| The editor | `editor/` | The highlighter and the problems gutter, the Dialogue main screen (`dialogue_editor_dock`), the graph (`dialogue_graph_view`), the preview |
| Examples and tests | `examples/`, `tests/` | The six corpus files the tests read, and every `[Dialogue]` test |

The module is always on (`GDREGISTER_CLASS` at scene level) and the editor support is registered at editor level and compiled into editor builds only. There is no GDExtension and no extra dependency.

## The tree and the writer

A parsed file is a `Tree` of `Stmt`s. Every statement has a **number** (`0` is the top level) and a Dictionary form that the edit API trades in. The statement kinds are `comment`, `use_cast`, `speaker`, `node`, `pool`, `line`, `choices`, `choice`, `if`, `set`, `do`, `cue`, `jump` and `call`.

```gdscript
var talk := DialogueResource.new()
talk.source = "speaker marra \"Marra\"\nnode start {\n    marra (tired): Hello.  [once]  #id:mar-0001\n    - Yes.  [if coins > 1]  #id:mar-0002 {\n        -> END\n    }\n}\n"
var start := talk.find_node_id("start")              # 2
print(talk.get_children_ids(start))                  # [3, 6]: the line and a group of choices
print(talk.get_statement(3)["text"])                 # Hello.
print(talk.get_statement(6)["blocks"])               # [[4]]: the group's block 0 holds choice 4
```

A set of choices is one `choices` statement whose block 0 holds the `choice` statements. An `if` keeps its "then" in block 0 and its "else" in block 1. `get_statement(id)` returns every field (`type`, `text`, `speaker`, `mood`, `cond`, `once`, `fallback`, `locked`, `locked_reason`, the bark rules, `tags`, `props`, `blocks`, ...). `add_statement(parent, block, index, spec)` takes the same keys with a `"type"`, and `index = -1` is the end. `update_statement(id, {...})` changes fields, `move_statement` and `remove_statement` move and delete, and the helpers `add_node`, `add_pool`, `add_speaker`, `add_line`, `add_choice`, `add_jump`, `rename_node` (it renames jumps too) and `assign_line_ids` cover the common cases.

```gdscript
var cue := talk.add_statement(start, 0, 0, {"type": "cue", "name": "camera", "args": ["close_up"]})
talk.update_statement(3, {"text": "Hello again."})
print(talk.write())          # a cue line, then the line, with comments, blank lines and IDs as they were
```

### The writer and the parser are each other's inverse

`parse -> write -> parse` gives an equal tree, and `write` of the second is byte-equal to the first: comments, translator notes, blank lines, IDs and other tags, modifiers and node positions all survive (`Tree::equals` is the check, and the tests run it over every corpus file). That is why:

- a tool edits through the edit API and never by regex. The writer keeps what a regex cannot tell apart, such as a `{` in a line of text from a block;
- the graph can patch the text pane by the part that differs;
- an importer's output can be read back and checked.

A new statement kind or modifier needs: a parser case, a writer case, `Tree::equals`, `stmt_to_dictionary`, `stmt_apply_dictionary`, a checker case and a test in the round trip group. Bark rules (`cooldown`, `actor_cooldown`, `priority`/`has_priority`, `weight`, `interrupt`, `hold`) are statement fields and go in every one of those places, plus a field in the graph's details dialog.

### Loading never fails

A syntax error does not stop a `.talk` file loading. `Tree::parse` collects `Diagnostic`s (a code, a severity, a line and column), `is_valid()` says whether there were errors, and `get_problems()` runs the checker on top: unknown targets, undeclared speakers, duplicate IDs, expressions that do not parse, and so on. A runner refuses to start an invalid file.

### Text and graph are one thing

The graph editor builds any file with the edit methods, and its operations (`DialogueGraphView::op_*`) mutate the tree in place, so they return statement numbers and can be chained in a test. If you add syntax, add the way to make it without text (a row or a field in `dialogue_graph_view`) in the same commit, and a graph test for it. After each graph edit the text is written, parsed again and compared with the tree, and the edit is undone with a message if they differ.

## The runner

A runner is a **frame stack** over the tree. A `Frame` holds the file, the statement that owns the block (a node, a pool, a choice or an `if`), the block number, a program counter, and whether it was entered by `call` (so the end of it returns).

- `start()` pushes a frame for a node, picking the first node of that name whose `when` passes, and `_run()` executes statements until it reaches something that waits: a line (`P_LINE`), a set of choices, a `do` that returned a `Signal`, or the end. The state is one of `STATE_IDLE`, `STATE_RUNNING`, `STATE_LINE`, `STATE_CHOICES` and `STATE_WAITING`.
- A **generation** number changes on `start()` and `stop()`: a run that wakes up (from a `do` it was awaiting) and finds it changed gives up. That is how `stop()` is safe at any moment.
- **Expressions** are Godot `Expression`s, parsed once per text and cached. The base instance of every one is a `DialogueScope` whose `_get()` looks up a bare name in the conversation variables, then the context, then autoloads and singletons, and answers `seen()`. A name nothing has is `null`.
- **Memory** is plain data: `#node#<name>` visit counts, `#<line id>#once` flags, a pool's last line and cooldown times. `variables`, `memory` and the frames are what `get_save_state()` returns, with the clock, as numbers, strings, arrays and dictionaries only (no Objects, no `Ref`s). `set_save_state()` replays the line or choices the player was at without counting them twice, and returns `ERR_INVALID_DATA` if the file passed with it is not the one the save was made from (its path is compared with the state's `main`) or if the saved place is gone.
- **Errors** go to `error_raised` (or `ERR_PRINT` when nothing listens) and the conversation goes on where it can. A runner never throws a file's mistakes.
- **A bound page** sees read-only properties and one `changed` signal, emitted once per stop, not once per statement.
- **Costs.** A runner does no work while idle. A line costs one `Expression` parse for each `{}` and condition, cached. A whole file parses in about the time of its length: the six corpus files parse in under a millisecond each in the tests.

### Pools share one ranking

`weigh_pool`, `select_candidate` and `say_candidate` are the code that decides which line of a pool is said. `call some_pool` in a conversation and `DialogueBarks.trigger()` both go through them, so the two cannot drift apart. `DialogueBarks` owns a private `DialogueRunner` for this and keeps the clock, the history of traces and the host node that ticks actors. `quiet_depth` lets the "why not" trace ask a pool a question without reporting anything.

### Voice comes from the actor when there is one

`DialogueActor::play_voice` owns the positional player. The runner hands a line to the speaker's actor first (`voice_from_actors`) and only plays the recording itself when no actor takes it.

## Watching a runner: DialogueObserver

`DialogueObserver` (declared in `dialogue_runner.h`) is how the fuzzer sees a conversation without a second model of the language. Every hook has a default that does nothing, so a runner with no observer pays for one pointer test: `on_enter`, `on_line`, `on_choice_shown`, `on_choice_taken`, `on_choices_none`, `on_condition`, `on_dead_end`, `on_error`, plus two that let a tool answer for the game: `on_external` (answers an expression that calls into the game) and `on_do` (skips a `do`). A new runner statement kind that can be reached needs its hook there, or the fuzzer will call it unreached. A new statement kind also needs a key in `DialogueDiff`'s `item_key()`, a line in `describe()` and its fields in `field_diff()`.

## The editor

- `dialogue_editor.cpp`: `DialogueCodeHighlighter` (the syntax highlighter for the script editor and the Dialogue screen) and `DialogueCodeProblems` (the gutter icons and error counts, rechecked 0.5 s after typing stops).
- `dialogue_editor_dock.{h,cpp}`: the **Dialogue** main screen, with its menus (Node, Translate, Review), the Problems, Play, Find, Coverage and Changes tabs, and undo and redo through `EditorUndoRedoManager` (by whole text).
- `dialogue_graph_view.{h,cpp}`: a `GraphEdit`. A graph node for each `node` and `pool` and one for the speakers and `use cast` lines. Refreshes keep the controls of nodes whose text did not change. `set_coverage()` tints rows from a fuzz run.
- `dialogue_preview.{h,cpp}`: the Play panel, a `DialogueRunner` with a variables table whose every `Name.member` is a mock until set.

A `.talk` file opens on the Dialogue screen rather than the script editor. That needed one core change: `ScriptEditorPlugin::handles()` and `edit()` do not take `DialogueResource`, so the screen wins. Editor tests use the tag `[EditorTools]`, never `[Editor]`.

## Command line

| Option | Code | Notes |
| --- | --- | --- |
| `--dialogue-check` | `dialogue_check.cpp` | Also runs the fuzzer and the missing-translation checks. Built in editor builds only |
| `--dialogue-diff` | `dialogue_diff.cpp` | The story diff |
| `--dialogue-import` | `dialogue_import.cpp` | `DialogueImporter`. The formats are one file each: `_dialogic`, `_yarn`, `_ink`, `_articy` |

All three are registered in `main/main.cpp` next to their help lines.

## Rules for changing it

1. **The writer and the parser must stay each other's inverse** (above).
2. **The edit API and the text are one thing**: anything the text can say, the graph and the edit methods can make.
3. **A runner never throws a file's mistakes.**
4. **Save state is plain data.**
5. **A new class needs its XML** in `modules/dialogue/doc_classes/` with a description for every entry, and `config.py` lists the classes.
6. **A conversation reads the game through names**, and `cue` is how it talks back. Do not put game code in `do` for things a cue can say.
7. **Line IDs are the key** for translations, voice-over, analytics and the diff. An ID is never reused (`//@next-id`).

## Tests

```bash
bin/godot.linuxbsd.editor.x86_64 --headless --test --test-case="*[Dialogue]*"
```

| File | Covers |
| --- | --- |
| `tests/test_dialogue.h` | Parse and round trip of every corpus file, writer fidelity, the programmatic build, the checker, `--dialogue-check`, layout, and the runner (flow, once, loops, guards, fallback, cross-file jumps, `call`, pools, variables, `do` waiting, errors, save and load, an `HtmlView` bound to the runner) |
| `tests/test_dialogue_graph.h` (`[EditorTools]`) | A whole conversation built from the graph's own operations with no text, move, extract, rename and delete, a corpus file as nodes and wires |
| `tests/test_dialogue_barks.h` | Pools, bark rules, actors, bubbles, voice |
| `tests/test_dialogue_localisation.h` | IDs, POT and CSV, voice banks, recording scripts, pseudo-localisation |
| `tests/test_dialogue_staging.h`, `test_dialogue_lipsync.h` | Cues, framings, shots, tracks, mouths |
| `tests/test_dialogue_review.h` | The fuzzer, analytics, the diff |
| `tests/test_dialogue_import.h` | The four importers against `examples/import/` |

Also: the kit's dialogue tests (`modules/html_ui/kits/game_ui/tests/run.sh --only=talk`) and the agent guide's checker (`GUIDES=Dialogue-Agent-Guide.md docs/agents/tests/check_engine_guides.sh`). Prove a new test can fail: break the thing it tests once and see it go red. A new folder under `tests/` also goes into the tests unit in `scu_builders.py`.

## Further reading

- The agent guide, `docs/agents/Dialogue-Agent-Guide.md`, is the exact API and the traps, written for AI coding agents.
- The design notes in `webgpu_notes/pending/757.md` to `767.md` until they are folded into `webgpu_notes/TASKS.md`.

## See also

- [Dialogue](Dialogue)
- [Talk Syntax](Dialogue-Talk-Syntax)
- [Graph Editor](Dialogue-Graph-Editor)
- [Testing Tools](Dialogue-Testing-Tools)
