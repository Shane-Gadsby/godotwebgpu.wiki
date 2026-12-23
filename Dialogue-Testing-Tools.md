Five ways to find out what is wrong with a conversation before a player does: the **checker** (syntax and wiring), the **fuzzer** (what can never be reached, what can trap you), **coverage** (what a real playthrough or the fuzzer saw), **choice analytics** (what players chose) and the **story diff** (what changed in the story between two versions).

## The checker

`godot --headless --dialogue-check <file or folder>...` checks `.talk` and `.cast` files and prints one line for each problem, `file:line:column: severity: message [code]`. Take this file:

```text
// res://dialogue/bad.talk
speaker marra "Marra"

node start {
    marra: The lantern is failing.
    stranger: Who are you?  #id:bad-0002
    - Go on up.  #id:bad-0003 {
        -> stairs
    }
    - Stay.  #id:bad-0004 {
        set coins = 
    }
}
```

```bash
godot --headless --path . --dialogue-check res://dialogue/bad.talk --all
```

```text
res://dialogue/bad.talk:11:9: error: `set` needs a value after the operator. [parse.set]
res://dialogue/bad.talk:5:5: warning: This line has no `#id:` yet. Line IDs are what translations and voice-over are keyed by. [line.no_id]
res://dialogue/bad.talk:6:5: warning: The speaker `stranger` is not declared. Add `speaker stranger "Name"` or a cast file that has it. [speaker.undeclared]
res://dialogue/bad.talk:8:9: error: There is no node or pool called `stairs` in this file. [target.unknown]
1 file(s) checked: 2 error(s), 2 warning(s).
```

The exit code is 1, because there are errors. The flags:

| Flag | Effect |
| --- | --- |
| (none) | Exit code 1 on an error |
| `--strict` | Exit code 1 on a warning too |
| `--all` | Show information too |
| `--json` | Print JSON |
| `--fill-ids` | Add line IDs to the files first |
| `--missing-translations`, `--missing-audio`, `--locales de,fr`, `--voice-folder <dir>`, `--include-choices` | Report lines with no translation or recording ([Localisation and Voice](Dialogue-Localisation-and-Voice)) |
| `--fuzz 300` and its options | Run the fuzzer too (below) |

The same check is `DialogueResource.get_problems()`, which returns an Array of Dictionaries with `file`, `line`, `column`, `severity` (`error`, `warning` or `info`), `code` and `message`. The editor shows them in the Problems tab and in the script editor's gutter. It follows `use cast` and `file:node` references on disk.

A continuous-integration step is one line: `godot --headless --path . --dialogue-check res://dialogue --strict`.

## The fuzzer

`DialogueFuzzer` plays conversations headless, many times, and says what a player could never reach or get stuck in. It runs the real `DialogueRunner`, so there is no second model of the language to drift from it.

```gdscript
var fuzzer := DialogueFuzzer.new()
fuzzer.runs = 300                       # runs from each entry point (default 200)
fuzzer.seed = 7                         # the same seed on the same files gives the same report
fuzzer.max_steps = 400                  # lines and choices in one run before it counts as a loop with no way out
var report := fuzzer.fuzz([load("res://dialogue/marra.talk"), load("res://dialogue/keeper_hall.talk")])
print(fuzzer.get_text())                # file:line:column: severity: message [code]
```

**Entry points** are `start` (or the first node when there is none) and every pool, in each file. `entries` names others. A node that only another file jumps into is reported "unreached" when its file is fuzzed alone: pass both files.

**Made-up state.** The fuzzer reads the file's expressions to decide what the game could have. A name compared with a number gets that number, one more and one less, and others. A name compared with a string gets those strings. Any other name is true, false or nothing. A name used in arithmetic or an ordering is always a number. So `[if Player.coins == 7]` is reached, and a path that needs two different values at once is reported.

**What it does not run.** `do` commands are skipped, and an expression that calls a method or indexes something (`Lighthouse.has_oil()`) is answered at random, because a tool has no game to call. A condition like that is never reported as never true. The fuzzer cannot know that the game sets a variable the file reads: it says the condition is never true, and the message says what to check.

### Findings

