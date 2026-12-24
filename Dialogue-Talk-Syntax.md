Every construct of the `.talk` language, with an example of each. A `.talk` file is plain text. Blocks use braces, `{ ... }`: there is no indentation form. Indentation is four spaces and the writer sets it, so you never have to line things up.

## A file at a glance

```text
// res://dialogue/marra.talk
// Speakers can be declared in another file.
use cast "res://dialogue/lighthouse.cast"
speaker marra "Marra" portrait:res://art/marra.png color:#e6b450 voice:marra_low

node start {
    cue camera close_up marra
    marra (tired): The lantern is failing.  #id:mar-0001
    //: She means the lamp, not a person. A note for the translator, kept with the next line.
    marra (hopeful): Will you carry it?  #id:mar-0002
    - I will.  #id:mar-0003 {
        set Quest.lantern = "carried"
        marra: Then take it, [b]and mind the wick[/b].  #id:mar-0004
        -> END
    }
    - Not today.  [once]  #id:mar-0005 {
        -> start
    }
    - I can buy oil.  [if Player.coins >= 3] [locked "Costs 3 coins"]  #id:mar-0006 {
        set Player.coins -= 3
    }
    - [fallback]  #id:mar-0007 {
        marra: Go on up.  #id:mar-0008
    }
}

// A guard: the first node of this name whose `when` passes is the one that starts.
node keeper  when Quest.met_keeper {
    if seen("keeper") {
        marra: I told you.  #id:mar-0009
    } else if Player.coins > 10 {
        marra: You look rich.  #id:mar-0010
    } else {
        marra: Welcome.  #id:mar-0011
    }
    call shared:crew_groan // Runs another node, then comes back here.
}

// Barks: one line is picked, not played in order.
pool marra_greeting  [cooldown 20s] {
    marra: Evening.  [once]  #id:mar-0012
    marra: Cold, isn't it?  [if Player.coins == 0 and Weather.raining]  [priority 1]  #id:mar-0013
    marra: Mind the stairs.  [cooldown 60s] [weight 3]  #id:mar-0014
}
```

## Top level

A file is a list of these, in any order.

| Construct | Meaning |
| --- | --- |
| `// text` | A comment, on a line of its own or after code on a line (see "Comments after code"), kept by the tools |
| `//: text` | A note for the translator, attached to the next line or choice |
| `use cast "path"` | Loads speakers from a `.cast` file |
| `speaker id "Name" key:value...` | Declares someone who can speak |
| `node name [when expr] {` | A named block of the conversation |
| `pool name [rules] {` | A set of bark lines, one of which is picked |

## Comments after code

A comment can follow code on the same line. It is kept by the tools like any other comment, and the graph editor and the writer put it back where it was.

