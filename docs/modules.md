# Modules and imports

Source: `src/import-resolver/import-resolver.rp`.

```text
import "relative/path.rp";
```

## Rules

- `import` is a top-level statement.
- The path is resolved relative to **the file that contains the import**.
  Absolute paths also work. There is no search path for the standard library.
- All reachable files are merged into **one program with one namespace**. There
  are no qualified names, visibility modifiers or aliases.
- A file imported more than once (for example a diamond) is loaded once.
- Import cycles, including a file importing itself, are an error that prints the
  chain.

## What is merged

Functions, `extern` functions, structs, enums, interfaces, `extend` blocks and
top-level statements.

Declaring the same function, type or interface name in two files is an error:

```text
error: Redeclaration of 'area' across imported modules.
```

Top-level statements of imported files **do run**. A library file should contain
only declarations unless you want it to execute code.

Because the namespace is shared, a file can use a name declared in a file it does
not import itself, as long as both are reachable from the entry point. Importing
what you use is still the better habit, and the language server relies on it.

## `extend` merging

After all files are loaded, `extend` blocks for structs and enums are merged into
the type's declaration, so a type may be extended before it is declared or from
another file. Blocks for built-in types are kept separately. In both cases a
method name may be declared only once per type. Extending an unknown type is an
error.

## Language server support

The resolver also accepts:

- **overlays**: source text to use instead of a file on disk, for unsaved editor
  buffers;
- **skeleton mode**: skip function bodies in every file except one.
