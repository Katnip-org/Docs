---
title: "Lists and dicts"
---

## Lists

`list<T>` is a Scratch list, with a type on the elements.

```katnip
public scores: list<num> = [3, 1, 4, 1, 5];
public names: list<str> = ["Ember", "Splash"];
public empty: list<num> = [];
```

:::caution
Put a space before the `=`. The lexer reads `>=` as one operator, so `list<num>= [1]` is a
parse error, `Expected ',' or '>'`. The same goes for `dict<K, V>`.
:::

A trailing comma after the last element is allowed, in list and dict literals alike:

```katnip
public names: list<str> = [
    "Ember",
    "Splash",
];
```

### Indexing

Scratch lists are **1-indexed**, and so are Katnip's.

```katnip
private first: num = scores[1];
scores[2] = scores[2] + 1;
scores[2] += 1;              # compound assignment through an index
```

### Methods

```katnip
scores.add(7);                       # append
scores.clear();                      # delete all
private n: num = scores.length();
private has: bool = scores.contains(4);
private at: num = scores.indexOf(5);    # 0 if absent
scores.show();                       # show the list monitor
scores.hide();
scores.insert(9, 1);                 # 9 becomes the first item
private gone: num = scores.remove(1);   # delete an item and keep its value
scores.merge(other);                 # append every item of another list
```

Every method also has a namespace form — `list.contains(scores, 4)` — but it does not build
today; codegen looks for a variable named `list`. Use the receiver form.

