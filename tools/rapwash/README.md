# rapwash

Source formatter for `.rp` files. It parses a file, lays the AST out again,
keeps the comments and **overwrites the file**.

## Build

From the repository root:

```bash
./bootstrap/raptor tools/rapwash/rapwash.rp -o ./build/rapwash
```

## Usage

```text
rapwash [options] <file|directory>
```

A directory is formatted recursively.

| Option                        | Default |
| ----------------------------- | ------- |
| `--max-line-size <n>`         | 100     |
| `--indent-width <n>`          | 4       |
| `--max-comment-length <n>`    | 500     |
| `--max-identifier-length <n>` | 100     |
| `-h`, `--help`                |         |

A file that does not parse is reported and left unchanged.

## Layout

| File             | Role                                             |
| ---------------- | ------------------------------------------------ |
| `rapwash.rp`     | Command line and file handling                   |
| `doc-builder.rp` | AST and comments to a layout document            |
| `doc.rp`         | Layout document and the line-breaking printer    |
