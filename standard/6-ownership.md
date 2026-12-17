# 6. Ownership

| Section | What | In short |
|---|---|---|
| [6.1](#61-the-words) | All the words | One table |
| [6.2](#62-give-and-given) | `Give`, `Given` | Ownership moves |
| [6.3](#63-copy) | `Copy` | A separate copy |
| [6.4](#64-lend-and-lent) | `Lend`, `Lent` | Read-only borrow |
| [6.5](#65-lendmut-and-lentmut) | `Lend.mut`, `Lent.mut` | Borrow that may change it |
| [6.6](#66-plain-numbers-and-bool) | Plain numbers, `bool` | Always copied, no word |
| [6.7](#67-no-implicit-ownership) | No implicit ownership | Every hand-off shows |
| [6.8](#68--and--lending-a-receiver) | `%`, `%%` | How a method lends its receiver |
| [6.9](#69-must_give) | `must_Give`, `finish` | Handed off exactly once |
| [6.10](#610-stored-borrows) | `Lend from` | A borrow as a type, returned or in a struct |
| [6.11](#611-no-word-needed) | No word needed | Reading in place, fresh values |
| [6.12](#612-defer) | `defer` | Ends a value when its block ends, however it ends |

## 6.1 The words

**Rule:** the call and the parameter both say it, and they must match.

| At the call | On the parameter | Meaning |
|---|---|---|
| `Give $x` | `Given` | Ownership moves, and `$x` can't be used afterwards |
| `Copy $x` | `Given` | The function owns a separate copy, and the caller's is untouched |
| `Lend $x` | `Lent` | Temporary read-only access, and the caller keeps it |
| `Lend.mut $x` | `Lent.mut` | Temporary access that may change it, and nothing else uses it meanwhile |

These are Radium's words, unchanged.

**From:** D2, D181.

## 6.2 `Give` and `Given`

**Rule:** `Give` moves ownership, and the value can't be used afterwards, on any path.

```
fn close [$f: Given open_file] -> void:
    …
end fn close

close(Give $f);
```

**Refused:** using `$f` after `Give $f`.

**From:** D2.

## 6.3 `Copy`

**Rule:** `Copy` hands over a separate copy, to a `Given` parameter. There is no parameter word for `Copy`.

**Refused:** `Copy` on an integer or `bool` ([6.6](#66-plain-numbers-and-bool)).

**From:** D2.

## 6.4 `Lend` and `Lent`

**Rule:** a parameter that's only read says `Lent`, and the call writes `Lend`. A parameter holding something with a choice of how it's held, like a struct or a list, always says `Lent`, `Lent.mut` or `Given`. A plain number, a `bool` or a view has no such choice, since it's only ever copied, so it's bare.

```
fn total [$xs: Lent std::coll::list<i32>[len.max: inf items]] -> i32:
    …
end fn total

let $t: i32 = total(Lend $xs);
```

**Refused:** a bare parameter of a struct or list, with a fix asking for `Lent`, `Lent.mut` or `Given`.

**From:** D2, D182, D393.

## 6.5 `Lend.mut` and `Lent.mut`

**Rule:** the function may change the value, the caller keeps it, and nothing else uses it meanwhile.

```
fn add_row [$t: Lent.mut transaction] -> void:
    …
end fn add_row

add_row(Lend.mut $t);
```

**From:** D2.

## 6.6 Plain numbers and `bool`

**Rule:** they're always copied, and take no word. That covers `i32`, `f64`, bounded integers, numbers with units and `d32`. The one exception is `Lend.mut`, which lets a function change one:

```
fn bump [$n: Lent.mut i32] -> void:
    change $n = $n + 1;
    return void;
end fn bump

bump(Lend.mut $count);
```

A plain number parameter can't be changed, so a function can't quietly change its own copy.

**Refused:** `Give`, `Copy` and `Lend` on them, and `change` on a plain number parameter.

**From:** D2, D123, D125, D184.

## 6.7 No implicit ownership

**Rule:** every hand-off shows on the page, including one to a method's receiver, into a name, a `return` or a field.

`change` doesn't stand in for an ownership word. A value handed into a name, a `return` or a field takes `Give` or `Copy`. `Lend` needs a type that's a stored borrow ([6.10](#610-stored-borrows)).

```
let $k: str[len.max: 32 bytes] = Copy $s;
return Give $t;
name_tag[text = Give $s]
```

A bare `str` is a read-only view, so copying one needs no word, like a plain number: `let $k: str = $s;`.

**Refused:** `change $xs = $xs.append(val: 4)`, and a whole struct or list passed or stored with no word.

**From:** D2, D3, D368.

## 6.8 `%` and `%%`: lending a receiver

**Rule:** on a method call, `.%` lends the receiver read-only, and `.%%` lends it to change. They're short forms of `Lend` and `Lend.mut`, so after either one the value is still alive, and the call alone shows whether the receiver might change. The declaration's receiver has to match: a bare receiver for `%`, and `Lent.mut` for `%%`. A search for `%%` finds every method call that changes its receiver.

```
$p.%area();
$xs.std::coll::list.%%append(val: 4) ?? crash;
```

**Refused:** `total(%$xs)`, because `%` goes only on a method call, a `.%` on a method that changes its receiver, with `fix: .%%`, and a `.%%` on one that doesn't, with `fix: .%`. Methods can't give their receiver away: write `close(Give $f)`.

**From:** D4, D5, D115, D211.

## 6.9 `must_Give`

**Rule:** a `must_Give` type is linear: it's handed off with `Give` exactly once. Lending doesn't count.

Every value that owns memory is `must_Give`, and ends with a function called `done`, as in `os::done`, `std::coll::list.done`, `str.done` and `std::mem::arena.done`, or, for a box, with `take`, which hands its value back ([2.23](2-values-and-types.md#223-one-value-on-the-heap-stdmembox)). Nothing is ever freed automatically: you write every free, and the compiler checks every one, so a leak is a compile error as much as a double free or a use after free. That covers growable lists ([2.10](2-values-and-types.md#210-lists)), strings made with `as str`, maps, and any struct or type holding one. `defer` ([6.12](#612-defer)) keeps the freeing in one place.

```
struct.must_Give open_file:
    …
end struct.must_Give open_file
```

Giving it to a function passes the duty along. `finish` ends it, and only the kit or file that declared the type can write that.

```
fn close [$f: Given open_file] -> void:
    …
    finish $f;
    return void;
end fn close
```

A function can return one, which hands the duty to the caller. A struct holding one is `must_Give` too, and says so:

```
fn open [$path: str] -> open_file:
    …
end fn open

struct.must_Give log:
    file: open_file;
end struct.must_Give log
```

A field can be moved out of something you own. After that, the only things left are moving out its other fields, or `finish`:

```
fn close_log [$l: Given log] -> void:
    close(Give $l.file);
    finish $l;
    return void;
end fn close_log
```

**Refused:** forgetting it, giving it twice, `finish` outside the kit or file that declared the type, `finish` while a `must_Give` field inside hasn't been given away, a struct holding a `must_Give` field without saying `must_Give`, with the fix shown, moving a field out of something borrowed, and using a value whole after a field has been moved out.

**From:** D2, D57, D129, D177, D185, D325, D452.

## 6.10 Stored borrows

**Rule:** a stored borrow is a type.

```
Lend from $r reading
Lend from <$a, $b> reading
Lend from program reading
Lend.mut from $r reading
```

A stored borrow ends at its last use. `.held` makes it last until the end of its block instead, even if it's never used again:

```
let mut $r: reading = reading[celsius = 21, time = 3600 std::units::time::seconds];
let $view: Lend from $r reading = Lend $r;
@std::io::fmt_print(Lend.mut $out, "{}{newln}", $view.celsius) ?? crash;
change $r.celsius = 22;

let $lock: Lend.held from $r reading = Lend $r;
@std::io::fmt_print(Lend.mut $out, "{}{newln}", $lock.celsius) ?? crash;
```

The `change` is fine, because `$view` isn't used after the print. After `$lock`, nothing can change `$r` until the block ends. `Lend.mut.held` works the same way, and `held` is a placeholder name.

A function can return a borrow by naming where it comes from. That's Cyborg's lifetime: `from $a` means it lives as long as `$a`.

```
fn warmer [$a: Lent reading, $b: Lent reading] -> Lend from <$a, $b> reading:
    if $a.celsius > $b.celsius:
        return Lend $a;
    else:
        return Lend $b;
    end if
end fn warmer

let $w: Lend from <$x, $y> reading = warmer(Lend $x, Lend $y);
```

- It comes only from a parameter, a named source or `program`.
- The body is checked against the claim.
- `<$a, $b>` lasts only while both do.
- At the call, the result's sources become the arguments, and each of those has to be a named value.

**Refused:** borrowing a local or a `Given` parameter, returning `Lend $b` from `-> Lend from $a`, a fresh argument the result borrows from, and a borrow of a plain number ([6.6](#66-plain-numbers-and-bool)).

A struct can hold a borrow. It names its sources in backticks, and a type fills them in, in the declared order:

```
struct index <`text`, `table`: lasts_at_least `text`>:
    words: Lend from `text` reading;
    lookup: Lend from `table` reading;
end struct index

fn build [$article: Lent reading, $list: Lent reading] -> index<`text`: $article, `table`: $list>:
    requires $list lasts_at_least $article;
    return index[words = Lend $article, lookup = Lend $list];
end fn build
```

- Each source is used by a field, and has its own name.
- `program` is a source that lasts until the program ends.
- A function states which parameter lasts longer with `requires … lasts_at_least …;`, and every call meets it.
- A function names a borrow inside a parameter with its own sources: ``fn shown <`t`> [$v: view<`text`: `t`>]``.

A `union.tagged` case can hold a borrow the same way:

```
union.tagged lookup <`text`>:
    found[item: Lend from `text` reading];
    missing;
end union.tagged lookup
```

**Refused:** leaving a source out, a source no field or case uses, and the same `lasts_at_least` fact written twice.

Lending an item locks the whole list, and its type names the list:

```
fn first [$xs: Lent std::coll::list<reading>[len.min: 1 items]] -> Lend from $xs reading:
    return Lend $xs[pos: 1];
end fn first
```

Lending a field locks only that field, though its type still names the whole value. Different fields are separate:

```
adjust(Lend.mut $r.celsius, Lend.mut $r.time);
```

**Refused:** `Give $r` or `Lend.mut $r` while one of its fields is lent.

A stored borrow can be lent on, and the new borrow names the original value:

```
let $m: Lend.mut from $r reading = Lend.mut $r;
warm_up(Lend.mut $m);
change $m.celsius = 30;
```

While `Lend.mut $m` is held, `$m` can't be used. While `Lend $m` is held, `$m` can be read but not changed. `Give $m` is refused.

A parameter is never typed as a stored borrow, because `Lent` already is one, and `Lent.mut` already is the changing one.

**Refused:** `fn show [$v: Lend from $r reading]`, with `fix: $v: Lent reading`, and `Lend.mut from` on a parameter, with `fix: Lent.mut`.

**From:** D2, D169, D170, D171, D172, D173, D174, D175, D176.

## 6.11 No word needed

**Rule:** reading a field in place, and a fresh value that has no holder yet, take no word, since there's no choice to write.

```
$xs.len
reading[celsius = 21, time = 3600 std::units::time::seconds]
```

**From:** D2, D182, D393.

## 6.12 `defer`

**Rule:** `defer` runs a statement when its block ends, however it ends: reaching `end`, `return`, `fail`, `?` or `break`. Deferred statements run in reverse order, so things are torn down opposite to how they were built. A deferred `Give` ends the value's duty on every path, so `must_Give` is met once, where the value is made. Until then the value is still yours to read and change.

```
fn total_of_both [$alloc: Lent os::mem::heap] -> i64 fails [out_of_memory, bad_number]:
    let mut $xs: std::coll::list<i64>[len.max: inf items] = std::coll::list.empty;
    defer std::coll::list.done(Give $xs, alloc: Lend $alloc);
    read_numbers(Lend.mut $xs, alloc: Lend $alloc)?;

    let mut $ys: std::coll::list<i64>[len.max: inf items] = std::coll::list.empty;
    defer std::coll::list.done(Give $ys, alloc: Lend $alloc);
    read_numbers(Lend.mut $ys, alloc: Lend $alloc)?;

    return sum(Lend $xs) + sum(Lend $ys);
end fn total_of_both
```

**Refused:** giving away a value a `defer` has already promised, as in `consume(Give $xs);` after the `defer` above.

**From:** D325, and Zig's `defer`.