```text
speaker marra "Marra" portrait:res://art/marra.png // The path holds a // and it is not a comment.

node start  when Quest.open { // A header takes one after its `{`.
    set Player.coins -= 3 // The oil.
    do Lighthouse.dim_lamp() // Quoted text is not read: do Game.open("http://x // y")
    cue camera close_up marra // The shot.
    call crew // Runs it, then comes back.
    if Player.coins > 3 { // So does an `if`.
        marra: Take it.  #id:com-0001 // After a line's ID.
    } else if Player.coins > 0 { // And an `else if`.
        marra: Take half.  [once]  #id:com-0002 // After a modifier.
    }
    - I will.  [once]  #id:com-0003 { // On a choice with a body.
        -> END // At a jump.
    }
}

node crew {
    marra: See http://example.com // This stays in the line, it is speech.  #id:com-0004
    -> END
}
```

- **Code** (`use`, `speaker`, `node`, `pool`, `if`, `else if`, `set`, `do`, `cue`, `call` and `->`): a `//` that has white space before it, and is outside double quotes (outside single quotes too in an expression), starts a comment. `res://a.png` and `http://x` have no white space before their `//`, so they stay as they are.
- **Speech** (a line, or a choice's text): speech can hold a `//` (a web address, a pause mark), so a `//` in it is text. A comment after a line or choice starts at a `//` with white space before it **that follows a modifier (`[once]`), a tag or an ID (`#id:mar-0001`), or the `{` of a choice with a body**. Without one of those, `marra: Hi // note` says `Hi // note`. The writer puts every comment of a line after its ID, so a file that has IDs always has a place for one.
- **An escape for speech.** If a `//` in speech follows a word that looks like a tag or a modifier (`Look #cool // that`), write `\//`: `marra: Look #cool \// that`. The backslash is dropped when the file is read, and the writer adds it by itself where it is needed. Speech that really holds a backslash and then `//` after white space is written with one more backslash, which the writer does for you.
- **`}` lines** (`}`, `} else {`) cannot take a comment. The checker says so (`parse.close`). Put it on the line that opens the block, or above.
- A comment on a line that is not a comment line is the text after the `//`, with no `//` of its own. The scripting API's `get_statement()` returns it under `comment`, and `add_statement()` and `update_statement()` take it. A line or choice with nothing for the comment to follow (no modifier, tag or ID) has it written on a line above instead, because writing it after the text would make it part of the speech.

Two footer lines are kept by the tools: `//@layout name x y` (a node's place in the graph) and `//@next-id N` (the highest line ID given). A writer can leave them alone.

## Speakers and cast files

```text
// res://dialogue/crew.cast
speaker dockhand "Dockhand" color:#7fb3d5
speaker skipper "Skipper" color:#d98c5f
```

```text
// res://dialogue/docks.talk
use cast "res://dialogue/crew.cast"
speaker narrator ""
speaker you "You" side:left sprite:res://art/you.png sprite_afraid:res://art/you_afraid.png

node start {
    narrator: A gull watches.  #id:doc-0001
    dockhand: Morning.  #id:doc-0002
}
```

A `speaker` line is the id used in lines, an optional display name, and any number of `key:value` properties. A `.cast` file holds only `speaker` lines (and comments), and is how several conversations share their cast.

Some properties mean something to the engine and the kit: `portrait`, `color`, `voice` (a sound's name for the game), `side` (a visual novel puts the speaker left or right), `sprite` and `sprite_<mood>` (the visual novel's picture), `portrait_<mood>` (replaces `portrait` while a line has that mood) and `actor` (the name a recording script groups by). Any other key is yours: it reaches the page in `line_started`'s dictionary and `get_line()`.

A line whose speaker is not declared is a warning (`speaker.undeclared`), silent while a `use cast` file cannot be read.

## Nodes

```text
speaker narrator ""

node start {
    narrator: The harbour is quiet.  #id:nod-0001
    -> evening
}

node evening  when Clock.hour >= 18 {
    narrator: The lamps are lit.  #id:nod-0002
}

node evening {
    narrator: It is not evening yet.  #id:nod-0003
}
```

A node is entered by name, by `runner.start(talk, "name")`, by a jump (`-> name`) or by `call name`. Several nodes may share a name with different `when` guards: the first whose `when` passes is the one that starts, so put the guarded ones first. A `when` that is true for no node of the name makes `start()` return `ERR_UNAVAILABLE` and a jump end the conversation (`finish_reason` is `unavailable`). The checker warns when an earlier node of the same name has no `when` and so always wins (`node.shadowed`).

A node that is entered by nothing in the file is fine if the game starts it by name, and the checker says so only as information (`node.unreachable`).

## Lines

```text
speaker marra "Marra"

node start {
    marra: Plain.  #id:lin-0001
    marra (tired): With a mood.  #id:lin-0002
    marra: Hello, {Player.name}. You have {Player.coins} coins.  #id:lin-0003
    marra: [b]Bold[/b], [i]italic[/i] and [color=red]red[/color].  #id:lin-0004
    marra: Hold on[pause=500] a moment.  #id:lin-0005
    marra: Only sometimes.  [if Player.coins > 0] [once]  #id:lin-0006 #camera:wide #important
}
```

| Part | Meaning |
| --- | --- |
| `marra` | The speaker's id (declared, or from a cast file) |
| `(tired)` | An optional mood. It reaches the UI: the kit's box sets `data-mood` on the page and changes a portrait with `portrait_<mood>` |
| the text | Anything after `:`. May hold BBCode, and `{expression}` is replaced by its value |
| `[once]`, `[if expr]` | The line is skipped when it has been said, or when the condition is false |
| `#id:lin-0006` | The line's ID, for translations and voice-over |
| `#camera:wide`, `#important` | Tags. `#key:value` or a bare `#word`; they reach the game in `line["tags"]` (a bare tag's value is an empty string) |

A tag is one word: `#dir:soft and slow` is not a tag, and stays in the line's text together with every tag before it (an `#id` too, so the line has no ID); write `#dir:soft` and put a longer direction in a `//:` note. Modifiers in square brackets and tags can come in any order at the end of the line. A bracketed word that is not a modifier is left in the text, so BBCode works.

The text is shown as HTML for a page (`html`: BBCode as markup), as plain text for a log or a screen reader (`plain`), and as written (`text`, with `{expression}` already replaced). The kit's box turns `[b] [i] [u] [s] [color] [font_size]` and the like into markup, `[pause=500]` into a typewriter pause of that many milliseconds, `[wait]` into a pause until accept, and drops `[speed=..]`.

## Choices

```text
speaker keeper "Marra"

node start {
    keeper: Will you carry the lantern?  #id:cho-0001
    - I will.  #id:cho-0002 {
        set Quest.lantern = "carried"
        keeper: Then take it.  #id:cho-0003
        -> END
    }
    - Not today.  [once]  #id:cho-0004 {
        keeper: Then it goes dark with me.  #id:cho-0005
        -> start
    }
    - I can buy oil.  [if Player.coins >= 3] [locked "Costs 3 coins"]  #id:cho-0006 {
        set Player.coins -= 3
        -> start
    }
    - [fallback]  #id:cho-0007 {
        keeper: You have said everything. Go on up.  #id:cho-0008
        -> END
    }
    keeper: This line follows the choices when a reply ends without a jump.  #id:cho-0009
}
```

Consecutive `- text {` items are one set of choices. The runner stops at them until `choose(index)`. A choice's body is a block and plays when it is taken. When a body ends with no jump, the conversation goes on with whatever follows the whole set.

| Modifier | Meaning |
| --- | --- |
| `[if expr]` | Hidden when the condition is false |
| `[locked "reason"]` | With `[if]`: shown greyed with the reason instead of hidden. The runner refuses to take it (`choose()` returns `false`) |
| `[once]` | Removed after it is taken |
| `[fallback]` | Shown only when nothing else can be chosen. Its text may be empty |

A choice with no way out (no line, no jump, no `set`) is information (`choice.dead_end`): it ends the conversation, which is fine if you meant it.

## Commands

| Command | Meaning |
| --- | --- |
| `set name = expr` | Assign. Also `+= -= *= /=`. `name` is a conversation variable or a path into the context (`Quest.lantern`) |
| `do expr` | Call into the game: `do Lighthouse.dim_lamp()`. It is awaited when it returns a `Signal` or a coroutine |
| `cue name args...` | Tell the game something: `cue camera close_up marra`. Becomes the runner's `cue` signal |
| `if expr {` ... `} else if expr {` ... `} else {` ... `}` | A branch |
| `-> node` | Jump to a node (does not come back) |
| `-> file:node` | Jump into another file, `file.talk` beside this one or in `res://dialogue/` |
| `-> END` | End the conversation |
| `call node` or `call file:node` | Run a node (or a pool) and come back here when it ends |

```text
speaker marra "Marra"

node start {
    // A conversation variable, and a field of an object the game passed.
    set coins = 2
    set Quest.visits += 1
    do Lighthouse.dim_lamp()
    cue sound lamp_hum
    if coins > 1 and not seen("start") {
        marra: Your first visit, and you are rich.  #id:cmd-0001
    } else if coins > 0 {
        marra: Welcome back.  #id:cmd-0002
    } else {
        marra: Empty pockets.  #id:cmd-0003
    }
    call shared:crew_groan
    marra: Back from the call.  #id:cmd-0004
    -> END
}
```

- `do` waits for a `Signal` or a coroutine and nothing else. A `do` that returns a number or an object does not wait. Do not put game code in `do` for things a cue can say.
- `set` on a name that nothing has reports an error through `error_raised` (or prints it) and the conversation goes on.
- `cue` arguments are words; quote one with spaces: `cue say "two words"`.

## Expressions

Conditions (`[if ...]`, `if`, `when`), `set` values, `do` and `{...}` in text are Godot `Expression`s, read against, in order:

1. the runner's conversation **variables** (made by `set`);
2. the **context** passed to `start()`: an Object (its properties and methods), a Dictionary (its keys), or an Array of them, searched in order;
3. the project's **autoloads** and the engine's singletons;
4. otherwise `null`.

An optional thing is simply falsy: `Quest.met_keeper` with no `Quest` in the context is `null`. A name that is there but has no such member is an error (a Dictionary context must hold every key the file reads).

| Built in | Meaning |
| --- | --- |
| `seen("node")` | How many times a node was entered. Inside node `x`, `seen("x")` does not count the visit in progress, so `if seen("keeper")` at the top of `keeper` means "I was here before" |
| `seen("pool")` | How many times a pool played |
| the usual `Expression` functions | `randf()`, `randi_range(1, 6)`, `str()`, `["a", "b"].pick_random()` and so on |

`seen()` counts per runner, and is saved with it.

## Pools and barks

```text
use cast "res://dialogue/harbour.cast"

pool dockhand_passing  [cooldown 20s] {
    dockhand: Morning.  [if Clock.hour < 12]  #id:poo-0001
    dockhand: Mind the rope.  #id:poo-0002
    dockhand (annoyed): You again.  [if seen("dockhand_passing") > 5]  [priority 1]  #id:poo-0003
}

pool dockhand_rain  when Weather.raining {
    dockhand: Dreadful, this.  #id:poo-0004  [weight 3]
}

node start {
    // The same ranking, inside a conversation.
    call dockhand_passing
}
```

A pool holds lines only (a statement in a pool never runs: `pool.statement`). It is entered by `call pool_name` in a conversation, or triggered by name from the game with `DialogueBarks.trigger()`. The six bark rules, `[cooldown]`, `[actor_cooldown]`, `[priority]`, `[weight]`, `[interrupt]` and `[hold]`, and how a line is chosen, are on [Actors and Barks](Dialogue-Actors-and-Barks). A pool can have a `when` guard like a node.

## Files, ids and the footer

```text
// res://dialogue/docks.talk
speaker narrator ""

node start {
    narrator: See the other file.  #id:fil-0001
    -> keeper_hall:start
}
```

- `file:node` names `file.talk` beside this file, or in `res://dialogue/`.
- An ID is `#id:abc-0001`: a prefix, a dash and a number. IDs are unique in the whole project, not only the file, and never reused. **Node > Add line IDs** makes the missing ones.
- A text edit never changes an ID. Editing a line, moving it or renaming the file keeps it.

## Checker codes

The codes `--dialogue-check` and `get_problems()` use:

| Severity | Codes |
| --- | --- |
| error | `parse.*` (the syntax: `parse.unexpected`, `parse.unclosed`, `parse.close`, `parse.header`, `parse.set`, `parse.cue`, `parse.call`, `parse.jump`, `parse.use`, `parse.speaker`, `parse.if`, `parse.else`, `parse.cooldown`, `parse.priority`, `parse.weight`), `target.unknown` (a jump to a node that is not there), `expr.syntax` (an expression that does not parse), `line.id_duplicate`, `line.id_duplicate_file`, `set.target` |
| warning | `line.no_id`, `speaker.undeclared`, `node.empty`, `node.shadowed`, `target.file` (a `file:` that was not found), `cast.file`, `bark.misplaced`, `pool.statement`, `parse.layout`, `translation.missing`, `voice.missing` |
| info | `node.unreachable`, `choice.dead_end`, `translation.none`, `voice.none` |

Loading never fails on a syntax error: a `DialogueResource` with errors loads, `is_valid()` is `false`, and `get_problems()` says what and where. A runner refuses to start it (`ERR_PARSE_ERROR`).

## See also

- [Getting Started](Dialogue-Getting-Started) for a first conversation
- [Graph Editor](Dialogue-Graph-Editor) for making any of this without typing
- [Internals](Dialogue-Internals) for how the parser and the writer stay each other's inverse
