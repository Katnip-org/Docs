---
title: "Types"
---

Every expression in Katnip has a type, and the compiler checks them before emitting a
single block. Scratch itself has no types at all — it coerces everything at runtime — so
this whole layer exists purely at compile time and costs nothing in the output.

## Primitives

| Type | Holds | Scratch equivalent |
| --- | --- | --- |
| `num` | numbers, integer or decimal | a value in a number slot |
| `str` | text | a value in a text slot |
| `bool` | `true` / `false` | a hexagonal boolean slot |
| `void` | nothing; a proc's "returns no value" | a stack block |
| `any` | anything; opts out of checking | — |

```katnip
private count: num = 3;
private name: str = "Katnip";
private ready: bool = true;
```

`true` and `false` are declared in the prelude, not keywords. They exist because Scratch
has no boolean literal: `true` is `"true" == "true"` and `false` is `"false" == ""`.

## Collections

```katnip
public scores: list<num> = [3, 1, 4, 1, 5];
public stock: dict<str, num> = {"apple": 2, "banana": 5};
```

`list<T>` is a Scratch list. `dict<K, V>` is a Katnip invention backed by *two* Scratch
lists — `stock_keys` and `stock_vals` — kept in step.

Full detail in [Lists and dicts](/language/collections/).

## Tuples

A fixed-length, positionally-typed group:

```katnip
proc bounds() -> (num, num) { return (1, 10); }

(lo, hi) = bounds();
(lo, hi) = (hi, lo);      # swap
```

Tuple types are checked structurally — `(num, num)` and `(num, num)` are the same type no
matter where they were written. They are used for multi-value returns and for the
`(key, value)` binding in a dict `for` loop.

:::caution
A tuple can only be returned, unpacked with a pattern, or walked in a `for` header. Unpack with
`(a, b) = f();`, where each target is a plain variable. Storing a tuple in a variable or a list
stops the build.
:::

## Unions

A value that may be one of several types, written with `|`:

```katnip
proc goTo(position: Target | str) -> void {}
```

Assignability works in both directions: a `str` fits a `Target | str` parameter, and a
`Target | str` fits a `str` parameter only if every member is assignable.

The standard library uses unions to let you pass either a named target or a raw string:

```katnip
motion.goTo("_random_");         # str arm
sensing.touching("_edge_");      # str arm
clone.create("_myself_");        # str arm
```

## Enums

Nominal, not structural — two enums that share a member name never compare equal.

```katnip
enum Fruit { apple, banana, cherry }
enum Team { red = "R", blue = "B" }
```

A literal that matches one of an enum's member values is assignable to that enum, so
`private t: Team = "R";` and `private t: Team = Team.red;` mean the same thing. A *computed*
value of the backing type is not — see [Enums and structs](/language/enums-and-structs/#literal-coercion).

## Structs

Nominal record types with named fields:

```katnip
struct Point { x: num, y: num }
```

Each field becomes its own Scratch variable, and a `list<Point>` becomes one list per field.
See [Enums and structs](/language/enums-and-structs/#structs).

## Inference

An annotation is optional whenever there is an initializer to infer from:

```katnip
private count = 3;              # num
private name = "Katnip";        # str
private scores = [3, 1, 4];     # list<num>
private mixed = [1, "a"];       # a list of a union
private info = {"a": "x", "b": 1};   # dict<str, str | num>
```

Mixed elements infer a union. To accept one in an annotation, write the union:
`dict<str, str | num>`. A narrower `dict<str, str>` rejects the literal above.

Annotate when you want the compiler to hold you to something:

```katnip
private scores: list<num> = [];   # otherwise the element type is open
```

Procedure parameters and return types are **always** annotated. There is no inference
across a procedure boundary.

## Generics in the standard library

The stdlib declares typevars `T`, `K`, and `V`, which bind from the receiver and the
arguments at each call:

```katnip
private fighters: list<str> = ["Ember", "Splash"];

fighters.contains("Ember");   # T binds to str  -> bool
fighters.length();            # T binds to str  -> num
zip(fighters, powers);        # -> (list<str>, list<num>)
enumerate(fighters);          # -> (list<num>, list<str>)
```

You cannot declare your own generic procedures — typevars are a stdlib facility.

## Type conversion

Katnip does *not* silently convert. `num` into a `str` slot is an error. Three prelude
casts fix that, and they build:

```katnip
private s: str = Str(42);       # ✅
private n: num = Num(answer);   # ✅
private b: bool = Bool(flag);   # ✅
```

A cast **inlines the value unchanged**. It changes the type the checker sees and emits no
block of its own. Scratch coerces at runtime anyway, so there is nothing for it to do;
`Num("abc")` is still `"abc"` in the block tree, not `0`. `Bool(x)` in a boolean slot puts
`x` in as-is, so Scratch applies its own truthiness.

If you want a *real* `num` → `str` conversion in the output, an interpolated string lowers
to `join`:

```katnip
private s: str = f"{42}";
```

`List()` and `Var()` cross between lists and plain values; see
[Casts](/stdlib/prelude/#casts). `typeof()` still fails the build.