| Code | Severity | Meaning |
| --- | --- | --- |
| `line.unreached`, `choice.never_shown`, `choice.always_locked`, `node.unreached`, `condition.never_true` | warning | Something no run reached |
| `dead_end` | warning | A jump to a node whose guards all fail, or a pool with nothing to say |
| `choices.none_available` | warning | Nothing could be picked in a group of choices |
| `loop.no_exit` | warning | A run still going after `max_steps`, or a loop of jumps that shows nothing for 200,000 steps |
| `runtime.error` | error | An expression failed, with the file, line and column. The conversation went on |
| `condition.never_false`, `choice.never_taken`, `fuzz.skipped` | info | `fuzz.skipped` is a file with syntax errors |

What hangs under an unreached condition, choice or node is not reported again. A condition is judged only when it was read 8 times or more.

### Coverage

`get_coverage()[path]` has, for each file: `lines` (source line to times said), `choices` (`{shown, enabled, taken}`), `conditions` (`{true, false, external}`) and `nodes` (`{line, entered, lines_total, lines_reached}`). The lines are those of `DialogueResource.write()`.

### From the command line and the editor

```bash
godot --headless --path . --dialogue-check --fuzz 300 --fuzz-seed 7 --fuzz-steps 400 --fuzz-entries start,bark --all --json
```

adds the findings to the checker's output and a summary line for each file. On the example conversations:

```bash
godot --headless --path . --dialogue-check res://dialogue/marra.talk res://dialogue/keeper_hall.talk --fuzz 50 --fuzz-seed 7 --all
```

```text
res://dialogue/marra.talk:32:9: warning: This line has no `#id:` yet. Line IDs are what translations and voice-over are keyed by. [line.no_id]
res://dialogue/marra.talk:50:1: info: Nothing in this file jumps or calls to `marra_greeting`, and it is not where the conversation starts (`start`). That is fine if the game starts it by name. [node.unreachable]
res://dialogue/marra.talk:31:5: warning: This choice was never shown to the player: (no text). [choice.never_shown]
res://dialogue/marra.talk:38:5: warning: `seen("keeper")` was never true. It was false all 23 time(s) the fuzzer read it. What is inside the `if` never ran. Is the name spelled the way the game spells it, or can the game ever make it true? [condition.never_true]
2 file(s) checked: 0 error(s), 3 warning(s).
Fuzzed 3 entry point(s), 50 run(s) each (150 in all, 711 steps), seed 7.
res://dialogue/marra.talk: lines reached 11/13, choices taken 4/5, conditions both true and false 4/5
res://dialogue/keeper_hall.talk: lines reached 2/2, choices taken 1/1, conditions both true and false 0/0
```

The `seen("keeper")` finding is the fuzzer saying the branch inside the `if` never ran: nothing in `marra.talk` leads back to `keeper` after a first visit, and inside a node `seen()` does not count the visit in progress. The last lines are coverage: how many lines were said, choices taken and conditions seen both ways.

The flags again: A runtime error is an error (exit code 1), the rest are warnings (`--strict` fails on them). `--json` adds a `fuzz` object with the coverage.

In the Dialogue screen, **Review > Play it many times (coverage)** fuzzes the open file as it is now, unsaved edits included. The **Coverage** tab lists the findings (double-click goes to the line). The graph shows each node's percentage of lines said, rows never reached in red, and choices shown and never picked in amber. Any edit clears the tint, because the lines would be stale: play it again. **Review > Clear the coverage** clears it by hand.

## Choice analytics

`DialogueRunner.choice_analytics(event)` is emitted right after `choice_made`, and only when something is connected. The runner does no network work: the game sends the event where it wants.

```gdscript
runner.analytics_variables = PackedStringArray(["Quest.met_keeper", "coins"])    # or the project setting dialogue/analytics/variables
runner.choice_analytics.connect(func(e: Dictionary) -> void: print("choice ", e["choice_id"], " after ", e["time_to_choose"], " s"))
```

The `event` Dictionary has:

| Key | Meaning |
| --- | --- |
| `conversation`, `start_node` | The file it was started in and the node |
| `file`, `node`, `line` | Where the choice is, and its source line |
| `line_id` | The line said just before the choices |
| `choice_index`, `choice_id`, `choice_text` | The choice made (the text is plain) |
| `sequence` | Choices made before in this conversation |
| `options`, `options_shown`, `options_locked` | Every option shown: `[{index, id, locked}]`, and the counts |
| `time_to_choose` | Seconds, real time |
| `variables` | Only the names in `analytics_variables` |

**Opt in.** `variables` holds only the names the project listed (a new runner starts with the project setting `dialogue/analytics/variables`, empty by default), each as the expression a conversation would write, with its value as plain data (objects are left out). A name nobody has is `null`. Nothing about the game's state leaves it unless a project names it. A locked choice cannot be chosen, so it is in `options` with `locked: true` and is never the choice made.

## The story diff

A normal text diff of a `.talk` file shows reflowed lines and reordered nodes. `DialogueDiff` reads two versions as **conversations** and says what changed in the story.

```gdscript
var diff := DialogueDiff.compare_with_git("res://dialogue/marra.talk")    # HEAD against the file now
print(DialogueDiff.to_text(diff))                                         # or DialogueDiff.to_html(diff, "Marra, week 12")
```

**How it matches.** Nodes by name (a renamed node is found by the line IDs inside it); lines and choices by `#id`; the rest by what they say. So an edited line is one `changed` (`text: "old" -> "new"`), a line that went to another node is one `moved` (`from_node`), a node or a choice is `added` or `removed`, and a changed condition, `set` value, `cue` argument, jump target, speaker name or node guard says what it was and what it is. A line with no ID is matched by place, so an edit in place is still a change. Comments, blank lines and `//@layout` are not changes. Put IDs on every line first: without them a moved line is a removal and an addition.

