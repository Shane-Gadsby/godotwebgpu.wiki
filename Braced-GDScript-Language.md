The syntax of braced GDScript (`.gdb`): what is written differently from indented GDScript, and what stays the same.

Everything in the [GDScript reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
applies to `.gdb` files. This page covers only the differences. Each `.gdb` construct below compiles to the same code
as its indented form, and the converter turns either form into the other.

## Files

A script is braced when its file name ends in `.gdb` (in any letter case). The extension alone decides it: there is
no marker inside the file. As in a `.gd` file, the file itself is the class, so `extends` and `class_name` go at the
top with no braces around the file:

```gdscript
class_name Circle extends Shape2D

var radius := 1.0
```

## Statements and lines

These rules are the same as in indented GDScript:

- A line break ends a statement. `;` separates several statements on one line.
- Inside `( )`, `[ ]` and dictionary `{ }`, line breaks are free.
- A `\` at the end of a line continues the statement on the next line.

Only leading whitespace changes meaning: in a `.gdb` file it is ignored. Lines may be indented with any mix of tabs and
spaces, or not at all.

A condition that spans lines therefore needs parentheses or a `\`, as in a `.gd` file:

```gdscript
func ready_to_fire(ammo: int, cooldown: float) -> bool {
    if (ammo > 0 and
            cooldown <= 0.0) {
        return true
    }
    return false
}
```

## Blocks

A block opens with `{` at the end of its header line and closes with `}`. The `{` takes the place of the `:` of an
indented header.

```gdscript
func describe(x: int) -> String {
    if x < 0 {
        return "negative"
    } elif x == 0 {
        return "zero"
    } else if x < 10 {
        return "small"
    } else {
        return "large"
    }
}

func count_down(n: int) -> void {
    while n > 0 {
        n -= 1
    }
    for i in range(3) {
        print(i)
    }
}
```

- `else if` and `elif` mean the same thing. Use either.
- `else` and `else if` may start on the line after the `}`:

  ```gdscript
  func sign_of(x: int) -> int {
      if x < 0 {
          return -1
      }
      else {
          return 1
      }
  }
  ```

- A block can stay on one line. Separate several statements with `;`:

  ```gdscript
  var score := 0

  func hit(critical: bool) -> void {
      if critical { score += 2; print("critical") } else { score += 1 }
  }

  func double(x: int) -> int { return x * 2 }
  ```

- `{}` is an empty block. `pass` is not needed:

  ```gdscript
  func _on_timer_timeout() -> void {}
  ```

### The opening brace goes on the header line

A `{` that opens a block must be on the same line as its header. Putting it on the next line (Allman style) is an
error, because a `{` at the start of a line is where a dictionary statement or a dictionary match pattern begins:

```text
A "{" that opens a block must be on the same line as the statement it belongs to, as in "if x {". Move it to the end of the previous line.
```

This is reported for `if`, `elif`, `else`, `for`, `while`, `func`, `static func`, `class` and `match` headers. Other
headers (a match branch, a property with accessors) do not get this message; a `{` on the next line produces an
ordinary parse error there instead.

## When `{` opens a block

`{` also writes dictionaries and enums. The tokenizer decides what each `{` is from the token in front of it:

| Before the `{` | The `{` is | Examples |
| --- | --- | --- |
| Nothing: the `{` starts the line | a dictionary | `{ "kind": var k } { ... }` as a match pattern |
| `enum`, or `enum Name` | an enum body | `enum { A, B }`, `enum State { IDLE }` |
| `else` that starts a statement (after `}` or a line break) | a block | `} else {` |
| `else` inside an expression | a dictionary | `var d = {"a": 1} if ok else {}` |
| A token that can end an expression or a type: an identifier, a literal, `)`, `]`, `}`, `self`, `true`, `false`, `null`, `void`, `_` | a block | `if ready {`, `-> void {`, `func(x) {`, `[1, 2] {`, `_ {` |
| `=>` (arrow lambda) | a block | `(x) => {` |
| Anything else: `=`, `:=`, `(`, `[`, `,`, `:`, `return`, an operator, a keyword | a dictionary | `var d = {`, `f({`, `return {`, `x == {}` |

GDScript has no construct in which a dictionary literal directly follows a complete expression, which is what makes the
rule unambiguous. Code that is a dictionary in a `.gd` file is a dictionary in a `.gdb` file too:

```gdscript
enum State { IDLE, RUN, JUMP }
enum { LEFT = -1, RIGHT = 1 }

var stats := { "hp": 10, "mp": 5 }

func defaults() -> Dictionary { return {} }

func is_empty_dict(d: Dictionary) -> bool {
    if d == {} { return true }
    return false
}
```

One case needs care: after `=>`, a `{` is always the lambda's block body. To return a dictionary from an arrow lambda,
put it in parentheses:

```gdscript
var make_entry = (x) => ({ "value": x })
```

## Functions

```gdscript
func add(a: int, b: int = 10) -> int {
    return a + b
}

static func shout(text: String) -> String { return text.to_upper() }

func sum_all(...values: Array) -> int {
    var total := 0
    for v in values { total += v }
    return total
}
```

## Classes and enums

Inner classes take a block:

```gdscript
class Base extends RefCounted {
    var name := "base"

    func greet() -> String {
        return "hello from %s" % name
    }
}

class Child extends Base {
    func _init() {
        name = "child"
    }

    func greet() -> String {
        return super() + "!"
    }
}

enum Direction {
    UP,
    DOWN,
}
```

## Properties

A property's accessors go in a block after its declaration, in either form GDScript has:

```gdscript
signal health_changed(value: int)

var max_health := 100

var health: int = 100 {
    get { return health }
    set(value) {
        health = clampi(value, 0, max_health)
        health_changed.emit(health)
    }
}

var _speed := 1.0
var speed: float { get = _get_speed, set = _set_speed }

func _get_speed() -> float { return _speed }
func _set_speed(value: float) -> void { _speed = maxf(value, 0.0) }
```

## `match`

The `match` statement and each of its branches take a block. A branch's patterns come first, then its block:

```gdscript
func describe(value: Variant) -> String {
    match value {
        0 { return "zero" }
        1, 2 { return "one or two" }
        [var first, ..] { return "array starting with %s" % first }
        { "kind": "dict" } { return "dictionary pattern" }
        var n when n is int and n > 100 { return "big" }
        _ { return "other" }
    }
    return ""
}

func check(value: int) -> void {
    match value {
        3 {
            print("three")
            print("still three")
        }
        _ {}
    }
}
```

A dictionary pattern at the start of a branch is a dictionary because nothing precedes it on the line; the `{` after
it opens the branch's block. A branch's `{` must be on the pattern's line.

## Lambdas

`func` lambdas take a block like any function:

```gdscript
func lambdas() -> void {
    var double = func(x) { return x * 2 }
    var named = func named_lambda(x) { return "named %s" % x }
    var filtered = [1, 2, 3, 4].filter(func(x) {
        return x % 2 == 0
    })
    var nothing = func() {}
    print(double.call(4), named.call(1), filtered, nothing.call())
}
```

### Arrow lambdas

An arrow lambda is a shorter spelling of a `func` lambda:

| Arrow | Same as |
| --- | --- |
| `x => x * 2` | `func(x): return x * 2` |
| `(x) => x * 2` | `func(x): return x * 2` |
| `(a: int, b := 1) => a + b` | `func(a: int, b := 1): return a + b` |
| `() => 42` | `func(): return 42` |
| `(x) => { ... }` | `func(x) { ... }` |

An expression body is returned. A block body returns only through `return`, as in a `func` lambda. An expression body
that calls a function returning nothing is accepted and compiles to a block body, so `() => print("hi")` is valid.

```gdscript
func arrows() -> void {
    var doubled = [1, 2, 3].map(x => x * 2)
    var evens = [1, 2, 3, 4].filter((x) => x % 2 == 0)
    var add = (a: int, b: int = 10) => a + b
    var shout = () => print("void call from an arrow")
    var block = (x) => {
        var y = x + 1
        return y * 10
    }
    var adder = (x) => (y) => x + y
    shout.call()
    print(doubled, evens, add.call(1), block.call(1), adder.call(2).call(3))
}
```

Arrow lambdas cannot have a name or a return type; use a `func` lambda for those.

## Ternary operator

`c ? a : b` is the same as `a if c else b`, and both spellings work in a `.gdb` file. `?:` groups to the right, so
chains read as `else if`:

```gdscript
func size_label(x: int) -> String {
    return x > 10 ? "big" : x > 5 ? "medium" : "small"
}

func both(a: int) -> Array {
    return [a == 3 ? "three" : "other", "three" if a == 3 else "other"]
}
```

`?` is an error in a `.gd` file.

## Logical operators

`&&`, `||` and `!` are part of standard GDScript and work in both file types, next to `and`, `or` and `not`. The
formatter can rewrite either set to the other (see
[Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion#editorconfig)).

## Comments and documentation

| `.gd` | `.gdb` |
| --- | --- |
| `# note` | `// note` (`#` also works) |
| none | `/* note */`, over one line or several |
| `## Documents the next member.` | `/// Documents the next member.` (`##` also works) |
| `## Line one.`<br>`## Line two.` | `/**`<br>` * Line one.`<br>` * Line two.`<br>` */` |
| `#region Name` ... `#endregion` | the same, `#region Name` ... `#endregion` |

```gdscript
// A line comment.
/* A block comment
   over several lines. */

/**
 * Moves toward the target.
 * Returns the distance left.
 */
func approach(target: Vector2) -> float {
    var total = 1 /* inline */ + 2 // trailing comment
    return target.length() + total
}

/// Speed in pixels per second.
var speed := 300.0
```

A `/** */` comment documents the member after it, like `##` lines. A leading `*` on each line, and one space after it,
are removed. The rest, including BBCode such as `[param target]`, shows in the editor's help as written. `/**/` is an
empty ordinary comment, not documentation.

A `/` that is not followed by `/` or `*` is division, as before.

## Annotations

Annotations are unchanged. Inside a block they still go on the line before the statement they apply to:

```gdscript
@tool
extends Node

@export var amount := 1
@onready var label: Label = $Label

func annotated() -> void {
    @warning_ignore("unused_variable")
    var unused = 1
}
```

## What stays the same

`static`, `await`, signals, `class_name`, `extends`, `const`, typed arrays and dictionaries, `super()`, `preload`,
`load`, node paths (`$Node`, `%Unique`), string literals of every kind, string formatting, `is`, `as`, `in`,
`breakpoint` and `pass` are unchanged.

## Errors specific to braces

| Message | Cause |
| --- | --- |
| `A "{" that opens a block must be on the same line as the statement it belongs to, ...` | Allman-style brace, see above |
| `Missing "}" to close the "{" opened on line N.` | A block is never closed |
| `Closing "}" doesn't have an opening counterpart.` | An extra `}` |
| `Closing "}" found while "(" is still open.` | A `(` or `[` opened inside a block was not closed before its `}` |
| `Closing ")" found while the block opened by "{" on line N is still open.` | A `)` or `]` closes across a block that is still open |
| `Missing "*/" to close the comment opened on line N.` | An unterminated `/* */` comment |

Errors, warnings, breakpoints and runtime errors report the line numbers of the `.gdb` source, in the editor and in
exported projects.

## Not supported

Only spellings that mean exactly what an existing GDScript construct means were added. These were considered and
left out:

| Spelling | Reason |
| --- | --- |
| `let`, `function`, `this` | Second names for `var`, `func` and `self`. `let` and `this` are valid identifiers in `.gd` files, so converting would have to rename them. |
| `?.`, `??` | New semantics that the analyser and VM do not have. Rewriting them would evaluate the left side twice. |
| `===`, `!==` | GDScript has no loose equality for them to differ from. |
| `++`, `--` | They would need invented statement or expression semantics. Use `+= 1`. |
| `for (init; cond; step)` | No matching construct. Rewriting it as `while` changes how `continue` behaves. |
| `switch` / `case` | `match` does not fall through; the same keywords with different behaviour would mislead. |
| Template strings `` `${x}` `` | The tokenizer would have to produce nested expressions. |
| Braces around a whole file | The file is the class; there is no header for them to follow. |
| `{` on the line after a header | Ambiguous with a dictionary at the start of a line. |

## See also

- [Braced GDScript](Braced-GDScript)
- [Braced GDScript Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion)
- [Braced GDScript FAQ](Braced-GDScript-FAQ)
- [Braced GDScript Internals](Braced-GDScript-Internals)
