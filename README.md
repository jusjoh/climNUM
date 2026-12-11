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
- **VS Code uses the wrong Python:** check the kernel name in the top-right corner
  of the notebook and select the `.pixi` environment again.
