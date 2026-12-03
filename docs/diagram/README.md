# Pipeline diagram

Sources of the compiler pipeline picture used in the
[project README](../../README.md) and in [compiler.md](../compiler.md).

![Raptor compiler pipeline](compiler_pipeline.png)

## Files

| File                    | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| `generate_diagram.py`   | Describes the diagram with Graphviz          |
| `compiler_pipeline.png` | Generated image, checked into the repository |
| `icons/`                | Icons placed inside the nodes                |
| `pyproject.toml`, `uv.lock`, `.python-version` | Python environment for [uv](https://docs.astral.sh/uv/) |

## Regenerating

You need:

- Python 3.13 and `uv`
- Graphviz installed on the system (the `dot` command), for example
  `sudo apt install graphviz`

Run the script **from this directory**, because icon paths are relative:

```bash
cd docs/diagram
uv run python generate_diagram.py
```

This overwrites `compiler_pipeline.png`. Commit the new image together with the
script change. A different Graphviz or font version can change the image size by
a few pixels even if the script did not change.

The script imports the `graphviz` Python package, which `uv` installs as a
dependency of `diagrams`, the one package listed in `pyproject.toml`.

## Editing

- **Add a stage:** put an icon in `icons/<name>.png`, create the node with
  `icon_node(graph, "<id>", "<name>", "<label>", "<fill>", "<border>")` and
  connect it with `graph.edge(...)`.
- **Import resolver:** the dashed box is the `cluster_import` subgraph. The inner
  box stands for lexing and parsing each imported file.
- **Layout:** top to bottom with right-angled edges; the spacing is set in the
  `graph.attr(...)` call at the top of the script.

When the compiler pipeline changes, update this diagram and the table in
[compiler.md](../compiler.md#pipeline).