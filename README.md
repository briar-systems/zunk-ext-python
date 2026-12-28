# zunk-ext-python

Python for [zunk](https://github.com/briar-systems/zunk), through `pyright-langserver`.

With it, zunk's `lsp` tools work in `.py`, `.pyi`: the model can look up the errors of a file without a build, and find definitions, uses and symbols without reading whole files.

## Installation

Install it with `npm install -g pyright`. Then:

```sh
zunk install https://github.com/briar-systems/zunk-ext-python
```

zunk shows the permissions and asks. The extension may read the project and run `pyright-langserver`, and nothing else.

## What the server runs

zunk asks before the server starts in a project for the first time, since a language server can run code of the project. This one:

> Runs the Python interpreter to learn where packages are, which is the one in .venv or venv when the project has it. No other code of the project runs.

## Projects

The server works on the folder that has one of `pyrightconfig.json`, `pyproject.toml`, `setup.py`, `requirements.txt`, or on the whole workspace when there is none.

zunk offers `pyright` as a value for `check.command`. It never runs unless you choose it.

## Notes

Packages are looked up in the virtual environment in `.venv` or `venv`, or else with the `python` that is found first. Name any other environment in `pyrightconfig.json`, with `venvPath` and `venv`. Restart zunk after you make one.

## Settings

| Setting | Default | Description |
|---|---|---|
| `python.server` | `"pyright-langserver"` | The language server's program |

`[setting.lsp.servers.python]` in zunk.toml changes the rest, such as `timeout`.

## Test

With `example/language-check` from the zunk repository installed, this tries the extension with the real server:

```sh
zunk -C test/project language-check
```

## License

MIT
