How braced GDScript is implemented, where the code is, and how to test and maintain it, for people changing the engine side.

## Overview

`.gdb` is not a second language. The GDScript resource loader recognises `.gdb` and `.gdbc` next to `.gd` and `.gdc`
(`gdscript_resource_format.cpp`), so a `.gdb` file loads as a `GDScript` resource and goes through the same parser,
analyser and compiler. Two helpers decide what is braced:

- `GDScriptTokenizer::is_braced_path()` (`gdscript_tokenizer_braces.cpp`): the extension is `gdb`, in any case. It
  returns `false` in a build without brace mode. It selects the tokenizer mode.
- `GDScriptLanguage::is_gdscript_path()` (`gdscript.cpp`): `.gd` or braced. Every comparison of the form
  `get_extension() == "gd"` in the module goes through it instead; a comparison that does not silently skips `.gdb`
  scripts. `is_gdscript_binary_path()` does the same for `.gdc` and `.gdbc`.

Everything is compiled only with `GDSCRIPT_BRACES_ENABLED`, which `modules/gdscript/SCsub` defines when the
`gdscript_braces` option (`modules/gdscript/config.py`, default `True`) is on.

## Tokenizer translation

The parser does not know about braces. In brace mode (`GDScriptTokenizerText::set_brace_mode()`, implemented in
`gdscript_tokenizer_braces.cpp`) leading whitespace has no meaning, and the tokenizer emits the tokens an indented
script would have produced:

