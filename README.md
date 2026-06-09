# uv Cheatsheet

## Core Project Workflow

The four commands you'll use 90% of the time:

```bash
uv init my-project        # create a new project (pyproject.toml + uv.lock)
uv add requests pandas    # add dependencies (updates pyproject.toml + lockfile)
uv remove pandas          # remove a dependency
uv sync                   # install deps from lockfile (uv run does this automatically)
uv run main.py            # run within the project's environment
```

### npm → uv Translation

| npm                 | uv                |
| ------------------- | ----------------- |
| `package.json`      | `pyproject.toml`  |
| `package-lock.json` | `uv.lock`         |
| `node_modules/`     | `.venv/`          |
| `npm init`          | `uv init`         |
| `npm install`       | `uv sync`         |
| `npm install axios` | `uv add requests` |
| `npm run dev`       | `uv run main.py`  |
| `npx`               | `uvx`             |

---

## Running a Standalone Script (No Project Needed)

For single-file scripts that don't need a full project setup. Dependencies are declared inline in the file itself:

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["requests", "rich"]
# ///

import requests
from rich import print

print(requests.get("https://httpbin.org/ip").json())
```

```bash
uv run my_script.py    # auto-installs deps and runs it and uses special python version if specified
```

Manage script deps without editing by hand:

```bash
uv add --script my_script.py pandas      # add a dep to the script
uv remove --script my_script.py pandas   # remove it
```

You can also pass dependencies directly in the CLI without defining them anywhere:

```bash
uv run --with pandas --with requests main.py
```

Deps are installed for that single run only — nothing is written to any file. Note that `--with` flags must come before the script name.

> **Note:** If a script with inline metadata lives inside a project (has a `pyproject.toml`), the script metadata is ignored — uv treats it as a project file using the project's Python version and deps. To force standalone mode, use `uv run --script my_script.py`.

---

## Python Version Management

Each project pins its own Python version in `pyproject.toml`. uv downloads the right version automatically on `uv sync` or `uv run` — no manual setup needed.

```bash
uv python install 3.12              # pre-download a version (optional, for caching)
uv python install 3.11 3.12 3.13    # grab multiple
uv python list                      # see what's available

uv run --python 3.11 test.py        # run with a specific version
```

You don't need to pre-install anything. If a project needs Python 3.12 and you don't have it, uv fetches it on the fly.

## When to Use What

| Situation                            | Command                          |
| ------------------------------------ | -------------------------------- |
| Building an app or library           | `uv init` → `uv add` → `uv run`  |
| Quick one-file script with deps      | Inline deps + `uv run script.py` |
| Running a CLI tool once              | `uvx tool-name`                  |
| Someone clones your repo             | `uv sync` → `uv run`             |
| Testing across Python versions       | `uv run --python 3.x test.py`    |
| Legacy project with requirements.txt | `uv pip install -r ...`          |
