# Bootstrap

This directory holds the **seed** that builds the self-hosted compiler without an
existing Raptor binary.

| File           | Purpose                                                    |
| -------------- | ---------------------------------------------------------- |
| `raptor.ll`    | LLVM IR of the compiler (`src/raptor.rp` and its imports)  |
| `bootstrap.sh` | Turns the IR into `bootstrap/raptor` with `llc` and `clang` |

## Requirements

- x86-64 Linux with libc development files
- To bootstrap: `llc` and `clang`, version 18 (`llc-18` / `clang-18` or
  unversioned; set `LLVM_VERSION` to choose another suffix)
- To compile programs afterwards: the compiler calls `llc-18`, `clang-18` and
  `opt-18` by those names

## Building

```bash
bash ./bootstrap/bootstrap.sh
./bootstrap/raptor --help
```

The script also accepts other paths: `bootstrap.sh [input.ll] [output]`.

The result is a native executable that needs only libc to run.

## Updating the seed

After changing anything under `src/`, from the repository root:

```bash
bash ./scripts/rebuild-compiler.sh
bash ./scripts/compiler-stability-check.sh
```

The first script compiles the new sources with the current compiler, then
compiles them again with the result, and copies the IR and binary here. The
second checks the **fixpoint**: recompiling the compiler must reproduce
`raptor.ll` exactly. CI runs this check.

The full workflow is in [docs/development.md](../docs/development.md).
