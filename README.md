# climNUM

The Python environment is managed with [pixi](https://pixi.sh).

## 1. Install pixi

**Linux / macOS**

```bash
curl -fsSL https://pixi.sh/install.sh | sh
```

**Windows (PowerShell)**

```powershell
powershell -ExecutionPolicy ByPass -c "irm -useb https://pixi.sh/install.ps1 | iex"
```

Then **restart your terminal** and check that it works:

```bash
pixi --version
```

If the command is not found, add `~/.pixi/bin` to your `PATH`. On Linux and macOS
the installer usually does this for you.

## 2. Set up the environment

Clone the repository and install the environment from inside it:

```bash
git clone git@github.com:jusjoh/climNUM.git
cd climNUM
pixi install
```

This creates the environment in the `.pixi/` folder inside the project. Pixi
installs the exact package versions listed in `pixi.lock` (Python, NumPy,
SciPy, Matplotlib, ipykernel and so on), so everyone gets the same setup.
You do not need to activate anything by hand.

### Strip notebook outputs on commit

Notebook outputs, execution counts and kernel metadata are removed automatically
when you commit, using [nbstripout](https://github.com/kynan/nbstripout). Your
local notebooks keep their outputs; only the committed version is cleaned.

The nbstripout package is part of the pixi environment, and the rule is already
in `.gitattributes`. What is missing in a fresh clone is the git filter itself:
git stores it in your local `.git/config`, which is not shared. **Run this once
after cloning** (after `pixi install`). Despite the name, `--install` does not
install a package, it only registers the filter with git:

```bash
pixi run nbstripout --install
git config filter.nbstripout.extrakeys "metadata.kernelspec metadata.language_info"
```

Without this step git silently commits notebooks **with** their outputs.

Notes:

- `git status` may list a notebook as modified even though only its outputs
  changed. `git add` it and the commit stays clean.
- Exported HTML files are not affected and keep their outputs.

## 3. Use the environment

### In VS Code (recommended)

1. Install the **Python** and **Jupyter** extensions.
2. Open the `climNUM` folder in VS Code.
3. Open a notebook, click **Select Kernel** (top right) and choose
   **Python Environments… → climnum** (the interpreter in `.pixi/envs/default`).

If the environment does not appear in the list, run **Python: Select Interpreter**
from the command palette and enter the path
`.pixi/envs/default/bin/python` (on Windows: `.pixi\envs\default\python.exe`).

### In the terminal

```bash
pixi shell                     # open a shell with the environment activated
pixi run python script.py      # or run a single command in the environment
```

### In Jupyter Lab

Jupyter Lab is not part of the environment. To use it, add it once and then start it:

```bash
pixi add jupyterlab
pixi run jupyter lab
```

## 4. Add packages

```bash
pixi add <package>             # e.g. pixi add xarray
```

This updates `pixi.toml` and `pixi.lock`. Commit both files so the others get
the same environment. After pulling changes to either file, run `pixi install`
again.

## Troubleshooting

- **A package is missing after `git pull`:** run `pixi install`.
- **The environment is broken:** delete the `.pixi/` folder and run `pixi install`.
- **Committing a notebook fails with an nbstripout or python error:** the filter
  uses the Python in `.pixi/`. Run `pixi install`, then `pixi run nbstripout --install` again.
- **Notebooks are committed with outputs:** the filter is not set up in this clone;
  see [Strip notebook outputs on commit](#strip-notebook-outputs-on-commit).
- **VS Code uses the wrong Python:** check the kernel name in the top-right corner
  of the notebook and select the `.pixi` environment again.
