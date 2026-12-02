# Final Project Checklist (DATS 6401)

Due December 15. Option 1 (required): the project runs locally from a fresh
clone. Option 2 (optional): it is also deployed. Check each line against the
repository and the running app, not from memory.

## Repository
- [ ] The client and the server are in separate folders, each with a `requirements.txt` that pins versions
- [ ] All data the app reads is in the repository, or a script in the repository fetches it
- [ ] No file is over 100 MB
- [ ] `train_model.py` rebuilds the model; `model.joblib` is not committed
- [ ] No keys, passwords or tokens anywhere in the repository or its history
- [ ] The README has six sections: what it does, where it runs, what is in the repository, how to run it locally, limits, AI use
- [ ] The README commands work in a fresh clone, typed exactly as written

## Server
- [ ] The server starts from the README commands and `/health` answers
- [ ] `/predict` rejects a bad request with a 422 and a useful message
- [ ] The model loads once at startup, not on every request

## Client
- [ ] The server address comes from `API_URL` (environment variable or Streamlit secrets), with a local fallback
- [ ] With the server off, the app shows a message and no traceback
- [ ] Files and slow results are cached; nothing slow runs on every widget change

## Honesty and accessibility
- [ ] Axes start where a reader would expect, or the chart says where they start
- [ ] Any default filter, smoothing or classification is stated on the page
- [ ] The app shows how sure the model is, and says so in words when the answer is close
- [ ] The model's limits are stated on the page the user sees
- [ ] No meaning is carried by color alone; every control and axis has a label

## Option 2 only (optional): deployed
- [ ] `render.yaml` is at the top of the repository
- [ ] `/health` answers at the public address
- [ ] The start command uses `--host 0.0.0.0` and `--port $PORT`
- [ ] `PYTHON_VERSION` in `render.yaml` is the version you developed with
- [ ] `API_URL` is set in the Streamlit app's Secrets
- [ ] The first request waits for a sleeping server and tells the user why
- [ ] The model is small enough for a free host (512 MB of memory, a tenth of a CPU); a large model stays on Option 1
- [ ] The app link opens in a private browser window

## Submission
- [ ] The repository link opens in a private browser window
- [ ] The slides (about 10) cover how well the model works, where it fails, and its limits
- [ ] The video shows the app in use and no code
