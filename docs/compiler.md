# Compiler driver and backend

The compiler is written in Raptor (`src/`, entry point `src/raptor.rp`) and is
bootstrapped from the LLVM IR checked in at `bootstrap/raptor.ll`.

![](./diagram/compiler_pipeline.png)

## Pipeline

| Stage            | Source                    | Document                                 |
| ---------------- | ------------------------- | ---------------------------------------- |
| Lexer            | `src/frontend/lexer/`     | [lexer.md](lexer.md)                     |
| Parser           | `src/frontend/parser/`    | [parser.md](parser.md)                   |
| Import resolver  | `src/import-resolver/`    | [modules.md](modules.md)                 |
| Macro expander   | `src/macro-expander/`     | [macros.md](macros.md)                   |
| Semantic checker | `src/semantic-checker/`   | [semantic-checker.md](semantic-checker.md) |
| Name mangler     | `src/name-mangler/`       | below                                    |
| LLVM IR codegen  | `src/backend/llvm/`       | below                                    |
| `opt`, `llc`, `clang` | host tools           |                                          |

## Command line

```text
raptor [OPTIONS] <FILE>
```

| Option                         | Meaning                                                  |
| ------------------------------ | -------------------------------------------------------- |
| `-h`, `--help`                 | Help                                                     |
| `-v`, `--verbose`              | Time of each phase and the commands being run            |
| `--run`                        | Run the program after building; its exit code is returned |
| `-o <FILE>`                    | Executable path (default `build/<name>`)                 |
| `--link <ARG>`                 | Extra argument for the linker; repeatable (`--link -lm`) |
| `--static`                     | Link with `-static`                                      |
| `-O0` `-O1` `-O2` `-O3`        | Optimisation level; without it `opt` is not run          |
| `--overflow ignore\|warn\|error` | Integer overflow policy, default `ignore`              |
| `--memory arc\|leak`           | Memory management, default `arc`                         |
| `--memory=<MODE>`              | Same as `--memory <MODE>`                                |
| `--arc`, `--leak`              | Shortcuts for the above                                  |
| `--unsafe`                     | Skip the semantic checker (currently broken)             |
| `--dump`                       | Compiler debugging: write the AST to `./src/ast.rp`      |

## Tools and output

The driver runs exactly these names, which must be on `PATH`:

```text
llc-18      always
clang-18    always (as the linker, with -no-pie)
opt-18      only with -O0 … -O3
```

(`bootstrap/bootstrap.sh` also accepts unversioned `llc` and `clang`; the
compiler itself does not.)

Output goes to `build/` **under the current directory**:

```text
build/<name>.ll       final IR
build/<name>.raw.ll   unoptimised IR, with an -O option
build/<name>.o
build/<name>          executable
```

The generated IR targets `x86_64-unknown-linux-gnu`.

## Name mangler

Code generation knows only free functions, so after checking, the mangler turns
every method into one:

| Source                  | Becomes                                         |
| ----------------------- | ----------------------------------------------- |
| `p.area()` on `Point`   | `Point__area__mangled(&p)`                      |
| `Point.new()`           | `Point__new__mangled()`                         |
| methods on `i64[]`      | `i64_vector__<method>__mangled`                 |
| `v.push/size/ext`       | `vector_push` / `vector_size` / `vector_extend` |
| `s.size()`              | `str_len`                                       |

## Backend layout

| File                              | Role                                             |
| --------------------------------- | ------------------------------------------------ |
| `llvm-mod.rp`, `compiler.rp`      | Module assembly and `main`                       |
| `compiler-core.rp`                | Codegen state, locals, strings, diagnostics      |
| `expressions.rp`                  | Expressions, casts, built-in functions, calls    |
| `statements.rp`                   | Statements, `match`, `lift`                      |
| `functions.rp`                    | Function definitions and `extern` declarations   |
| `types-ir.rp`                     | Raptor type to LLVM type                         |
| `ir-builder.rp`                   | Textual IR buffer and runtime functions          |
| `arc.rp`                          | Drop and copy functions                          |
| `libc-decls.rp`                   | libc `declare` lines and overflow intrinsics     |

IR is emitted as text; the compiler does not link against the LLVM libraries.

## Module shape

- libc declarations, the runtime helpers (`rt_*`), user `extern`s;
- one LLVM function per Raptor function, using its own name (`main` becomes
  `raptor_main`);
- `@main`, containing the program's top-level statements;
- per-type `drop.*` and `copy.*` functions.

## Type lowering

| Raptor                     | LLVM     |
| -------------------------- | -------- |
| `bool`                     | `i1`     |
| `i8`/`u8` … `i64`/`u64`    | `i8` … `i64` |
| `f64`                      | `double` |
| `char`                     | `i32`    |
| `str`, vectors, structs, enums | `ptr` |

Heap layouts are in [memory-management.md](memory-management.md).

## Notes on lowering

- **Locals** are `alloca`s emitted in the function's entry section, so a loop does
  not grow the stack.
- **`&` on a number** passes the address of the variable. Other types are already
  pointers.
- **`&&` / `||`** branch and join with a `phi`.
- **`match`** loads the tag and compares it arm by arm.
- **`lift`** stores into a result slot, releases what the branch owns and jumps to
  the end of the expression.
- **Index operations** are bounds-checked; the error text, including the source
  line, is embedded in the executable.

## Overflow checks

With `warn` or `error`, addition, subtraction, multiplication, negation and
narrowing integer casts are checked. `warn` prints and continues with the wrapped
value; `error` prints and exits with status 1. Division and remainder are never
checked.

## LLVM version

Version 18.

## External libraries

```bash
./bootstrap/raptor --link path/to/libraylib.a --link -lX11 --link -lm examples/snake.rp
```

See [Calling C](language.md#calling-c). Raylib is not part of this repository.

By default the compiler and the programs it builds need only libc. `--link` adds
whatever you name.
