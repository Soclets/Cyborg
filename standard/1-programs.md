# 1. Programs

| Section | What | In short |
|---|---|---|
| [1.1](#11-source-files) | Source files | `.cy` |
| [1.2](#12-main) | `fn.main` | Where a program starts |
| [1.3](#13-blocks-and-statements) | `:`, `;`, `end` | How code is laid out |
| [1.4](#14-names-and-) | `$` | Variables have it, fields don't |
| [1.5](#15-paths-) | `::` | How you reach a kit or limb |
| [1.11](#111-short-names-use) | `use …;`, `use … as …;` | A shorter name for a path |
| [1.12](#112-comments) | `//`, `///`, `comment` | Notes and documentation |
| [1.13](#113-printing-stdiofmt_print) | `@std::io::fmt_print` | The one print, a format print |
| [1.14](#114-spacing) | Spaces | Part of the syntax |
| [1.6](#16-narrowings-) | `.` | Makes the thing before it more specific |
| [1.7](#17-bare-names) | Bare names | The safe option, or refused |
| [1.8](#18-brackets) | `( )`, `[ ]`, `< >`, `{ }` | Runs, describes, fills in, groups |
| [1.9](#19-labels-) | `:` in brackets | Names a value, and can be narrowed |
| [1.10](#110-clashing-names-my) | `my::` | A name of yours that clashes |

## 1.1 Source files

**Rule:** a source file ends in `.cy`.

**From:** D16, D137.

## 1.2 `main`

**Rule:** a program starts at `fn.main`, and `main` says `return void;`. A function with no parameters says `[none]`, and an empty `[]` is refused.

```
module hello;

import std;
import os;
use @std::io::fmt_print;

fn.main [none] -> void:
    let mut $out: os::io::stdout.buffered = os::io::stdout.buffered(room: 1024 bytes);
    fmt_print(Lend.mut $out, "Hello, World!{newln}") ?? crash;
    os::done(Give $out);
    return void;
end fn.main
```

This is the owner's hello world, with the `module` line every file starts with ([1.5](#15-paths-)). The `use` line is on purpose.

A program that takes command-line arguments is handed them by `main`, as a list of the operating system's text ([2.9](2-values-and-types.md#29-strings)), and nothing else can read them, so a function that depends on them is handed what it needs and says so in its header:

```
use str.@os::io::os;

fn.main [$args: Lent std::coll::list<str.os>] -> void:
```

Its manifest says `need std` and `need os`. Examples elsewhere in the standard assume a writer `$out` like this one.

**From:** D11, D23, D93, D197, D265, D267, D271, D272, D273, D415, D478, the sketch.

## 1.3 Blocks and statements

**Rule:** `;` ends a statement, `:` opens a block, and `end` closes it. The closer repeats what it closes, including the name.

```
fn total [$xs: Lent std::coll::list<i32>[len.max: inf items]] -> i32:
    …
end fn total

if $t at_least 10:
    …
end if
```

**From:** D33, D121, the sketch.

## 1.4 Names and `$`

**Rule:** variables, parameters and constants start with `$`. Struct fields don't.

```
let $r: reading = reading[celsius = 21, time = 3600 std::units::time::seconds];
@std::io::fmt_print(Lend.mut $out, "{}{newln}", $r.celsius) ?? crash;
```

**From:** D57, D58, the sketch.

## 1.5 Paths: `::`

**Rule:** `::` reaches inside something by name: a kit or limb, a folder or file of a package, or a member of a named set, like a unit, a failure or a handler, as in `time::seconds` and `file_failed::not_found` ([1.6](#16-narrowings-)). `std` is grouped with `::`, as in `std::math::sin`, and `use` shortens a long path. `::` is for paths, which never run anything. A family is one level deep. A file imports what it uses, and a manifest lists which packages are installed and which version ([9.1](9-limbs-and-shields.md#91-base-kits-and-limbs)). Everything gets imported, including `std`, limbs and the package's other files, but not builtins or a file's own `my::` names. `import pkg std;`, with a space, imports both halves of a package, and `import pkg::parser;` one of this package's files. Every program has a manifest, `CyJet.siml`, even one using only `std`. Imports go at the top of the file. There is no `@import`.

```
import std;
import @csup;

@std::io::fmt_print(Lend.mut $out, "hi{newln}") ?? crash;
```

A file imports the half of a package it uses: `import std;` for `std::`, and `import @std;` for `@std::`. `import pkg std;` brings in both.

A package's own files are reached the same way, under `pkg::`. Each file is one module, and says its own name on its first line, with only comments above it. The name is Cyborg names joined by `::`, and the file's name on disk doesn't matter, so `whatever/http-client.cy` can be `net::http`. Another file is imported and written with its path, and a file's own things stay bare. A file shows only what it marks `pub.pkg` or `pub` ([9.12](9-limbs-and-shields.md#912-pub)):

```
module app;

import std;
import pkg::text::parser;

let $tree: pkg::text::parser::tree = pkg::text::parser::parse(Lend $text);
```

The compiler reads every `.cy` file in the package, and every one has a `module` line, the file with `fn.main` included.

**Refused:** a file with no `module` line, with a fix suggesting a name from the file's name, as in `fix: module http_client;`; a `module` line that isn't first; two files with the same name, naming both; `module pkg::net::http;`, with `fix: module net::http;`; and a name that means two things, like a module `net` with a function `http` beside a module `net::http`.

`import @std::io::fmt_print;` imports only that one thing, with its narrowings, like `.stored`, and the file can reach nothing else from `std`. It still writes the full path, unless a `use` shortens it. `import std::units::time;` imports a whole unit family.

**From:** D22, D56, D80, D81, D82, D92, D161, D183, D186, D187, D188, D191, D196, D198, D199, D229, D412, D413, D414, D415, D488.

## 1.6 Narrowings: `.`

**Rule:** a `.` makes the thing before it more specific: it goes into that thing, which stays itself, changed, as `print.stored` is still printing. Narrowings stack, as in `Lend.mut.held`. It also reads a field. It never runs code; a `.%` does ([5.6](5-functions.md#56-methods-)).

Picking one member out of a named set isn't a narrowing, since the member is a different thing, not the set changed, and a set can't be stacked onto: units, prefixes, failures and handlers are reached with `::`, as in `time::seconds`, `metric::kilo`, `file_failed::not_found` and `word_failed::use_placeholder` ([1.5](#15-paths-)). A unit's `.point` or `.span` is a narrowing again, as in `temperature::celsius.point`, and so is a union's case, as in `status.failed`, since a failed status is still a status.

```
fn.main
div.floor
status.failed
$r.celsius
```

**Refused:** a narrowing that doesn't mean "this, made more specific" isn't one, so a decimal float is `d32`, not `f32.decimal`.

`.` and `_` are told apart the same way, for every name, a limb's included: `.` narrows when the part before it is a real thing on its own and the part after picks a kind of it, as `div.trunc` picks a kind of `div`, and `@money::round.half_even` a kind of rounding. `_` joins words into one name when the first isn't a thing being narrowed, as in `at_least`, `fmt_print` and `one_thread`. The linter checks a limb's names against it.

With two or more narrowings, the strongest goes first: the one that changes the action most, or for safety words, the one that can do more harm. The order is fixed. Kinds so far, strongest first:

| Thing | Order | Example |
|---|---|---|
| A borrow | How it can be used, then how long | `Lend.mut.held` |

Shapes in a format hole are labels, so they go in any order.

**Refused:** narrowings out of order, as in `Lend.held.mut`, with the right order as the fix.

**From:** D8, D54, D223, D400, D488.

## 1.7 Bare names

**Rule:** one rule covers every choice left out in code:

1. Left out means the safe, reproducible option, as a bare `f64` means `f64.stable`. Anything else is asked for by name.
2. If no option is safe there, leaving it out is refused, and the error lists the choices, as for a bare `mod`, or a plain `and` on a secret ([2.22](2-values-and-types.md#222-secrets-secret)).
3. Memory is always written: who holds a value, who can change it, where its memory comes from, and its type, which says how much it takes ([2.20](2-values-and-types.md#220-types-are-always-written-and-precogs-pick-precogset_to_best)). This is an exception to the first, because being clear about memory is Cyborg's speciality.

Command-line flags have no defaults ([10.2](10-build-modes.md#102-no-default)).

A default the language or `std` fixes can't be written out. In a collection you write yourself, it can.

```
let $a: str = "hi";
@std::io::fmt_print(Lend.mut $out, "hi{newln}") ?? crash;
7 div.trunc 2
```

**Refused:** `str.utf8`, a bare `div` on integers, and a bare `mod`.

**From:** D48, D50, D51, D97, D164, D329, D491, D500, D503.

## 1.8 Brackets

**Rule:**

| Bracket | Meaning | Example |
|---|---|---|
| `( )` | Runs something | `total(Lend $xs)` |
| `[ ]` | Describes or holds values | `fn total [$xs: …]`, `i32[min: 0, max: 100]` |
| `< >` | Fills in a type or a source | `std::coll::list<i32>` |
| `{ }` | Groups in maths | `{$a + $b} x 2` |

`( )` always runs something: grouping uses `{ }`, so `sqrt({$a + $b} x 2)` shows a call and a group apart (D460).

An opening `<` has no space after it, and a closing `>` has none before it. As comparisons, `<` and `>` have a space on each side ([3.5](3-operators.md#35-comparison)), so `$a < $b` compares and `list<i32>` fills in a type.

**Refused:** `$a<$b`, with `fix: $a < $b`.

**From:** D23, D460, D483.

## 1.9 Labels: `:`

**Rule:** a label names a value inside brackets, as in `val: 4` or `len: 8 items`. A label can be narrowed where a type's writer defines that, as in `len.max`. `=` sets a field instead ([7.2](7-structs-and-unions.md#72-building-a-struct)).

```
std::coll::list<i32>[len.min: 1 items, len.max: 8 items]
```

**From:** D13, D57.

## 1.10 Clashing names: `my::`

**Rule:** your own names are bare, and any name is allowed. A name clashes when it's the same as a keyword, a word operator, a base type, or `main`. It's written with `my::` everywhere: its declaration, its closer and every use.

```
fn my::x [$a: i32, $b: i32] -> i32:
    …
end fn my::x

let $area: i32 = $width x $height;
let $mine: i32 = my::x($width, $height);
```

`std::` things don't clash, because they have a path, and variables don't, because they have `$`.

If Cyborg later adds a built-in with the same name, old code gets a compile error saying to write `my::`, never a silent change of meaning.

`my` is a reserved kit prefix. `@my` isn't reserved.

**Refused:** a bare `x(…)` when `x` is built in, with `fix: my::x(…)`, a bare `fn x` declaring one, with `fix: fn my::x`, and `fn main`, with `fix: fn.main`, since a plain function named `main` would sit one character away from the program's start. A function really named `main` is `fn my::main`.

**From:** D75, D214.

## 1.11 Short names: `use`

**Rule:** `use` gives a path into a kit or limb a shorter name for that file. With no `as`, the short name is the path's last word, so it can't lie. `as name` gives your own name, a visible rename on the `use` line. Anything in the base language, like `inline.asm`, has no path to shorten, so `use` refuses it.

```
use std::units::time::seconds;
use @std::io::fmt_print as say;

let $a: i32[unit: seconds] = 3600 seconds;
say(Lend.mut $out, "hi{newln}");
```

A function's narrowings come with it, so shorten the function and write the narrowing after it. A unit family works the same way, while one unit can still be shortened alone:

```
use @std::io::fmt_print;
use std::units::time;

fmt_print.stored(Lend.mut $out, "{}{newln}", $x) ?? crash;
let $t: i32[unit: time::minutes] = 5 time::minutes;
```

A group can be shortened too, so its members keep the group's name, for names that would mislead alone, like `log`:

```
use std::math;

let $y: f64.stable = math::log($x);
```

A limb works the same way: `use @money::round;`, then `round.half_even($x)`. A limb's short name has no `@`, since a bare `@name` is a builtin.

A limb's narrowing of a base family is shortened with the family in front, so the `use` line minus its path is what's written afterwards:

```
use str.@os::io::os;
use union.@csup::untagged;

let $name: str.os = …;
```

A kit method works the same way, with its type in the path and its `%` kept:

```
use std::coll::list.%%append;
use std::coll::list.%%append as %%push;

$xs.%%append(val: 4) ?? crash;
```

A method of your own with the same name on the same type in that file clashes, and is refused.

**Refused:** `use` on a function's narrowing, as in `use @std::io::fmt_print.stored;`, with `fix: use @std::io::fmt_print;`; `as %append` for a `%%` method, which drops a `%`; `use @money::round as @round;`, because `@round` looks like a builtin; a quoted name, as in `as "say"`, with `fix: as say`; a short name that's a keyword; and a limb's narrowing of a base family without its family, as in `use @os::io::os;`, with `fix: use str.@os::io::os;`.

**From:** D93, D150, D151, D155, D178, D179, D220, D225, D232, D248, D432, D477, D484.

## 1.12 Comments

**Rule:** comments can go anywhere. `//` is a line comment, a note for whoever reads the code, and it can trail code on the same line, as in `let $x: i32 = 1; // a note`. `///` is a doc comment, attached to what's below it, which tools can show and build documentation from.

```
/// Adds up every item in the list.
fn total [$xs: Lent std::coll::list<i32>[len.max: inf items]] -> i32:
    // a note for whoever reads this
    …
end fn total
```

A comment spanning lines is a block with a required name. Blocks nest, and a closer must name the block it closes. Both lines count only when alone on a line.

```
comment why_sorted:
    The list has to stay sorted because
    find uses a binary search.
end comment why_sorted
```

**Refused:** `//text` with no space, a `///` after code on the same line, with a fix that moves it above, a block with no name, a closer naming the wrong block, and a block that never closes.

**From:** D118, D119, D205, D206.

## 1.13 Printing: `@std::io::fmt_print`

**Rule:** `std` has one print, `@std::io::fmt_print`, and it's always a format print. It's in `std`'s limb half ([9.3](9-limbs-and-shields.md#93-stds-two-parts)), since it takes any number of values of any type, checks its format while building, and reads its caller's variables for named holes, which a plain function can't. `use @std::io::fmt_print;` shortens it to `fmt_print(…)`. To hand a format to something else, like a logger, `@fmt("…")` makes a format value ([5.7](5-functions.md#57-builtins-)). Its first argument is the writer, where the output goes. On a terminal, that's `os::io::stdout` or `os::io::stderr`, which are unbuffered, writing each print straight away, unless they say `.buffered(room: 1024 bytes)`, writing in chunks (D491). A buffered writer is flushed with `$out.%%flush();` to push output now, and finished with `os::done(Give $out);`, without which the program doesn't compile. On bare metal, the writer is the board's port. Plain text is a format with no holes. A newline is `{newln}` and a tab is `{tab}`, inside the text.

```
@std::io::fmt_print(Lend.mut $out, "hi{newln}") ?? crash;
@std::io::fmt_print(Lend.mut $out, "{}: {} at ${places: 2}{newln}", $name, $count, $price) ?? crash;
@std::io::fmt_print(Lend.mut $out, "0x{base: hex.upper, zeros, width: 4 cols}{newln}", 255) ?? crash;
@std::io::fmt_print(Lend.mut $out, "[{align: right, width: 6 cols}] {form: science, places: 2}{newln}", 42, $price) ?? crash;
@std::io::fmt_print.stored(Lend.mut $out, "{}{newln}", $tenth) ?? crash;
```

With `$name` as `"rope"`, `$count` as `3`, `$price` as an `f64.stable` holding `12.5`, and `$tenth` as an `f64.stable` holding `~0.1`, these print `hi`, `rope: 3 at $12.50`, `0x00FF`, `[    42] 1.25e1`, and `0.1000000000000000055511151231257827021181583404541015625`.

- **Holes:** `{}` takes the next value in its readable form. `{1}`, `{2}` are numbered, counting from 1, and can't be mixed with plain ones.
- **Named holes:** `{$t}` prints the variable `$t`, with shapes after a comma and fields allowed, as in `fmt_print(Lend.mut $out, "{$name}: {$count} at ${$price, places: 2}{newln}");` and `{$r.celsius}`. A hole only reads a value, never a call or maths. Named holes aren't mixed with `{}` or numbered ones.
- **Shapes are words:** `align: left`, `right` or `center`; `width:` with its unit, `cols`, `cols.east_asian`, `graphemes`, `points` or `bytes`; `places:`; `base: bin`, `oct`, `hex` or `hex.upper`; `form: science`; and bare `zeros` and `sign`.
- **Escapes in the text:** `\\`, `\"`, `\'`, `\r`, `\0`, `\xHH`, `\uHHHH`, `\UHHHHHHHH`, and `\{` and `\}` for a brace.
- **Too wide:** a value wider than its width prints whole.
- **`unit`:** prints the value and its unit, the way its own file writes it, so with `use std::units::time::seconds;`, `{unit}` prints `3600 seconds`. The package path is left off.
- **`.stored`:** prints every float exactly as it's stored.

A literal format is checked when building.

**Refused:** a bare `{` in the text, with `fix: \{`; `\n`, with `fix: {newln}`; `{0}`; mixing plain and numbered holes; more or fewer values than holes; a shape that doesn't apply, like `places:` on an integer; a width with no unit; `zeros` with no width; a shape written twice; an unknown escape; `.stdout` and `.stderr`, since the writer says where output goes, a buffered writer never given to `os::done`, and `@std::io::fmt_println`, with `fix: @std::io::fmt_print`.

**From:** D11, D50, D51, D122, D162, D165, D194, D195, D197, D210, D221, D223, D246, D247, D272, D273, and CyborgPL's format print, D461.

## 1.14 Spacing

**Rule:** spacing is part of the syntax, so every program reads the same.

| Where | Spaces | Example |
|---|---|---|
| Around `.`, `::`, `%`, `%%`, `@` | None | `fn.main`, `@std::io::fmt_print`, `$p.%area()` |
| After `$`, a unary `-`, a `~` on a literal, an opening `(`, `[`, `<`, `{` | None | `-$x`, `~0.1`, `total(Lend $xs)`, `std::coll::list<i32>`, `{$a + $b}` |
| Before a closing bracket, a postfix `?`, or an unchecked `^` | None | `read()?`, `$xs[pos^: $i]` |
| Around a binary operator, word operators and `=` included | One on each side | `1 < 8`, `$a + $b`, `$x at_least 0` |
| After a comma, or a label's `:` | One | `range[from: 1, to: 3]` |

**Refused:** `fn . main`, `std :: io`, `$a+$b`, `$a  +  $b`, `( $x )` and `{ $a + $b }`, each with the spaced version as its fix, and a line break anywhere else, such as between `end` and `fn.main`, with a fix that joins the line.

A line break inside a statement is allowed only after a comma, after an opening `(`, `[`, `<` or `{`, with the closing one then on its own line, and after a binary operator. Every block opener and closer stays on one line.

```
@std::io::fmt_print(
    Lend.mut $out,
    "{}: {} at ${places: 2}{newln}",
    $name,
    $count,
    $price
) ?? crash;
```

Indentation, line length, and the space before an opening `[` aren't decided ([12.1](12-not-decided.md#121-problems-found-writing-this)).

**From:** D23, D213, D219, D460, D463.
