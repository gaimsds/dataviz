# Week 14 — Block 2 Demo Guide (~35 min): run, deploy, then review

The demo uses the Week 13 system: the iris model server from Week 12 and a
Streamlit client. The files are in `deploy_demo/`. Part 0 is Option 1, which
every project has to pass. Parts 1 and 2 are Option 2, which is optional for
students.

## Before class

1. Put `deploy_demo/` in a GitHub repository of its own, with the three Week 12
   files copied into `server/` as `server/README.md` describes. `render.yaml`
   stays at the top of the repository.
2. Deploy both pieces once, so that accounts, permissions and build times are
   known: on Render choose New, then Blueprint, and pick the repository. Then
   delete the Streamlit app, so that step can be done live. Keep the Render
   service.
3. Ten minutes before class, open the server's `/health` address. A free
   Render service sleeps after 15 minutes without requests, so it will be
   asleep again by Part 2. That is intended.

## Part 0 (~8 min): run it from a fresh clone

1. Clone the repository into a new, empty folder. Open its README.
2. Type only what the README says: install, `python train_model.py`, start the
   server in one terminal, start the client in another.
3. Stop the server with Ctrl+C and reload the client. It shows one sentence and
   no traceback. Start the server again.
4. Say that this is the requirement, and that it is how the projects are graded.

## Part 1 (~7 min): the server on Render

1. Show the repository: two folders, two `requirements.txt` files, no
   `model.joblib`.
2. Open `render.yaml` and read it aloud: the root directory `server`, the build
   command that runs `train_model.py`, the start command, the free plan, and
   `PYTHON_VERSION`. Then show New, then Blueprint, in the Render dashboard, and
   the screen that lists the one web service the file creates. Do not deploy
   again; open the service that is already live.
3. Point at `--host 0.0.0.0` and `--port $PORT`. Ask what happens with the
   Week 12 command unchanged. (The server starts and answers nobody.)
4. Open `https://<server>.onrender.com/health`, then `/docs`. Make one
   `/predict` call from `/docs`.

## Part 2 (~7 min): the client on Community Cloud

1. At `share.streamlit.io`, choose Create app. Pick the repository, set the
   main file path to `client/app.py`. The first build takes a few minutes;
   open Manage app to show the build log while it runs.
2. Deploy **without** setting `API_URL`. The app comes up and reports that the
   server is not answering, with the address `http://127.0.0.1:8000` in the
   caption. Ask the class why.
3. Open App settings, then Secrets, and add
   `API_URL = "https://<server>.onrender.com"`. Save. The app restarts.
4. The server has been idle since Part 1 or longer. Watch the spinner while it
   wakes. Say how long it took.
5. Set the sliders to 6.0, 2.7, 5.0, 1.7. The app says the answer is close:
   virginica 53%, versicolor 47%.
6. In the Render dashboard, suspend the service. Reload the client. It shows
   one sentence and no traceback. Resume the service.

## Part 3 (~13 min): review the deployed app

Walk the four critique lenses aloud, on the public app.

1. **Honesty.** The bar axis runs from 0 to 100%. The heading says "it is
   close" when it is. The caption states what the model was trained on.
2. **Clarity.** After ten seconds, what is the app for?
3. **The system.** `/health` answers, the client waits for a sleeping server,
   and a stopped server produces a message.
4. **Accessibility.** One bar color, values written as text, every control
   labeled.

Then run `deployment_checklist.md` against the repository, line by line. Leave
one box failing on purpose so the class finds it. A good one: the README has no
AI use section yet.

Close by opening the README and reading its six section headings. That is the
shape of the README the final project needs.

## Hand out

`deployment_checklist.md` and `critique_sheet.md`. Block 3 runs from
`workshop_runsheet.md`.
