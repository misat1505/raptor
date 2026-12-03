# Parser

A hand-written recursive-descent parser that builds an AST from the token
stream. The accepted syntax is in [grammar.md](grammar.md).

Source: `src/frontend/parser/`.

## Layout

| Path                                   | Contents                                      |
| -------------------------------------- | --------------------------------------------- |
| `parser-mod.rp`                        | Imports every parser file                     |
| `core.rp`                              | `Parser` struct, token consumption, errors    |
| `program.rp`                           | Top-level loop and statement dispatch         |
| `ast.rp`                               | AST types                                     |
| `parser-results.rp`                    | `Option...` / `Result...` enums               |
| `statements/`                          | One file per statement, including `lift`      |
| `expressions/`                         | One file per precedence level or literal form |
| `functions/`, `structs/`, `enums/`     | Declarations                                  |
| `extend/`, `interfaces/`               | `extend` blocks and interfaces                |
| `misc/`                                | Types, identifiers, `derives`, `implements`   |

Each file adds its methods with `extend Parser { ... }`.

## Entry point

```text
Parser.new(&lexer): ResultParser
parser.parse():     ResultProgram
```

## Conventions

Raptor has no generics, so every result shape has its own enum. A production
returns a `Result` around an `Option`:

- `Ok(None)`: this production does not start here; try the next one.
- `Ok(Some(node))`: parsed.
- `Err(ParserError)`: it started here and is malformed.

Parsing **stops at the first error**; there is no recovery.

## Output

```text
struct Program {
    StatementNode[]                 statements,
    FunctionDeclarationNode[]       functions,
    ExternFunctionDeclarationNode[] extern_functions,
    DeclaredTypeNode[]              declared_types,   # structs and enums
    ExtendBlock[]                   extend_blocks,
    InterfaceDeclarationNode[]      interfaces
}
```

Nodes are `<Name>Node { value, span }` wrappers. Types the parser cannot resolve
yet are `Type::Unresolved(name)`.

## Desugaring

The parser already rewrites some forms, so later stages never see them:

| Source                        | AST                                                   |
| ----------------------------- | ----------------------------------------------------- |
| `x += e`                      | assignment of `x + e` to `x`                          |
| `if (x matches E::V(b)) A`    | `match` with one arm and a `rest` arm                 |
| `if (x not matches E::V) A`   | the same, with the blocks swapped                     |
| `while (x matches E::V(b)) A` | loop around a `match` whose `rest` arm breaks         |
| `while (x not matches E::V) A`| the same, with the blocks swapped                     |
| `Point { x }`                 | `Point { x: x }`                                      |
| a block of one statement      | a block                                               |

A `match` or `if` used as a value becomes `Expression::Lifting(statement)`, and
each `lift e;` inside it is `Statement::Lift(e)`. Whether a `lift` is legal is
decided by the [semantic checker](semantic-checker.md#lift).

## Checks made while parsing

- Duplicate top-level function, `extern` or type names in a file.
- Duplicate struct members.
- Duplicate method names within one `struct`, `enum`, `extend` or `interface`.

Duplicates across files are caught by the [import resolver](modules.md).

## Skeleton mode

`set_skip_bodies(true)` makes the parser replace function and method bodies with
empty blocks, using the lexer's `skip_braced()`. The LSP backend uses it for
imported files, where only declarations are needed.