| Source | Tokens the parser receives |
| --- | --- |
| block-opening `{` | `COLON NEWLINE INDENT` |
| block-closing `}` | `NEWLINE DEDENT`, or `PASS NEWLINE DEDENT` for an empty block |
| `else if` at statement level | `ELIF` |
| `x => ...` | `FUNC ( x )`, then the arrow |
| `(a, b) => ...` | `FUNC ( a , b )`, then the arrow |
| `=>` before an expression | `COLON RETURN` (the `RETURN` token's text is `=>`, so tools that map tokens back find it) |
| `=>` before `{` | nothing; the `{` is the body's block |
| `//`, `/* */` | comments, stored with a `#` prefix |
| `///`, `/** */` | documentation comments, stored as `##` lines |

So `if x { a() }` reaches the parser exactly as `if x:` followed by an indented `a()` would. Synthetic tokens carry the
brace's line and column, so errors, warnings and breakpoints point at real source lines.

`_brace_skip_line_start()` replaces indentation tracking: it skips leading whitespace, blank lines and comment-only
lines. `_brace_scan()` wraps the ordinary `scan()` and handles the synthetic-token queue, the single-parameter arrow,
`else if`, Allman braces and unclosed blocks at the end of the file. `_brace_arrow_after_paren()` looks ahead from a
`(` to its matching `)` (skipping strings, comments and nested brackets) to see whether `=>` follows.

### Block or dictionary

`_brace_open()` classifies each `{` from the previous significant token, and keeps one stack of `BLOCK`, `DICTIONARY`
and `ENUM` entries, each with the parenthesis depth it opened at:

1. At the start of a line: dictionary.
2. After `enum` or `enum Name`: enum.
3. After `else`: block if that `else` started its line (after `}` or a line break), otherwise dictionary.
4. After a token that can end an expression or type (`_brace_can_end_header()`: `Token::can_precede_bin_op()`, plus
   `void` and `_`): block.
5. Anything else: dictionary.

`_brace_close()` pops the stack, reports a `(` or `[` left open inside the block, and emits the closing tokens.
`_brace_check_paren_close()` reports a `)` or `]` that would close across an open block. The Rider plugin's
`GdbPsiLexer` implements the same table and must change with it.

### Allman braces

When a line break follows a block header (`_brace_is_block_head()`: `if`, `elif`, `else`, `for`, `while`, `func`,
`static`, `class`, `match`) and the next character is `{`, the tokenizer reports the error there and drops the line
break, so the rest of the file still parses without a cascade of errors.

## Parser and analyser hooks

- **Ternary.** `c ? a : b` is `GDScriptParser::parse_question_mark()`, in the rule table at `PREC_TERNARY`. It is active
  only when `braced_syntax` is set (from the script path); otherwise `?` is the usual error. It builds the same node as
  `a if c else b`.
- **Void-call arrows.** The analyser accepts a braced lambda that returns a call to a `void` function, so
  `() => print("x")` is valid (`gdscript_analyzer.cpp`, the `// GDB` comment in return handling).
- **Records for the converter.** The parser can record a block log (`set_block_log()`: each block's `:` and its end),
  the positions of `?` and the arrow returns. The converter uses them.

## Binary tokens

`GDScriptTokenizerBuffer::parse_code_string(..., p_braced)` encodes a `.gdb` file with virtual columns (block depth
+ 1) and a forced line entry after each synthetic `NEWLINE`, so the buffer replays as an indented script with the
original line numbers. Exported `.gdb` files are written as `.gdbc` (`register_types.cpp`), and
`canonicalize_path()` maps a `.gdbc` path back to `.gdb`.

## Editor integration

`EditorLanguage` (`core/object/editor_language.h`) has per-path hooks: `get_comment_delimiters_for_path()`,
`get_doc_comment_delimiters_for_path()`, `uses_brace_blocks()`, `format_code_for_path()` (Auto Indent),
`can_reformat_code()` and `reformat_code()` (Reformat Code), `get_source_extensions()`,
`get_new_script_extension()` and `adapt_template_for_path()`. `ScriptTextEditor`, `ScriptCreateDialog`, `CodeEdit`
(`auto_unindent_closing_brackets`) and the highlighter call them. The FileSystem dock's convert actions are in
`modules/gdscript/editor/gdscript_braced_conversion.{h,cpp}`, which use the dock's now public `rename_file()`.

## Formatter and converter

`GDScriptFormatter` (`modules/gdscript/gdscript_formatter.{h,cpp}`) is the only implementation of the formatting
rules. The script editor, `--gdscript-format`, the language server (`textDocument/formatting`) and the editor plugins
all call it.

- It works on pieces: tokens, plus the comments and blank lines recovered from the text between them. It never
  rebuilds code from a syntax tree.
- Every result is checked: same tokens (with equivalent spellings counted as equal) and a clean re-parse, or nothing
  changes. `GDSCRIPT_FORMAT_DEBUG=1` prints a rejected result and the first token where input and output part.
- Wrapping one line can change whether another fits, so `format()` repeats until the text is stable (at most 100
  passes), which also keeps it idempotent.
- If the full result fails the check but the file formats with trailing commas, alignment and wrapping turned off, that
  result is used, with a note naming the line.
- `format_ranges()` formats some lines only (`--range`, editor selections), `unified_diff()` is `--diff`,
  `run_server()` is `--gdscript-format-server`, `run_cli()` and `run_convert_cli()` are the command lines, and
  `get_options_for_path()` reads `.editorconfig`.

`GDScriptFormatter::convert()` is the converter. `.gd` to `.gdb` inserts braces from the parser's block log. `.gdb` to
`.gd` is the formatter in indented-target mode, with ternaries rewritten to `a if c else b` and void-call arrows to
block bodies after analysis. Both directions compare `GDScriptParser::TreePrinter::get_tree_text()` of input and output
and refuse on any difference.

## Changes to upstream files

Every change to an upstream file carries a `// GDB` comment, so a merge can find them:

```bash
git grep -n "// GDB" -- '*.cpp' '*.h'
```

Most are in `modules/gdscript/` (tokenizer, parser, analyser, resource format, binary tokens, language server, editor,
tests). Outside it: `main/main.cpp` (command-line options), `editor/script/` (script editor, create dialog),
`editor/docks/filesystem_dock.*` (public `rename_file()`), `editor/settings/editor_settings.cpp` (Reformat Code On
Save, `.gdb` in the Find in Files extensions), `editor/asset_library/editor_asset_installer.cpp` (icon),
`scene/gui/code_edit.*`, `tests/scene/test_code_edit.cpp` and `core/object/editor_language.h`.

New files: `gdscript_tokenizer_braces.cpp`, `gdscript_formatter.{h,cpp}`,
`editor/gdscript_braced_conversion.{h,cpp}` (in the module), `tests/test_gdscript_formatter.h`,
`tests/test_gdscript_braces_fuzz.h`, the test scripts under `tests/scripts/braces/` and `tests/scripts/lsp/braced.gdb`.

## Syntax version

`GDScriptFormatter::BRACES_GRAMMAR_VERSION` (currently `1`) names the braced syntax.
`GDScriptFormatter::get_braces_grammar_version()` returns it, or `0` in a build without brace mode, and
`--gdscript-braces-version` prints it.

Bump it with any change to the block-or-dictionary rule or to a braced spelling, together with its mirrors:

- the Rider plugin's `GdbPsiLexer.GRAMMAR_VERSION` (`godot-gdb-rider`),
- the tree-sitter grammar in `godot-gdb-tree-sitter`.

Formatter-only changes do not bump it: the plugins format through the engine. The engine's
`.github/workflows/editor_plugins.yml` fails when the Rider plugin's `GRAMMAR_VERSION` differs from the engine's, so
a release never ships a mismatched pair.

## Builds and CI

- `gdscript_braces=no` builds without brace mode. CI builds the Linux ThreadSanitizer editor
  (`.github/workflows/linux_builds.yml`) that way, so the option keeps compiling and passing its tests.
- CI runs `tests/braced_gdscript/run.sh --quick` on the Linux editor build.
- `build-linux.sh` passes one `gdscript_braces` value to every build of a run (`--no-gdscript-braces` for the standard
  ones) and builds the editor plugins at the end.
- The Editor Plugins workflow (`.github/workflows/editor_plugins.yml`) builds the Rider plugin and the VS Code `.vsix` from
  their repositories, and the release workflow attaches both.
- Each plugin repository has its own workflow: the Rider plugin builds against a downloaded Rider and runs the Plugin
  Verifier and its tests; the VS Code extension runs its grammar and formatter tests; the tree-sitter grammar checks
  that its committed parser is generated from `grammar.js` and runs its corpus.

## Tests

| What | Where | How to run |
| --- | --- | --- |
| Braced language features | `modules/gdscript/tests/scripts/braces/features/`: each `x.gdb` has an indented twin `x.gd` and one shared `x.out`; `*.notest.*` files are helpers | `--test --test-suite="*GDScript*"` |
| Brace errors | `braces/errors/` (`*.textonly.gdb`: text mode only, since binary tokens report it differently) | same |
| Runtime error line numbers | `braces/runtime/` | same |
| Language server | `tests/scripts/lsp/braced.gdb`, `test_lsp.h` `[braced]` | `--test --test-case="*[braced]*"` |
| Formatter, converter, documentation comments, editor hooks | `modules/gdscript/tests/test_gdscript_formatter.h` | `--test --test-case="*Formatter*,*Converter*,*documentation comments*,*Script editor hooks*"` |
| `CodeEdit` unindent | `tests/scene/test_code_edit.cpp` | `--test --test-case="*CodeEdit*"` |
| Fuzzing of the tokenizer, parser, formatter and converter | `modules/gdscript/tests/test_gdscript_braces_fuzz.h` | `--test --test-case="*mangled input*"`; `GDB_FUZZ_ITERATIONS`, `GDB_FUZZ_SEED`, `GDB_FUZZ_DUMP=<file>` (writes each input before it runs), `GDB_FUZZ_FAILURES=<folder>` (keeps failing inputs) |
| A braced project, natively and in a web export | `webgpu_tests/braced_gdscript/fixture_project` | `tests/braced_gdscript/run.sh`, and the web scene smoketest |
| Whole-tree checks | `tests/braced_gdscript/` | `tests/braced_gdscript/run.sh` |

The test runner treats `.gdb` like `.gd` (`gdscript_test_runner.cpp`), and `--test gdscript-generate-tests` writes
`.out` files for both.

Test headers are compiled from `tests/test_main.cpp` without the module's defines, so a braced test checks
`GDScriptFormatter::get_braces_grammar_version() == 0` at run time to skip itself in a build without brace mode,
rather than using `#ifdef GDSCRIPT_BRACES_ENABLED`.

`tests/braced_gdscript/run.sh` needs an editor built with `tests=yes` (`EDITOR_BIN` selects it). It runs the unit
tests in text and binary-token mode, the twin check, the formatter over every GDScript test in both presets (a second
pass must change nothing), a property test on whitespace-mangled input, every upstream test converted to `.gdb` (with
lines kept, with binary tokens, and formatted) printing what it printed as `.gd`, a `.gd` to `.gdb` to `.gd` round
trip, and fuzzing. The full run takes about ten minutes; `--quick` (unit tests, twins, formatter, property test) about
two. `KEEP_WORK=1` keeps the work directory for reading diffs. Known differences are listed at the top of `run.sh`,
and one that goes away fails the check too.

### Adding a construct

1. Write `braces/features/name.gdb` and its indented twin `name.gd`, which must print the same.
2. Run `tests/braced_gdscript/run.sh --quick --install-twins`, which checks they agree and writes `name.out`.
3. If the construct is new syntax, add it to the formatter's token-equality rules, to both converter directions, to
   the documentation, and to the Rider plugin's `GdbPsiLexer` (its conformance test parses the twins). Bump the syntax
   version.
4. Run `tests/braced_gdscript/run.sh` in full, and build with `dev_mode=yes` as CI does.

## Merging a new upstream release

1. Merge. Conflicts concentrate in `gdscript_tokenizer.cpp`, `gdscript_parser.cpp` and
   `gdscript_tokenizer_buffer.cpp`.
2. Re-check every hook with `git grep -n "// GDB"`, and search the module for new `get_extension() == "gd"`
   comparisons, which must become `GDScriptLanguage::is_gdscript_path()`.
3. Run `tests/braced_gdscript/run.sh`. New upstream test scripts are converted to `.gdb` automatically, so new syntax
   that braces handle wrongly shows up there first.
4. Watch upstream for new block constructs (they must work through the tokenizer translation, and the
   block-or-dictionary rule may need a case), changes to the `GDScriptTokenizerBuffer` format, and language-server
   formatting work.
5. Rebuild the Rider plugin against the current Rider and run its Plugin Verifier and conformance tests. It depends on
   internals of Rider's GdScript plugin, which makes it the most fragile part.

## See also

- [Braced GDScript](Braced-GDScript)
- [Braced GDScript Language](Braced-GDScript-Language)
- [Braced GDScript Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion)
- `docs/braced_gdscript/` in the repository