You can add methods of your own with a first parameter named `self`. See
[Methods](/language/procedures/#methods).

### Iterating

```katnip
for (s, scores) {
    total += s;
}
```

Scratch re-reads the count on every iteration, so adding to a list inside its own loop extends
the loop.

### Passing a list to a procedure

A list or dict can be a parameter, and writes reach the caller's list:

```katnip
proc fill(xs: list<num>, n: num) -> void { xs.add(n); }

fill(scores, 1);
fill(highScores, 2);
```

Scratch can't pass a list, so the compiler generates one copy of the procedure per sprite and
set of lists. A slice is passed as a hidden list, and `keys()` or `values()` as a copy, so a write
to one of those doesn't reach the original. A literal can't be passed, and a generated copy drops
[`@proccode`](/language/decorators/#proccode).

A procedure can also [return a list](/language/procedures/#returning-a-list).

## Dicts

`dict<K, V>` has no Scratch equivalent. Katnip backs each dict with **two parallel Scratch
lists** — for `stock`, they are `stock_keys` and `stock_vals` — and keeps their indices in
step.

```katnip
public stock: dict<str, num> = {"apple": 2, "banana": 5};
```

### Reading and writing

```katnip
private apples: num = stock["apple"];
stock["cherry"] = 7;        # key missing → appended
stock["apple"] = 3;         # key present → replaced in place
stock["apple"] += 1;
```

A read resolves the key column to an index, then reads the value column at that index.

### Iterating

```katnip
for ((name, count), stock) {
    report(name, count);
}
```

The `(name, count)` tuple pattern walks both columns together.

### Methods

```katnip
stock.contains("apple");
stock.length();
stock.merge(other);                      # shared keys take the new value

for (name, stock.keys()) { ... }         # keys() and values() are live and read-only
private names: list<str> = stock.keys(); # storing one in a list copies it
```

Keys are case-insensitive, because Scratch's list lookups are. See
[the dict API](/stdlib/collections/#dict).

### Where a list can be declared

Top level, sprite level, and inside a script or procedure all lower. The difference is
*when* the contents arrive: a top-level list with all-literal contents is baked into the
project file, while one declared inside a script is cleared and refilled at that point on
every run.

```katnip
events.onFlag() {
    private xs: list<num> = [1, 2, 3];   # clear, then three `add` blocks, right here
    looks.say(f"{xs[1]}");
}
```

There is still one Scratch list behind it, shared by every run of that script — Scratch has
no local lists, so a declaration inside a body is a placement, not a scope.

## How literals reach the project

If every element is a literal, the contents are **baked into the project file** and are
present the moment the project loads:

```katnip
public scores: list<num> = [3, 1, 4, 1, 5];
```

If any element needs a block to compute, the whole list is instead **rebuilt by a
green-flag script**:

```katnip
public roster: list<num> = [1, double(4), 9];
```

That distinction matters when another green-flag script reads the list — Scratch does not
order concurrent scripts for you. If you depend on it, broadcast after the rebuild rather
than racing it.

## Loading a list or dict from a file

`import("./file")` with a `.csv` or `.json` path reads the file at compile time and acts as
if you had typed the literal yourself. The path is relative to the source file, and a missing
or malformed file is an error reported at the path.

```katnip
private levels: list<num> = import("./levels.csv");
private scores: dict<str, num> = import("./scores.json");
private names = import("./names.csv");
```

| File | Must be | Becomes |
| --- | --- | --- |
| `.csv` | a single row or a single column | a list |
| `.json` | a flat array | a list |
| `.json` | a flat object | a dict |

JSON values must be strings, numbers or booleans, so a nested array or object is an error, and
so is a CSV grid. CSV cells that look like numbers become numbers, quoted cells keep their
whitespace, and blank lines are skipped.

Data files are separate from the module form, `import "./lib.knip";`, which has no parentheses.
Data can be loaded in an imported module too; the path is then relative to that module.

## Slices

`value[start:stop:step]` works on a `str` or a `list`. Like everything else here it is **1-based
and stop-inclusive**, matching `range()`:

```katnip
private s: str = "abcdef";
s[2:4];      # "bcd"
s[:2];       # "ab"
s[5:];       # "ef"
s[1:5:2];    # "ace"
s[::-1];     # "fedcba"

private part = scores[2:3];       # a new list
for (x, scores[2:]) { ... }       # a slice can be walked
scores = scores[2:];              # or replace the list
```

A bound past the end stops at the end. A step of 0 is an error. If the step is computed rather
than a literal, both bounds are required, because an omitted bound depends on its sign. A dict
cannot be sliced, and neither can a list of structs.

A string slice with literal bounds covering at most 8 letters, such as `s[2:4]`, becomes `letter of`
and `join` blocks. Any other slice calls a procedure, added once to the project, which runs
without a screen refresh.

## Copying a whole list

Assigning one list to another copies it. After the copy, the two lists are separate:

```katnip
a = b;                         # a becomes a copy of b
private c: list<num> = b;      # so does c
a = b[2:];                     # a slice
a = stock.keys();              # a dict's keys() or values()
a = pairs();                   # a procedure that returns a list
```

`a + b` still stops the build. Use `a.merge(b)` to append instead. A whole dict can't be
replaced yet.

## Repeating a literal

A list literal times a literal count is folded at compile time:

```katnip
public grid: list<str> = [""] * 400;
public pattern = [1, 2] * 3;          # [1, 2, 1, 2, 1, 2]
```

The count has to be a literal. `[0] * n` stops the build.

## Strings behave like sequences

```katnip
private c: str = greeting[1];            # 1-based, operator_letter_of
private n: num = len(greeting);
private has: bool = greeting.contains("at");

for (letter, greeting) { ... }
```

See [Slices](#slices) for `greeting[2:4]`.

## Generic helpers

```katnip
private paired: (list<str>, list<num>) = zip(names, powers);
private tagged: (list<num>, list<str>) = enumerate(names);
```

The types infer correctly, as `T` binds from the arguments. Used **as a value** like this, all
three of `zip`, `enumerate` and `range` type-check and then fail the build.

Use all three directly in a `for` header instead, where they fold into the loop counter and
never build anything:

```katnip
for ((name, power), zip(names, powers)) {
    report(name, power);
}
```

See [Control flow](/language/control-flow/#a-zip-or-enumerate-pair).
