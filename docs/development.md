# Working on the compiler

Run every command from the repository root.

## Requirements

- x86-64 Linux (WSL works)
- LLVM 18: `llc-18`, `clang-18`, `opt-18`
- Python 3 for the tests; Valgrind for memory checks

## Bootstrap

```bash
bash ./bootstrap/bootstrap.sh     # builds ./bootstrap/raptor from raptor.ll
```

## Changing the compiler

The compiler compiles itself, so `bootstrap/raptor.ll` must be updated together
with `src/`.

```bash
# 1. edit src/
bash ./scripts/rebuild-compiler.sh          # two rebuilds; updates bootstrap/
bash ./scripts/run-tests.sh
bash ./scripts/compiler-stability-check.sh  # IR must be a fixpoint
# 2. commit src/ and bootstrap/raptor.ll together
```

`compiler-stability-check.sh` recompiles `src/raptor.rp` with `-O3` and fails if
the IR differs from `bootstrap/raptor.ll`.

A new language feature cannot be used inside `src/` until the checked-in
compiler understands it: first add support and rebuild, then start using it.

If a change breaks the compiler, restore `bootstrap/raptor.ll` from Git and
bootstrap again.

## Tests

```bash
bash ./scripts/run-tests.sh
```

which runs:

```bash
python3 ./tests/test_runner.py run --compiler ./bootstrap/raptor \
  --memory arc --xfail ./tests/xfail.txt --progress
```

Useful options:

| Option          | Meaning                              |
| --------------- | ------------------------------------ |
| `-k '*lift/*'`  | Only cases whose path matches        |
| `--memory leak` | Test the leak mode                   |
| `--no-valgrind` | Faster run                           |
| `-j N`          | Parallel jobs                        |
| `-v`            | List passing cases too               |

### Adding a case

A case is `tests/cases/<area>/<group>/<name>.rp` with a `<name>.expect` next to
it:

```text
flags: --overflow error
exit: 1
stderr-contains: "integer addition overflow"
--- stdout ---
expected output
```

The header of `tests/test_runner.py` documents every key. Use `in-place: yes` for
cases with relative imports. `tests/xfail.txt` lists known failures.

## CI

`.github/workflows/raptor.yaml` runs on pull requests to `master` and `dev`:
bootstrap, tests, then the stability check.

## Tools

| Tool            | Build                                                               | Docs                                       |
| --------------- | ------------------------------------------------------------------- | ------------------------------------------ |
| Language server | `cargo build --release` in `tools/lsp`, plus the backend            | [tools/lsp](../tools/lsp/README.md)        |
| Formatter       | `./bootstrap/raptor tools/rapwash/rapwash.rp -o ./build/rapwash`    | [tools/rapwash](../tools/rapwash/README.md) |
| VS Code plugin  | `npm install && npm run build` in `plugins/vscode`                  |                                            |

## Pipeline diagram

See [diagram/README.md](diagram/README.md).