`diff` is `{old_name, new_name, empty, summary, changes}`. Each change is `{kind, what, node, id, old_line, new_line, old_text, new_text, context, from_node, details}`. The functions:

| Function | Use |
| --- | --- |
| `compare(old_text, new_text, old_name, new_name)` | Two strings |
| `compare_files(a, b)` | Two files |
| `compare_with_git(path, revision = "HEAD", current_text)` | A file against a git revision. A file git has not seen is compared with an empty one. With no git or no repository the result has an `error` |
| `to_text(diff)`, `to_html(diff, title)` | A text report, or a standalone page |
| `change_title(change)` | A one-line title for a change |

Say `marra_new.talk` is `marra.talk` with the first line reworded and the oil dearer:

```bash
godot --headless --path . --dialogue-diff res://dialogue/marra.talk res://dialogue/marra_new.talk
```

```text
Story changes: res://dialogue/marra.talk -> res://dialogue/marra_new.talk
0 added, 0 removed, 2 changed, 0 moved.

node start
  ~ line #mar-0001 (line 8)
      text: "The lantern is failing." -> "The lantern is nearly out."
  ~ choice #mar-0008 (line 25)
      condition: "Player.coins >= 3" -> "Player.coins >= 5"
```

Two changes, and they are changes to the story: one line says something else, and one choice has a different condition. A text diff would also show every line you reflowed.

```bash
godot --headless --dialogue-diff old.talk new.talk [--html] [--json] [--out file]
godot --headless --path <project> --dialogue-diff --git [files] [--rev <revision>]
```

With `--git` and no files, every changed or new `.talk` file is compared with the last commit. The exit code is 1 only when a file cannot be read.

In the Dialogue screen, **Review > Compare with the git version (HEAD)** or **Compare with another file...** fills the **Changes** tab (double-click a change to go to its line), and **Save the changes as an HTML page** writes `res://dialogue/diffs/<name>.changes.html`, a review page for a writer's lead or a translator.

## What to run when

| When | Run |
| --- | --- |
| Every save | The editor's Problems tab |
| Every commit, in CI | `--dialogue-check --strict`, and `--fuzz` if you have the time |
| Before a release | `--fuzz 1000` over every file together, and `--missing-translations --missing-audio` |
| Reviewing a writer's change | `--dialogue-diff --git`, or **Review > Compare with the git version** |
| After launch | `choice_analytics` events, to find the choices nobody takes |

## See also

- [Talk Syntax](Dialogue-Talk-Syntax#checker-codes) for the checker's codes
- [Graph Editor](Dialogue-Graph-Editor)
- [Internals](Dialogue-Internals) for how the fuzzer watches the runner
