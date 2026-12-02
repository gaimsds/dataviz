# The server

This folder holds your Week 12 model server. Copy three files into it:

| File | From | Note |
|---|---|---|
| `server.py` | your completed `server_skeleton.py` from Week 12 | rename it to `server.py` |
| `train_model.py` | Week 12 | unchanged |
| `requirements.txt` | Week 12 | unchanged; it pins scikit-learn |

Do not copy `model.joblib`. The host builds it by running `train_model.py`.

## Run it on your laptop

```bash
pip install -r requirements.txt
python train_model.py
uvicorn server:app --port 8000
```

Then open <http://127.0.0.1:8000/docs>.

## Run it on Render

Render reads the server's settings from `render.yaml`, one folder up, at the top
of the repository:

```yaml
services:
  - type: web
    name: my-model-server
    runtime: python
    plan: free
    rootDir: server
    buildCommand: pip install -r requirements.txt && python train_model.py
    startCommand: uvicorn server:app --host 0.0.0.0 --port $PORT
    healthCheckPath: /health
    envVars:
      - key: PYTHON_VERSION
        value: 3.12.11
```

Change `name`, and set `PYTHON_VERSION` to the Python you developed with
(`python --version`), written in full. Without it Render uses its newest
Python, which the pinned packages may not support.

Two parts of the start command matter:

- `--host 0.0.0.0` lets the server accept requests from outside its own machine.
  The default, `127.0.0.1`, accepts only requests that start on that machine.
- `--port $PORT` uses the port the host assigns. The host decides it, so the
  number cannot be written into the command.

Then:

1. Push the repository to GitHub. It can be private.
2. Sign in at `render.com` with your GitHub account, and give Render access to
   the repository when it asks.
3. Choose **New**, then **Blueprint**, and pick the repository.
4. Type a Blueprint Name. Leave the branch as `main` and the path as
   `render.yaml`. The page should list one web service to create.
5. Click **Deploy Blueprint**. Render installs the packages, runs
   `train_model.py`, and starts the server. This takes a few minutes.
6. When the status shows **Live**, open
   `https://your-server-name.onrender.com/health`.

If the build fails, read the last lines of the log. The usual causes are a
package missing from `requirements.txt` and a `PYTHON_VERSION` that does not
match the one you developed with.

A free service sleeps after 15 minutes without requests. In our test the first
request after that took 42 seconds. The client in `../client` waits for it.

Without a `render.yaml`, you can choose **New**, then **Web Service**, and type
the same values into the form: Root Directory, Build Command, Start Command,
Instance Type, and the `PYTHON_VERSION` environment variable.
