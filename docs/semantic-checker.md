# Semantic checker

Validates the merged, expanded AST before code generation. It also records the
hover and definition data used by the language server.

## Layout

```text
src/semantic-checker/
  semantic-checker.rp                    main pass
  semantic-checker-intrinsic-methods.rp  push / ext / size
  stack/stack.rp                         frames, scopes, loop depth
  type-alu/type-alu.rp                   operator and cast typing
  focus-filter.rp                        limits LSP output to one file
  semantic-helpers.rp
src/std-functions/                       signatures of built-in functions
```

## Order of checks

1. Top-level statements.
2. Function bodies, each in a new frame.
3. Interface declarations.
4. For each struct and enum: member types, method bodies, interface conformance.
5. Method bodies of `extend` blocks on built-in types.

A new frame means a function or method sees its parameters and locals only, not
top-level variables.

The checker **collects all errors** instead of stopping at the first one. The
driver prints them, then a summary, and exits with status 1 if there is at least
one error. Warnings alone do not stop the build.

```text
error: Cannot assign 'str' to variable 'foo' which was previously declared as 'i64'.
  --> example.rp:2:1

   2 | foo = "hello";
     | ^^^^^^^^^^^^^

Static analysis finished with 1 errors, 0 warnings.
```

## What is checked

**Names**

- Undeclared variables, unknown functions, types, fields, variants and methods.
- Redeclaration in the same scope.
- Unused variables and parameters (warning).

**Types**

- Declarations against annotations, assignments against the variable's type.
- Operators and casts (tables in the [language guide](language.md#casts)).
- `if`, `while`, `for` and `switch` conditions are `bool`.
- Vector literals are homogeneous; indexes are `i64`.
- Struct literals set each field exactly once, with the right types.
- Enum literals have a payload exactly when the variant declares one.

**Calls**

- Argument count, types and passing mode: `&` is required for reference
  parameters and rejected for value parameters.
- Static methods are called on the type, instance methods on a value.
- `push`, `ext` and `size` on vectors and `size` on strings.

**Control flow**

- `return` is inside a function and matches its return type.
- `break` is inside a loop or `switch`; `continue` is inside a loop.
- `match` needs an enum and must be exhaustive unless it has `rest`.

**Interfaces**

- The interface exists and is listed only once per type.
- Every method is present with the same static/instance kind, parameter types,
  passing modes and return type.
- Two implemented interfaces may not declare the same method name.

## `lift`

Each `match` or `if` used as a value pushes a "lift frame". The checker requires:

- `lift` only inside such an expression;
- every branch to end by `lift`, `return`, `break` or `continue` (nested `if` and
  `match` count when all their branches do);
- an `else` on an `if` expression;
- at least one `lift`, all of one non-`void` type.

The type of the expression is the lifted type.

## What is not checked

- That every path of a non-`void` function returns a value.
- Division by zero or index bounds (indexes are checked at run time).
- That a built-in function name is not redefined.

See [limitations.md](limitations.md).

## Language server data

While checking, it records:

```text
hovers:      { span, contents }          # Markdown with a raptor code block
definitions: { use span, definition span }
```

With a focus file set, they are produced only for that file, and bodies of
functions elsewhere are not checked. `tools/lsp/backend/lsp-backend.rp` writes
them as JSON together with the diagnostics.

## Disabling the checker

The driver accepts `--unsafe`. It is **currently broken**: code generation
relies on information the checker fills in, and the build fails inside `llc`.
