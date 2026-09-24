# ml-casebook

My machine learning projects in one place, from linear regression and classification to training LLMs. Each project has its write-up and code in its own folder.

## Projects

| Project | Type | Folder | Status |
|---|---|---|---|
| House price prediction | Linear regression | `01-house-prices/` | In progress |
| Spam classifier | Classification | `02-spam-classifier/` | Not started |

## Folder layout

Each project folder holds:
- `README.md` with the problem, approach, and results
- The code for the project


### Environment Setup

To remove outputs before each commit, so your git history shows only code changes.
```bash
pip install nbstripout && nbstripout --install
```

## Environment Setup: MLflow Experiment Tracking

MLflow has two roles.
The **server** stores runs and serves the web UI.
The **client** is the `import mlflow` code inside training scripts and notebooks.
The two roles live in different environments.

| Role   | Machine           | Environment          | Package            |
|--------|-------------------|----------------------|--------------------|
| Server | vaayuputra        | uv tool              | `mlflow` (full)    |
| Client | Mac or vaayuputra | each training venv   | `mlflow-skinny`    |

```
Mac                                         vaayuputra
training venv (mlflow-skinny)  --SSH tunnel-->  uv tool (mlflow server)
http://localhost:5000                           127.0.0.1:5000
                                                ~/mlflow/mlflow.db
                                                ~/mlflow/mlartifacts/
```

Version at setup time: **3.16.0** (September 2026).

---

### Part 1: Server — `mlflow` installed as a uv tool

**What a uv tool is**

A uv tool is an isolated environment for one command-line program.
uv puts that program's command on the PATH.
No venv activation is needed to run it.

**Why the server is a uv tool**

- The server needs the full `mlflow` package. Only the full package has the server, the web UI, and the SQL backend store.
- The server brings its own dependencies (web server and database libraries). In a uv tool, these never mix with training libraries.
- Upgrading PyTorch, Transformers, or any training library cannot break the server.
- Upgrading the server cannot break any training venv.
- The server outlives every case. It does not belong to any one project.

**Install (on vaayuputra, one time)**

```bash
uv tool install mlflow==3.16.0
uv tool update-shell          # adds ~/.local/bin to PATH; restart the shell after
```

**Start the server**

Start it with no venv active.
Check first: `which mlflow` must print `~/.local/bin/mlflow`.
If a venv is active, `mlflow` points to that venv's copy instead.

```bash
mkdir -p ~/mlflow && cd ~/mlflow
mlflow server --host 127.0.0.1 --port 5000 \
  --backend-store-uri sqlite:///mlflow.db \
  --artifacts-destination ./mlartifacts
```

- `--host 127.0.0.1`: the server accepts connections only from vaayuputra itself. The server has no login, so the SSH tunnel is the only way in.
- `mlflow.db`: stores experiments, runs, params, and metrics.
- `mlartifacts/`: stores logged files (weights, plots).

---

### Part 2: Client — `mlflow-skinny` in each training venv

**What mlflow-skinny is**

`mlflow-skinny` is the client part of MLflow.
It has no server, no web UI, no SQL backend store, and no data-science dependencies.
It still logs params, metrics, and artifacts to a remote server.

**Why mlflow-skinny in each training venv**

- Training code only needs the client. The client only sends data to the server.
- A venv only sees its own packages. So every venv that runs `import mlflow` needs its own client.
- `mlflow-skinny` keeps each venv small. Fewer dependencies mean fewer conflicts with numpy and PyTorch.

**Install (inside each training venv)**

The install command depends on the venv type.

- A **uv project** has a `pyproject.toml` file. `uv add` records the package in `pyproject.toml` and `uv.lock`, then installs it.
- A **plain venv** has no `pyproject.toml`. `uv add` fails there with `No pyproject.toml found`. Use `uv pip install` instead. It installs the package but records it nowhere.

```bash
# uv project: run inside the project folder
uv add mlflow-skinny==3.16.0

# plain venv: activate the venv first
uv pip install mlflow-skinny==3.16.0
```

Check the venv before installing:

```bash
uv pip list | grep -i mlflow
```

If full `mlflow` is already there, do not install `mlflow-skinny` (see Rule 2).

**Use in code**

```python
import mlflow
mlflow.set_tracking_uri("http://localhost:5000")
mlflow.set_experiment("001-house-price-linreg")
```

**Exception: the main vaayuputra venv**

The main vaayuputra venv (`aienv`) is a plain venv.
It already has the full `mlflow` package.
It acts only as a client, because no server is ever started from it.
Keep it. Do not install `mlflow-skinny` into it (see Rule 2).

---

### Part 3: Connect from the Mac

```bash
ssh -L 5000:localhost:5000 muni@vaayuputra     # keep this terminal open
open http://localhost:5000                      # opens the web UI
```

The tunnel makes port 5000 on vaayuputra appear as port 5000 on the Mac.
So the same tracking URI, `http://localhost:5000`, works on both machines.

---

### Rules

**Rule 1: Same version everywhere.**
The server and every client use the same MLflow version.
MLflow publishes no official client/server compatibility table.
Version mismatches have broken API calls.

**Rule 2: Install only one MLflow package yourself per venv.**
Install either `mlflow` or `mlflow-skinny`, never both.
Full `mlflow` already installs `mlflow-skinny` and `mlflow-tracing` as dependencies.
It pins them to its own version.
So a venv with full `mlflow` lists all three in `uv pip list`. This is normal.
Installing `mlflow-skinny` separately can put a different version on top.
All three packages share one Python module, `mlflow`.
A version mix leaves that module built from two versions' files.

**Rule 3: Installed is not running.**
Installing `mlflow` starts nothing.
The server runs only after the `mlflow server` command.

---

### Upgrade Procedure

1. Server: `uv tool install mlflow==<new-version>`
2. Each training venv:
   - uv project: `uv add mlflow-skinny==<new-version>`
   - plain venv: `uv pip install mlflow-skinny==<new-version>`
3. Main vaayuputra venv (`aienv`): `uv pip install mlflow==<new-version>`
4. Update the version at the top of this file.
