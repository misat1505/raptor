# Language guide

This is the user-facing description of Raptor. The exact syntax is in
[grammar.md](grammar.md), built-in functions are in
[standard-library.md](standard-library.md), and known rough edges are in
[limitations.md](limitations.md).

- [Program structure](#program-structure)
- [Variables](#variables)
- [Types](#types)
- [Operators](#operators)
- [Casts](#casts)
- [Strings and characters](#strings-and-characters)
- [Vectors](#vectors)
- [Control flow](#control-flow)
- [Functions](#functions)
- [Structs](#structs)
- [Enums and pattern matching](#enums-and-pattern-matching)
- [`match` and `if` as values: `lift`](#match-and-if-as-values-lift)
- [Methods and `extend`](#methods-and-extend)
- [Interfaces](#interfaces)
- [Value and reference semantics](#value-and-reference-semantics)
- [Modules](#modules)
- [Calling C](#calling-c)
- [Runtime errors](#runtime-errors)

## Program structure

A Raptor program is executed **top to bottom**. Top-level statements are the
entry point.

```raptor
println("Hello, Raptor");
```

A function called `main` has no special meaning. It runs only if you call it:

```raptor
fn main(): void {
    println("Hello from main");
}

main();
```

Functions and types may be declared after the code that uses them. They can only
be declared at the top level, never inside a block or another function.

Comments start with `#` and run to the end of the line. There are no block
comments.

## Variables

Variables are declared with `let` and always need an initial value. All
variables are mutable. The type is inferred, or written after a colon.

```raptor
let count = 0;
let ratio: f64 = 0.5;
let names: str[] = [];

count += 1;
ratio = ratio * 2.0;
names.push("raptor");
println(count as str + " " + ratio as str + " " + names[0]);
```

- An empty vector literal needs an annotation (`let v: i64[] = [];`).
- A name cannot be declared twice in one scope. An inner block may shadow it.
- **Functions and methods cannot see top-level variables.** Pass what they need
  as parameters.
- An unused variable or parameter produces a warning.

## Types

| Type                      | Description                                             |
| ------------------------- | ------------------------------------------------------- |
| `i8` `i16` `i32` `i64`    | Signed integers                                         |
| `u8` `u16` `u32` `u64`    | Unsigned integers                                       |
| `f64`                     | 64-bit floating point                                   |
| `bool`                    | `true` / `false`                                        |
| `char`                    | One byte of text, e.g. `'a'`                            |
| `str`                     | Byte string                                             |
| `T[]`                     | Growable vector of `T`; nests (`i64[][]`)               |
| `struct` / `enum` names   | User-defined types                                      |
| `void`                    | Only as a return type                                   |

There are **no implicit conversions**. An integer literal is an `i64` and a
literal with a decimal point is an `f64`, so other widths need a cast:

```raptor
let small: u8 = 200 as u8;
let wide = 5 as i32;
let sum = wide + 1 as i32;
println(small as str + " " + sum as str);
```

Number literals may use `'` between digits: `1'000'000`. Leading zeros
(`007`) are rejected. There are no hexadecimal, binary or exponent literals,
and a negative number is the unary `-` applied to a literal.

## Operators

From the tightest binding to the loosest:

| Level | Operators                    | Notes                                  |
| ----- | ---------------------------- | -------------------------------------- |
| 1     | `-x` `!x`                    | At most one: `- -1` is a syntax error  |
| 2     | `x as T`                     | At most one per operand                |
| 3     | `*` `/` `%`                  | Left associative                       |
| 4     | `+` `-`                      | Left associative                       |
| 5     | `==` `!=` `<` `<=` `>` `>=`  | Do not chain: `a < b == c` is an error |
| 6     | `&&`                         | Short-circuits                         |
| 7     | <code>&#124;&#124;</code>    | Short-circuits                         |

- Both sides of an arithmetic or comparison operator must have **the same
  type**.
- `+` also concatenates `str` and `char` in any combination. It does not
  concatenate numbers to strings; write `"n = " + n as str`.
- Comparison works on `bool`, `char`, `str`, integers and `f64`. Structs, enums
  and vectors cannot be compared. Use `matches` for enums.
- Integer division truncates toward zero.
- Compound assignment: `+=` `-=` `*=` `/=` `%=`. There is no `++` or `--`.
- There are no bitwise operators.

## Casts

| From            | Allowed targets                         |
| --------------- | --------------------------------------- |
| any integer     | any integer, `f64`, `bool`, `str`       |
| `f64`           | any integer, `bool`, `str`              |
| `bool`          | any integer, `f64`, `str`               |
| `str`           | any integer, `f64`, `bool`              |
| `char`          | `u8`, `str`                             |
| `u8`            | `char` (in addition to the integer row) |

```raptor
println((2.9 as i64) as str);
println(("123" as i64 + 1) as str);
println(("" as bool) as str);

let code = 'A' as u8;
let wider = code as i64;
println(wider as str);
```

- `f64 as <integer>` truncates toward zero.
- `str as bool` is `false` only for the empty string.
- `str as <number>` does not report bad input. It reads the leading number and
  ignores the rest: `"12abc" as i64` is `12` and `"abc" as i64` is `0`. Use
  `is_i64()` from the string library to validate first.
- Only one `as` is allowed per operand. To cast twice, use parentheses:
  `(c as u8) as i64`.

## Strings and characters

```raptor
let greeting = "Hello" + ',' + " world";
println(greeting);
println(greeting.size() as str);
println(greeting[0] as str);

let copy = greeting;
copy[0] = 'J';
println(greeting + " / " + copy);
```

A `str` is a sequence of bytes. `size()` and indexing count bytes, so
non-ASCII text takes more than one position per character (`"żó".size()` is 4).
Strings are **values**: assigning, passing or storing one copies it.

Escapes: `\n` `\r` `\t` `\"` `\\` `\e` (ESC) `\0`. There is no escape for the
apostrophe, so `'\''` is an error; write `(39 as u8) as char`.

## Vectors

```raptor
let v = [3, 1, 2];
v.push(4);
v[0] = 10;

let more = [5, 6];
v.ext(&more);

println(v.size() as str);
println(vector_stringify(v));

let grid = [[1, 2], [3, 4]];
grid[1][0] += 100;
println(grid[1][0] as str);
```

Every vector has three built-in methods: `push(value)`, `size()` and
`ext(&other)` (append all of `other`). There is no `pop`. More methods for
`str[]`, `i64[]` and `bool[]` live in `stdlib/vector.rp`.

Method calls and indexing start from a **name**. `v.size()` and
`v[0].field` work; `"ab".size()`, `[1, 2][0]` and `(v)[0]` are syntax errors.

## Control flow

Conditions must be `bool`. The braces around a single statement are optional.

```raptor
let x = 5;

if (x > 3) {
    println("big");
} else if (x > 1) {
    println("medium");
} else {
    println("small");
}

while (x > 0) x -= 1;

for (let i = 0; i < 10; i += 1) {
    if (i == 2) {
        continue;
    }
    if (i == 4) {
        break;
    }
    println(i as str);
}
```

In `for`, the initialiser and the step are optional; the condition is not.
The initialiser must be a `let`.

### `switch`

`switch` evaluates **every** case whose condition is true, in order, until a
`break`. The listed expressions may be given names with `:` for use in the
cases.

```raptor
switch (5: a, 7 + 1: b) {
    (a < 10) -> {
        println("a is small");
    }
    (b == 8) -> {
        println("b is eight");
        break;
    }
    (true) -> {
        println("not reached");
    }
}
```

`break` leaves the `switch`. `continue` applies to the surrounding loop.

## Functions

```raptor
fn add(i64 a, i64 b): i64 {
    return a + b;
}

fn bump(&i64 counter): void {
    counter += 1;
}

let total = add(2, 3);
bump(&total);
println(total as str);
```

- Parameters are written `type name`; the return type follows `:`.
- A `&` parameter is passed by reference, and the call site must write `&` too.
- There is no overloading and there are no default arguments, closures or
  function values.
- A non-`void` function must `return` on every path. The checker does **not**
  verify this yet (see [limitations.md](limitations.md)).

## Structs

```raptor
struct Point {
    i64 x,
    i64 y
};

let x = 1;
let p = Point { x, y: 2 };
p.y += 10;
println(p.x as str + "," + p.y as str);
```

- Members are separated by commas, with **no trailing comma**.
- The declaration ends with `;`.
- A literal must set every field. `{ x }` is short for `{ x: x }`.

## Enums and pattern matching

A variant can carry at most one payload. Use a struct to carry more.

```raptor
struct Rect {
    f64 w,
    f64 h
};

enum Shape {
    Circle(f64),
    Rectangle(Rect),
    Empty
};

let shape = Shape::Rectangle(Rect { w: 2.0, h: 3.0 });

match (shape) {
    Shape::Circle(r) {
        println("circle " + r as str);
    },
    Shape::Rectangle(rect) {
        println("area " + (rect.w * rect.h) as str);
    },
    Shape::Empty {
        println("empty");
    }
}
```

`match` must cover every variant, or end with a `rest` arm:

```raptor
enum Light { Red, Yellow, Green };

let light = Light::Yellow;

match (light) {
    Light::Red {
        println("stop");
    },
    rest {
        println("go carefully");
    }
}
```

Arms are separated by commas, with no trailing comma.

### `matches`

`if` and `while` can test a single variant, optionally binding its payload:

```raptor
enum Next {
    Value(i64),
    Done
};

let n = Next::Value(3);

if (n not matches Next::Done) {
    println("not done");
}

while (n matches Next::Value(v)) {
    println(v as str);
    if (v == 1) {
        n = Next::Done;
    } else {
        n = Next::Value(v - 1);
    }
}
```

`not matches` cannot bind a payload.

A binding of a struct or vector payload refers to the same object as the enum,
so changes through it are visible later.

## `match` and `if` as values: `lift`

A `match` or `if` can produce a value. Each branch hands it out with
`lift <expression>;`.

```raptor
enum Shape {
    Square(i64),
    Empty
};

let shape = Shape::Square(4);

let area = match (shape) {
    Shape::Square(side) {
        lift side * side;
    },
    Shape::Empty {
        lift 0;
    }
};

let label = if (area > 10) lift "large"; else if (area > 0) lift "small"; else lift "none";

println(label + " " + area as str);
```

Rules:

- It is allowed in exactly two places: the value of a `let`, and the right side
  of a plain `=` assignment. It cannot be used after `return`, as an argument,
  inside a larger expression, or with `+=`.
- An `if` expression needs an `else`.
- Every branch must end by leaving it: `lift`, `return`, `break` or `continue`.
- All `lift`s of one expression must have the same type, which cannot be
  `void`. At least one branch has to `lift`.
- The `;` after the closing brace is optional. When the branches are single
  statements, the `;` belongs to the last `lift`.

A branch may run statements before lifting, or leave the surrounding loop or
function instead:

```raptor
fn first_even_square(i64[] values): i64 {
    for (let i = 0; i < values.size(); i += 1) {
        let n = if (values[i] % 2 == 0) {
            println("found one");
            lift values[i];
        } else {
            continue;
        }
        return n * n;
    }
    return -1;
}

println(first_even_square([1, 3, 4]) as str);
```

## Methods and `extend`

Methods can be written inside a `struct` or `enum`, after its members. A method
whose first parameter is `self` is an instance method; without `self` it is a
static method, called on the type name.

```raptor
struct Counter {
    i64 n

    fn new(): Counter {
        return Counter { n: 0 };
    }

    fn increment(self): void {
        self.n += 1;
    }

    fn value(self): i64 {
        return self.n;
    }
};

let c = Counter.new();
c.increment();
println(c.value() as str);
```

`extend` adds methods to an existing type, including `str`, `char`, numbers,
`bool` and vector types:

```raptor
extend i64 {
    fn squared(self): i64 {
        return self * self;
    }
};

extend str[] {
    fn shout(self): void {
        for (let i = 0; i < self.size(); i += 1) {
            println(self[i] + "!");
        }
    }
};

let n = 7;
println(n.squared() as str);

let words = ["go", "now"];
words.shout();
```

- A type cannot have two methods with the same name, wherever they are declared.
- `self` of a struct, enum or vector refers to the caller's object. `self` of a
  number, `bool`, `char` or `str` cannot change the caller's variable.
- Static methods on built-in types (`i64`, `str[]`, ...) can be declared but
  **cannot currently be called**, because `i64.zero()` does not parse.

## Interfaces

An interface is a list of method signatures that a struct or enum promises to
provide. Signatures name parameter types only and are written one after another,
without `;` between them.

```raptor
interface Shape {
    fn area(self): i64
    fn describe(self, &str): str
    fn unit(): i64
};

struct Square implements Shape {
    i64 side

    fn area(self): i64 {
        return self.side * self.side;
    }

    fn describe(self, &str prefix): str {
        return prefix + self.area() as str;
    }

    fn unit(): i64 {
        return 1;
    }
};

let s = Square { side: 3 };
let prefix = "area=";
println(s.describe(&prefix));
println(Square.unit() as str);
```

The checker verifies names, static versus instance, parameter types, `&` and
return types. Interfaces are a **compile-time contract only**: an interface is
not a type, so there are no interface-typed variables, generics or dynamic
dispatch.

Naming an interface after `derives` works the same as `implements`. If both
keywords appear, `derives` comes first:
`struct S derives Debug implements Shape { ... };`.

The built-in derives `Debug`, `Json` and `Clone` generate methods for you; see
[macros.md](macros.md).

## Value and reference semantics

| Kind                | `let b = a;`      | Passed without `&`                         |
| ------------------- | ----------------- | ------------------------------------------ |
| numbers, bool, char | copy              | copy                                       |
| `str`               | copy              | copy                                       |
| struct              | **same object**   | shallow copy (nested objects stay shared)  |
| vector              | **same object**   | shallow copy (nested objects stay shared)  |
| enum                | same object       | same object                                |

```raptor
struct Bag {
    i64 size,
    i64[] items
};

fn change(Bag bag): void {
    bag.size = 100;
    bag.items.push(1);
}

let items: i64[] = [];
let a = Bag { size: 1, items };

change(a);
println(a.size as str);
println(a.items.size() as str);

let b = a;
b.size = 42;
println(a.size as str);
```

This prints `1`, `1`, `42`: the function got its own `Bag`, but shared the
vector inside it.

### What `&` does

- **Number, `bool`, `char` variable:** the function can assign to it and the
  caller sees the new value.
- **`str`, struct or vector:** the function gets the caller's object without a
  copy. Mutations (`p.x = 1`, `v.push(2)`, `s[0] = 'Z'`) are visible to the
  caller. **Reassigning** the parameter (`s = "new";`) is not.
- **A number reached through a field or index** (`&p.x`, `&v[0]`): the function
  gets a temporary; writes are lost.

## Modules

```text
import "geometry/shapes.rp";
```

Paths are relative to the importing file. Everything in the imported file
becomes part of one program with a single namespace. Details are in
[modules.md](modules.md).

## Calling C

`extern fn` declares a function provided by libc or by a library passed with
`--link`. `as` gives it a different name on the Raptor side.

```raptor
extern fn abs(i32 x): i32;
extern fn puts(str s): i32 as c_puts;

println(abs(-3 as i32) as str);
c_puts("printed by libc");
```

```bash
./bootstrap/raptor --run --link path/to/libfoo.a program.rp
```

- A `str` argument is passed as `char*`. A returned `char*` is copied into a
  new `str`.
- Integers, `f64` and `bool` map to the LLVM types of the same width.
- A struct is passed as a pointer to Raptor's own layout, in which every field
  occupies 8 bytes. It does **not** match a general C struct.
- C structs by value, callbacks and variadic functions are not supported.

## Runtime errors

| Condition                       | Behaviour                                                |
| ------------------------------- | -------------------------------------------------------- |
| Vector or string index outside  | Prints an error with the source location, exits with `1` |
| Integer overflow                | Controlled by `--overflow ignore\|warn\|error`           |
| Integer division by zero        | **Not checked**; the result is undefined                 |

There are no exceptions. Report recoverable failures with an enum such as
`Ok(...)` / `Err(...)` and `match` on it. To end the program with a status code,
declare `extern fn exit(i32 code): void;`.
