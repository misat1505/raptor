# raptor-lsp

Language Server Protocol host for Raptor.

## Architecture

```text
Editor ──LSP──► raptor-lsp (Rust, tower-lsp)
                    │
                    │  subprocess + JSON on stdout
                    ▼
              lsp-backend (Raptor, tools/lsp/backend)
                    │
                    └── lex → parse → import → macro → semantic
                        → { ok, diagnostics, definitions, hovers }
```

- **`raptor-lsp`**: speaks LSP; owns document buffers; publishes diagnostics; answers hover / definition / completion.
- **`lsp-backend`**: self-hosted analysis binary; **libc-only** at runtime, same as other Raptor programs.

There is **no FFI** into the compiler: communication is a subprocess and one JSON object per analysis.

## Build the LSP host

```bash
cd tools/lsp
cargo build --release
# → target/release/raptor-lsp
```

## Build the backend

Using the bootstrapped compiler:

```bash
./bootstrap/raptor tools/lsp/backend/lsp-backend.rp -o ./build/lsp-backend
```

### Backend command line

```text
lsp-backend [OPTIONS] <FILE>
```

| Option                    | Meaning                                                      |
| ------------------------- | ------------------------------------------------------------ |
| `-o`, `--out <FILE>`      | Also write the JSON to a file                                |
| `--no-stdout`             | Do not print the JSON (requires `--out`)                     |
| `--as <PATH>`             | Analyse `FILE` as if it were at `PATH`                       |
| `--overlay <PATH> <FILE>` | Use `FILE` as the content of `PATH` (unsaved buffers)        |
| `--focus <PATH>`          | Hovers and definitions for this file only                    |
| `--unsafe`                | Skip the semantic checker                                    |

Exit status 0 means a JSON payload was produced.

## Configuration

```bash
export RAPTOR_LSP_BACKEND=/absolute/path/to/build/lsp-backend
```

If unset, `raptor-lsp` tries `lsp-backend` on `PATH`, then `./build/lsp-backend`.

### VS Code

Extension settings (`plugins/vscode`):

```json
{
  "raptor.serverPath": "/path/to/tools/lsp/target/release/raptor-lsp",
  "raptor.useWsl": true
}
```

Set `RAPTOR_LSP_BACKEND` in the environment inherited by the server process.

## JSON payload (backend → host)

The payload is compact because it can reach several megabytes. File names are
stored once in `files`; hovers and definitions are flat arrays that refer to
them by index.

```json
{
  "ok": true,
  "diagnostics": [
    {
      "severity": "error",
      "message": "…",
      "phase": "semantic",
      "span": {
        "file": "…",
        "start_line": 1,
        "start_column": 1,
        "end_line": 1,
        "end_column": 5,
        "start_offset": 0,
        "end_offset": 4
      }
    }
  ],
  "definitions": [[0, 1, 20, 1, 21, 19, 20, 0, 1, 5, 1, 6, 4, 5]],
  "hovers": [[0, 1, 5, 1, 6, 4, 5, "```raptor\ni64 x\n```"]],
  "files": ["main.rp"]
}
```

A span in the arrays is seven numbers: file index, start line, start column, end
line, end column, start offset, end offset.

| Array         | Entry                              |
| ------------- | ---------------------------------- |
| `hovers`      | span, then the Markdown contents   |
| `definitions` | span of the use, span of the target |

## Capabilities

| LSP feature | Source |
| ----------- | ------ |
| Diagnostics | backend `diagnostics` |
| Hover | backend `hovers` |
| Go to definition | backend `definitions` |
| Completion | local (keywords, std names, identifiers in buffer) |
