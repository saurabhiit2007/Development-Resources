# Using UV: A Practical Guide

`uv` is a fast, modern Python project and package manager built by [Astral](https://astral.sh). It replaces a combination of tools — `pip`, `venv`, `pip-tools`, and sometimes `pyenv` — with a single, cohesive workflow.

This guide covers everything you need to get started: installing `uv`, setting up a project, managing dependencies, and running your code.

---

## Quick Reference

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Start a project
mkdir myproject && cd myproject
uv init

# Add dependencies
uv add requests
uv add --dev pytest ruff

# Lock, sync, and run
uv lock
uv sync
uv run python main.py

# Build and publish
uv build
uv publish
```

---

## Step-by-Step Guide

### 1. Install uv

Choose one of the following installation methods:

```bash
# Official installer (macOS / Linux) — recommended
curl -LsSf https://astral.sh/uv/install.sh | sh

# Using pipx (good if you already use pipx)
pipx install uv

# Homebrew (macOS)
brew install uv
```

You can also install via `pip`, WinGet, Scoop, or directly from [GitHub Releases](https://github.com/astral-sh/uv/releases).

---

### 2. Initialize a Project

Create a new directory and run `uv init`. This generates a minimal project scaffold — a `pyproject.toml`, `.python-version`, `main.py`, and `.gitignore`:

```bash
mkdir myproject
cd myproject
uv init
```

From this point on, `uv` will automatically create a `.venv` and `uv.lock` the first time you run a command that requires an environment (like `uv add`, `uv sync`, or `uv run`).

---

### 3. Set Up the Virtual Environment

You can let `uv` create the environment automatically, or do it explicitly:

```bash
uv venv                  # creates .venv in the project root
uv venv --python 3.11    # request a specific Python version (uv installs it if missing)
```

`uv` manages Python installations itself — you don't need `pyenv` or a separate Python manager. To install a version manually:

```bash
uv python install 3.12
```

To activate the virtual environment traditionally (optional — `uv run` handles this automatically):

```bash
# macOS / Linux
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

---

### 4. Verify Your Python and pip Paths

After creating the environment, confirm that `python` and `pip` point to the virtual environment:

```bash
which python
which pip
```

Both should resolve to paths inside `.venv`. If `pip` is missing, you can install it:

```bash
python -m ensurepip --upgrade
python -m pip install --upgrade pip
```

---

### 5. Manage Dependencies

Use `uv add` to add a dependency — it updates `pyproject.toml`, updates the lockfile, and installs the package, all in one step:

```bash
# Add a runtime dependency
uv add requests

# Add development dependencies (tests, linting, etc.)
uv add --dev pytest ruff

# Remove a dependency
uv remove requests
```

If you prefer to edit `pyproject.toml` by hand, run `uv lock` then `uv sync` to pick up your changes.

---

### 6. The pyproject.toml File

`uv init` generates a starter `pyproject.toml`. Here's a minimal example you can use as a reference:

```toml
[project]
name = "myproject"
version = "0.0.1"
description = "Example project using uv"
readme = "README.md"
requires-python = ">=3.11"

[project.dependencies]
requests = ">=2.32"

[project.optional-dependencies]
dev = ["pytest", "ruff"]
```

**Notes:**
- `project.dependencies` lists your runtime packages.
- `project.optional-dependencies` is the standard way to define groups like `dev`. You can also use `uv add --dev` or `uv add --group <name>` to manage these from the CLI.

---

### 7. Lock and Sync

`uv.lock` captures the full, exact transitive dependency resolution. This ensures everyone working on the project — or your CI environment — gets identical packages.

```bash
uv lock    # resolves all dependencies and writes uv.lock
uv sync    # installs exactly what's in uv.lock into .venv
```

Commit both `pyproject.toml` and `uv.lock` to version control so the environment is fully reproducible.

---

### 8. Run Your Code

Use `uv run` to execute commands inside the project environment. It automatically ensures the environment is in sync with your lockfile before running:

```bash
uv run python main.py
uv run pytest
```

Alternatively, activate the virtual environment and run commands directly:

```bash
source .venv/bin/activate
python main.py
```

---

### 9. Build and Publish

When you're ready to distribute your package:

```bash
uv build      # creates distribution archives (sdist + wheel) in dist/
uv publish    # uploads to PyPI (requires credentials or token configuration)
```

---

## Typical Development Workflow

Here's how a typical session looks from start to finish:

```bash
uv init                          # initialize the project (once)
uv venv                          # create virtual environment (optional — happens automatically)
uv add requests                  # add a runtime dependency
uv add --dev pytest ruff         # add development dependencies
uv lock                          # resolve and lock versions
uv sync                          # install everything into .venv
uv run pytest                    # run tests
uv run python main.py            # run your app
```

---

## Tips and Gotchas

**`uv add` vs `uv pip install`:** Use `uv add` for project dependencies — it updates `pyproject.toml` and the lockfile. Use `uv pip install` only for one-off, ad hoc installs that you don't want tracked in your project config.

**Sharing your project:** Anyone who clones your repo can reproduce your exact environment by running `uv sync`. Make sure `pyproject.toml` and `uv.lock` are both committed.

**Python version management:** `uv` can automatically download and manage Python versions. Set the version either with `uv venv --python <version>` or via the `requires-python` field in `pyproject.toml`. This keeps your whole team on the same interpreter without needing a separate tool.
