# Raptor

Raptor is a **statically typed, compiled, self-hosted** programming language.
The compiler is written in Raptor and produces native executables through
**LLVM 18**.

It has structs, enums with payloads, exhaustive pattern matching, `match` / `if`
as values, methods, `extend` blocks, interfaces, derive macros, growable vectors,
automatic reference counting, C interop and TCP sockets.

## A taste

```raptor
interface Area {
    fn area(self): f64
};

struct Rect implements Area {
    f64 w,
    f64 h

    fn area(self): f64 {
        return self.w * self.h;
    }
};

enum Shape {
    Rectangle(Rect),
    Circle(f64)
};

let shapes = [Shape::Rectangle(Rect { w: 2.0, h: 3.0 }), Shape::Circle(1.0)];

for (let i = 0; i < shapes.size(); i += 1) {
    let area = match (shapes[i]) {
        Shape::Rectangle(rect) {
            lift rect.area();
        },
        Shape::Circle(r) {
            lift 3.14159 * r * r;
        }
    };
    println("area: " + area as str);
}
```

## Quick start

You need x86-64 Linux (WSL is fine) and the LLVM 18 tools `llc-18`, `clang-18`
and, for optimised builds, `opt-18`.

```bash
bash ./bootstrap/bootstrap.sh          # builds ./bootstrap/raptor

echo 'println("Hello, Raptor");' > hello.rp
./bootstrap/raptor --run hello.rp
```

Top-level statements are the program's entry point. A `main` function is not
called automatically.

```bash
./bootstrap/raptor examples/primes.rp                 # build ./build/primes
./bootstrap/raptor --run -O3 examples/primes.rp       # build, optimise, run
./bootstrap/raptor -o ./build/p --overflow error examples/primes.rp
```

All options are listed in [docs/compiler.md](docs/compiler.md#command-line).

## Documentation

**Using the language**

| Document                                       | Contents                              |
| ---------------------------------------------- | ------------------------------------- |
| [Language guide](docs/language.md)             | Everything about writing Raptor       |
| [Standard library](docs/standard-library.md)   | Built-in functions and `stdlib/`      |
| [Modules](docs/modules.md)                     | `import`                              |
| [Derive macros](docs/macros.md)                | `Debug`, `Json`, `Clone`              |
| [Known limitations](docs/limitations.md)       | Current bugs and gaps                 |

**Compiler internals**

| Document                                       | Contents                              |
| ---------------------------------------------- | ------------------------------------- |
| [Compiler and backend](docs/compiler.md)       | Pipeline, options, code generation    |
| [Grammar](docs/grammar.md)                     | EBNF                                  |
| [Lexer](docs/lexer.md)                         | Tokens and positions                  |
| [Parser](docs/parser.md)                       | AST and desugaring                    |
| [Semantic checker](docs/semantic-checker.md)   | What is verified                      |
| [Memory management](docs/memory-management.md) | ARC and object layouts                |
| [Development](docs/development.md)             | Rebuilding, testing, CI               |

![](./docs/diagram/compiler_pipeline.png)

## Repository layout

```text
bootstrap/       Checked-in compiler IR and bootstrap.sh
src/             The compiler, in Raptor
  raptor.rp        Driver and command line
  frontend/        Lexer, parser, AST
  import-resolver/
  macro-expander/
  semantic-checker/
  std-functions/   Signatures of built-in functions
  name-mangler/
  backend/llvm/
  common/          Spans, positions, errors
stdlib/          String and vector libraries
examples/        Sample programs
tests/           End-to-end tests and the runner
tools/lsp/       Language server
tools/rapwash/   Source formatter
plugins/vscode/  VS Code extension
scripts/         Rebuild, test and stability scripts
docs/            Documentation
```

## Examples

| Path                                                       | Shows                           |
| ---------------------------------------------------------- | ------------------------------- |
| [`examples/methods.rp`](examples/methods.rp)               | Methods and derives             |
| [`examples/maze-solver.rp`](examples/maze-solver.rp)       | Vectors and algorithms          |
| [`examples/projects/xml-to-json`](examples/projects/xml-to-json) | A multi-file program      |
| [`examples/tcp-server.rp`](examples/tcp-server.rp)         | A small HTTP server             |
| [`examples/raylib.rp`](examples/raylib.rp)                 | C interop (needs Raylib)        |
| [`examples/snake-multiplayer`](examples/snake-multiplayer/docs.md) | Networking and graphics (needs Raylib) |

## Runtime dependencies

The compiler and the programs it builds link only against **libc**, plus whatever
you add with `--link`. LLVM and Clang are needed to build programs, not to run
them.

## License

Apache License 2.0, see [LICENSE](LICENSE).
