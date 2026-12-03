# Known limitations

Behaviour of the current compiler that is likely to surprise. The entries under
"Likely bugs" were reproduced while writing these docs.

## Likely bugs

| Problem | Example | What happens |
| ------- | ------- | ------------ |
| `--unsafe` does not produce a program | `println("x");` | `llc` rejects the IR: `use of undefined value` |
| Missing `return` is accepted | `fn f(bool b): i64 { if (b) { return 1; } }` | `f(false)` returns `0` |
| Division by zero is unchecked | `let z = 0; println((1 / z) as str);` | Prints an arbitrary number, even with `--overflow error` |
| Redefining a built-in is half-applied | `fn println(str s): void {}` | The checker uses your function, the backend still calls the built-in |
| A function named like a runtime or libc symbol | `fn malloc(i64 x): i64 { ... }` | `llc` fails with `invalid redefinition` |
| `extend i64[] { fn push(...) }` is ignored | `v.push(2)` | The built-in `push` is called |
| Static methods on built-in types cannot be called | `i64.zero()` | Syntax error; affects `fill`, `range`, `range_step` |
| `Debug` and `Json` do not escape strings | a field holding `a"b` | Invalid JSON |

## Language gaps

- No generics, closures, function values or dynamic dispatch.
- No modules or namespaces: all files share one.
- No `pop` or element removal in place on vectors.
- No bitwise operators; no hexadecimal literals.
- Enum variants carry at most one value.
- Methods and indexing cannot follow a literal or a parenthesised expression.
- Top-level variables are invisible inside functions.
- No `\'` escape.
- The standard library has no search path.

## Platform

- Output targets x86-64 Linux only.
- The tools must be installed under the names `llc-18`, `clang-18` and `opt-18`.
- `extern` cannot pass C structs by value.
- Networking is IPv4 TCP with no name resolution beyond `localhost`, and no error
  details.
- Reference cycles leak.

## Editor tooling

- Completion in `raptor-lsp` uses fixed lists that lag behind the language:
  `lift`, `extend`, `interface`, `implements`, `matches` and `not` are not
  offered.
- The `for` and `vec` snippets in `plugins/vscode/snippets/rp.json` still use the
  old declaration syntax (`i64 i = 0`), which no longer parses. Write `let i = 0`.
