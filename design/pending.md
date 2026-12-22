# Pending: undecided Cyborg design questions

Saved on 2026-12-17 at 18:07, before a compaction, at Tankun's request ("save even the undecided"). Each item says where
it stands. Decided ones are in `DECISIONS.md`. On 2026-12-17, D489 to D498 began making Cyborg look like the house
languages, Flint and Wax, with its own syntax kept only for its speciality.

## Waiting on an answer when the session paused

1. **`ctm` (Flint D16 to D18).** Asked: should Cyborg take Flint's `ctm`, replacing `const`, `bake` and `.baked`, with
   any procedure allowed to run at build time if it can, and D89's step limit kept? `ctm $week : i32 = seconds_in(7);`
   is worked out while building, `ctm mut` only works out a starting value, and a value mixing build and run time
   is split into two statements. Wax Design Claude described Flint's version in full.
2. **Pure procedures.** Proposed `proc.mfn` (maths function) replacing `fn.pure`, and `proc.mfn.baked` replacing
   `fn.pure.baked`. Tankun proposed `proc.mfn`; not yet confirmed. `.baked` likely goes if `ctm` is taken.

## Raised, not yet asked or answered

3. **Methods called with `|>`** (Flint D37; Wax is taking it too, Wax D164). Tankun suggested it through Wax Design
   Claude. In Cyborg the starting value already writes its ownership word in a pipe (D446), so
   `LEND.mut $goblin |> hit(by: 5)` could replace `.%` and `.%^` (D493) entirely. How Wax fits it with its slides
   (Wax D22, D180) was still being settled there.
4. **Spaced ` : ` for types, tight `:` for values in lists** (Wax D228). Asked, not answered: `$count : i64`,
   `celsius : i32`, against `Reading{celsius: 21}`, `heal(by: 10)`, `[min: 0]`. Examples since D492 already use the
   spaced form. Depends on it: a struct's values take `:` (Flint D25), replacing D57's `=`.
5. **Unchecked versions' new mark.** D493 cleared D463's `^`. Tankun's fn sketch used a doubled backtick before a
   contract, meaning "can be removed depending on the build mode". Open: is that mark for contracts only, or also for
   unchecked versions? Stacking a symbol makes a new one (Tankun: "stacking the same symbol could mean another thing
   entirely"), so it doesn't clash with single backticks for borrow sources (D171). `#` was turned down: it marks an
   exception to a syntax rule only (D490).
6. **Tankun's fn sketch, other parts:** a `run BEGIN … END run` block separating what describes a procedure (labels,
   contracts) from what runs; `ret.val` for the result in `ensures` (12.11 lists `result` as a placeholder).
   `-> _` is settled: `_` repeats the type written on the left (D503).
7. **`^$` for a name that can't change**, from the grader idea (D493). Probably moot now that such a name says
   `immut` (D499).
8. **The symbol rule.** Proposed, not logged: a symbol of several characters is read either as one picture (`->`,
   `??`, `::`) or as its parts, and parts keep their meaning everywhere. Stacking a symbol makes a new symbol. D494
   removed `!=`, so `!` is free.
9. **House renames.** Tankun, 2026-12-21: `struct` against Wax's `record` is "not really a specialty there". Proposed
   and put off ("Later. Save."): take `record` for `struct`, `one_of` for `union.tagged`, `requirement` and
   `meets {…}` for `interface` and `satisfies`, and `elif` for `else if`. `fam` is settled as
   `kinds` and `group` (D505). Layouts stay as narrowings, like `record.packed`. Wax Design Claude confirmed on 2026-12-21 that all
   four are current in Wax; none has come up for Friend. Separate, since they change how things work: `unused` for a
   name never read, `labels {…}` and `defaults {…}`, and whether a procedure with no result ends at `END` with no
   `void`, as Wax and Flint do, which would undo D448's `return void;`. Failures stay `fails {…}`, not the house's
   `! {…}`, unless the symbol rule changes.
10. **Cases to check against D500's three lines:** a bare integer `div` (safest `div.exact`), a bare float-to-integer
    `as` (safest `as.exact`), and whether writing a default out, as `f64.stable`, is then refused, as `str.utf8` was.
11. **`< >`'s second job** of naming a borrow's sources, as `LEND from <$a, $b>`: kept or not (D489 left it open).
12. **Text fill-ins** are settled as `#{ }` (D502). Still open: how text holds a literal `#{`. Also open from D503:
    `_` on a struct's fields. And from D504: a removed item put back, what each kind of map needs of its keys, and
    whether `map.any_order` gives the same order on every run.
13. **The compile-time block** Tankun asked for on 2026-11-22: a block that runs while compiling, can print to the
    build output, and whose result can be baked. Asked whether it's a named block ending in a `return`; never answered.
    Ties in with `ctm` (item 1), since Flint hasn't decided `ctm` on blocks.
14. **Older open items:** the failure name for `.%checked_as` (`encoding_failed.bad_bytes`, proposed), `os::done`'s
    group, the clock's names (D473), and whether handlers get their own block (D488).

15. **`immut` elsewhere (D499):** whether parameters, a `for`'s name or a `match`'s ever say it, and how it sits with
    `ctm` (item 1), as in `ctm $week` against `immut $week`.
16. **Which house language to follow.** Wax Design Claude reported on 2026-12-21 that Flint is abandoned and Friend is
    its successor. Asked whether undecided questions follow Wax or Friend; not answered.

17. **`must_Give`'s new spelling.** D492 made `Give` into `GIVE`, and Tankun said `must_GIVE` "feels weird". Claude's
    lean is `record.must_give`, all lowercase: it's a narrowing, which D492 keeps lowercase, and it describes a type,
    where a screaming word marks a handoff happening there. Not answered.

18. **Richer units.** Tankun, 2026-12-21: "also add enriching our units even more". Claude's four ideas, 2026-12-22, none
    answered; Tankun wants the term names (item 9) first:
    - **Two units with different names don't mix, even when made of the same thing**, without `as`. Today energy and
      torque, both newtons x meters, can be stored as each other. Ada keeps them apart as two types. Claude's first pick.
    - **Points that know where they start**, so wall-clock time and time since startup can't be subtracted.
    - **Chip units**, like clock ticks, worked out from `milliseconds` while building.
    - **Smarter printing**, like `1 h 23 min 45 s`, when asked for.

## Work not done yet

- **Respelling.** The standard and the tests still use the old syntax for D489 to D505 (the tests still say `map.hash`): `fam`, `{ }` text fill-ins, `[ ]` parameters, `{ }`
  grouping, `:`/`end` blocks, `Lend`, `==`, `let`, `change`, `fn`, `str`, lowercase own types. The respell waits until
  items 1 to 12 settle, so it's done once.
- **The oracle's prompt** (`design/oracle-next-round-prompt.md`) covers decisions up to D488 only.

## Settled on 2026-12-17, for reference

D489 Flint's brackets; D490 `#( )` grouping; D491 safest defaults in code; D492 `BEGIN`/`END` and screaming ownership
words; D493 `^` as a grader, `.%^`; D494 `eq`/`not_eq`; D495 `=`, `<-`, no `let`, no `change`, `_` required; D496
casing; D497 `text`; D498 `proc`. Number types stay `i32`, `u8`, `f64` (the long form `stable 32 bit BinFloat` was
tried and dropped as too long); plain numbers keep taking no ownership word.
