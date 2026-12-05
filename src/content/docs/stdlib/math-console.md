---
title: "math and console"
---

## math

### Constants ✅

```katnip
math.pi     3.141592653589793
math.e      2.718281828459045
math.tau    6.283185307179586
```

These fold to their literal value at compile time, so they cost nothing at runtime:

```katnip
private turns: num = math.pi * 2;
motion.forward(10 * math.pi);
```

### Random, round and mod ✅

```katnip
math.random(low: num, high: num) -> num     ✅   # operator_random
math.round(value: num) -> num               ✅   # operator_round
math.mod(value1: num, value2: num) -> num   ✅   # operator_mod, the same block as %
```

```katnip
private roll: num = math.random(1, 6);
private chance: num = math.random(0.0, 1.0);    # fractional
```

A whole number written with a point keeps it, because Scratch treats the two differently:
`math.random(0, 1)` picks 0 or 1, and `math.random(0.0, 1.0)` can pick anything between.

### Functions ✅

`operator_mathop` is Scratch's one-block maths menu, and `math` wraps it twice: the raw
`math.op`, plus a named `builds` procedure per operation that inlines to the same block.

```katnip
math.op(op: MathOp, value: num) -> num     ✅   # operator_mathop

math.abs(value: num)   -> num    ✅        math.ln(value: num)   -> num    ✅
math.floor(value: num) -> num    ✅        math.log(value: num)  -> num    ✅
math.ceil(value: num)  -> num    ✅        math.epow(value: num) -> num    ✅   # e ^ value
math.sqrt(value: num)  -> num    ✅        math.tenpow(value: num) -> num  ✅   # 10 ^ value

math.sin(value: num)  -> num    ✅         math.asin(value: num) -> num    ✅
math.cos(value: num)  -> num    ✅         math.acos(value: num) -> num    ✅
math.tan(value: num)  -> num    ✅         math.atan(value: num) -> num    ✅
```

```katnip
private root: num = math.sqrt(16);
private steps: num = math.floor(distance / 10);
private same: num = math.op(math.MathOp.SQRT, 16);   # identical output
```

Trigonometry is in **degrees**, as everywhere in Scratch.

#### `MathOp`

| Member | Value | | Member | Value |
| --- | --- | --- | --- | --- |
| `MathOp.ABS` | `"abs"` | | `MathOp.ASIN` | `"asin"` |
| `MathOp.FLOOR` | `"floor"` | | `MathOp.ACOS` | `"acos"` |
| `MathOp.CEIL` | `"ceiling"` | | `MathOp.ATAN` | `"atan"` |
| `MathOp.SQRT` | `"sqrt"` | | `MathOp.LN` | `"ln"` |
| `MathOp.SIN` | `"sin"` | | `MathOp.LOG` | `"log"` |
| `MathOp.COS` | `"cos"` | | `MathOp.EPOW` | `"e ^"` |
| `MathOp.TAN` | `"tan"` | | `MathOp.TENPOW` | `"10 ^"` |

Reach it through the namespace — `math.MathOp.SQRT`. A matching literal works too:
`math.op("sqrt", 16)`.

### `math.pow` ✅

```katnip
math.pow(base: num, exponent: num) -> num     ✅   # what ** calls
```

A whole exponent is computed by multiplying, so `b ** 10` is exact. A fractional one goes through
`e ^ (exponent * ln(base))`, and a negative base with a fractional exponent gives `NaN`. It is a
procedure that runs without a screen refresh, added to the project only if used. The `**`
operator skips it when plain blocks will do; see [Powers](/language/operators/#powers).

### What is missing

No `min` or `max`. Scratch has no block for either, so write them:

```katnip
proc max(a: num, b: num) -> num {
    if (a > b) { return a; }
    return b;
}
```

## console

```katnip
console.input(prompt: str) -> str   ✅   # asks, then reads the answer
console.log(msg: str) -> void       ⛔
console.warn(msg: str) -> void      ⛔
console.error(msg: str) -> void     ⛔
```

```katnip
private name: str = console.input("What is your name?");
looks.say(f"Welcome, {name}!", 2);
```

:::caution
`log`, `warn` and `error` resolve to `katnip_*` opcodes with no codegen, so they type-check and
then fail the build. You will see `console.log` in several example files. Those examples do not
build.
:::

### What to use instead of `log`

Say it:

```katnip
looks.say(f"score is {score}", 1);
```

Or keep a log list, which persists and is scrollable:

```katnip
public logLines: list<str> = [];

proc log(msg: str) -> void {
    logLines.add(msg);
    logLines.show();
}
```
