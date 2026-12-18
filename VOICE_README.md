# Talk to your Mac: try voice computer control

## What it is

- You talk to Cowork in a voice call.
- Cowork can operate your Mac for you: open apps, click, type. A small native helper does the clicking.
- Each step is picked by a fast decisions model that you choose in Settings (Jev by default).

It is in beta and runs only on macOS.

## What you need

- A Mac with Apple silicon, on macOS 13 or newer.
- Xcode Command Line Tools, for `swift`. Install them with `xcode-select --install`, then check with `swift --version`.
- Node 20 or newer, with npm. CI builds with Node 22.
- [uv](https://docs.astral.sh/uv/getting-started/installation/). It downloads the Python the server needs.
- git.
- A MindsHub account. A run from source signs in to MindsHub's **staging** environment, so use an account that works there.

## 1. Get the code

Clone this repo with its submodules:

```bash
git clone --recurse-submodules https://github.com/mindsdb/mindshub.git
cd mindshub
```

Put every submodule on `staging` and pull. This is one command:

```bash
git submodule foreach 'git fetch -q origin && if git rev-parse -q --verify origin/staging >/dev/null; then git checkout -q staging && git pull -q --ff-only origin staging; else echo "  (no staging branch: left as is)"; fi'
```

`backend/data-vault` has no `staging` branch, so it stays where it is. Voice doesn't need it.

Run the same command again whenever you want the latest `staging`.

## 2. Build the Mac helper

The helper is a Swift program in `frontend/native/computer-helper`. `npm run dev` does **not** build it, so build it yourself:

```bash
cd frontend
npm install
swift build -c release --package-path native/computer-helper --product CoworkComputerHelper
```

The first build takes about a minute.

How the app finds it: at start, a run from source looks for `CoworkComputerHelper` in these places, in this order:

1. `native/computer-helper/.build/release/`
2. `native/computer-helper/.build/debug/`
3. `build/computer-helper/` (the packaging step's copy)

The app looks only once, when it starts. If the helper isn't there, Settings has no "Computer control" section at all. If you rebuild the helper, restart the app.

## 3. Prepare the server

`npm run dev` runs the server from source: it runs `uv run cowork-server` inside the folder that `COWORK_SERVER_DIR` names. Here that is `backend/core_api`.

**The gotcha.** `uv run` first syncs the server's `.venv` to its lock file, `uv.lock`. The lock names a published anton from PyPI (`anton-agent`), and that anton doesn't have the computer tool yet. `backend/core_api/pyproject.toml` has no `[tool.uv.sources]` entry that points at the local anton. So every plain `uv run` quietly swaps your local anton back for the published one. Then the "Talk to your Mac" switch is greyed out and says "Update Cowork".

**The fix.** Install the local anton (`backend/core_agent`) into the server's `.venv` as an editable package. Then tell uv not to sync, with `UV_NO_SYNC=1`.

From `frontend/`:

```bash
cd ../backend/core_api
uv sync
uv pip install -e ../core_agent
UV_NO_SYNC=1 uv run python -c "import anton.core.computer; print('computer tool: ok')"
```

The last line should print `computer tool: ok`.

Because the install is editable, a `git pull` in `backend/core_agent` takes effect on the next start. Run the three commands again when:

- anything ran `uv sync` in `backend/core_api` (for example `make setup` or `make dev` in this repo), or
- anything ran `uv run` there without `UV_NO_SYNC=1`, or
- anton's dependencies changed.

You can drop this step once the server's lock names an anton release that has the computer tool.

## 4. Launch from source

From `backend/core_api`:

```bash
cd ../../frontend
export COWORK_SERVER_DIR="$(cd ../backend/core_api && pwd)"
export UV_NO_SYNC=1
npm run dev
```

- `COWORK_SERVER_DIR` is needed. Without it, the app looks for a `cowork-server` folder next to `frontend/`, which doesn't exist in this repo. It then runs an installed `cowork-server`, if you have one, instead of your source.
- `UV_NO_SYNC=1` passes through to the server's `uv run`, so it keeps your local anton (step 3).
- `npm run dev` starts three things: the TypeScript build, the Vite dev server (port 5173), and Electron. The Electron window opens after a few seconds.

### Optional environment variables

Set them on the same line as `npm run dev`, or `export` them first.

| Variable | What it does |
|---|---|
| `COWORK_DEV_HOME=/absolute/path` | Keeps this run's data in its own folder. The default is `~/.cowork-dev`. The path must be absolute. |
| `VITE_RENDERER_PORT=5174` | Moves the Vite dev server off 5173, for when another dev app uses 5173. The window and the server's allowed origins follow it. |
| `VITE_RENDERER_URL=http://localhost:5174` | Loads the window from this URL instead. Rarely needed. Keep its port the same as `VITE_RENDERER_PORT`, or the server refuses the window's requests (CORS). |
| `COWORK_SERVER_PORT=26867` | Moves the server off its default port, 26866. Vite's `/api` proxy reads it too, so set it for the whole `npm run dev`. |
| `COWORK_COMPUTER_DRY_RUN=1` | Practice mode. It stops before any click on a button, link or menu item that deletes, buys or pays, or sends, posts or calls, and says so. |
| `COWORK_VOICE_RECORD_DIR=/absolute/path` | Step recorder. Each step the voice loop takes is appended to `steps.jsonl` in this folder, for the evals. Works only in a run from source. |

Example, with another app on 5173 and a practice run:

```bash
COWORK_DEV_HOME="$HOME/.cowork-voice-test" \
VITE_RENDERER_PORT=5174 \
COWORK_SERVER_PORT=26867 \
COWORK_COMPUTER_DRY_RUN=1 \
npm run dev
```

(This assumes you already exported `COWORK_SERVER_DIR` and `UV_NO_SYNC` as above.)

## 5. First run

1. **Sign in** with your MindsHub account (staging, see "What you need").
2. Open **Settings › Agent**. Scroll to **Computer control**.
3. Turn on **Talk to your Mac**.
4. **Grant permissions.** Under the switch, each permission has an "Open System Settings" button. Allow:
   - **Accessibility**: to read the app in front, and to click and type in it.
   - **Screen Recording**: to see your screen. macOS may ask you to quit and reopen the app afterwards.
   - **Microphone**: to hear you.

   In a run from source, macOS lists the app as **Electron**. Allow that entry. (If you don't see it, look for the terminal app you started `npm run dev` from.)
5. Check that **Stop controls (Esc twice)** says **Ready**. It needs Accessibility (or Input Monitoring). Until it is ready, Cowork doesn't act.
6. **Pick the decisions model.** In **Settings › Agent**, in the **Model Router** card, click **Show more** under the coding model. **Decision model** is there.
   - **Jev** is the default.
   - **Liquid** shows up only if MindsHub lists it for your account.
   - The picker is greyed if you aren't allowed to change it.
7. **Check "Ask before".** Under the Talk to your Mac switch:
   - **Deleting something**: on.
   - **Buying or paying**: off.
   - **Sending, posting or calling**: off.

   These are saved on this Mac right away. When one is on, Cowork asks once, on screen and out loud, before that kind of click. You have 20 seconds to answer. No answer is a no.
8. **Pick a voice** (optional). In **Settings › Agent › Voice**, **Voice agent** must be on. **Voice** is **Marin** by default. Picking one plays a short line in it.

Voice needs MindsHub as your model provider, and it is off under zero data retention. Without voice you can still type requests in the widget.

## 6. Using it

### Start talking

Any of these starts (or joins) the same voice call:

- **Hold ⌃Space** (Control + Space) anywhere, say what you want, and let go. Tap it twice quickly for hands-free: the microphone stays open.
- **Click the floating orb** in the corner of the screen. That also toggles hands-free. Right-click it for more. Drag it to move it.
- **The menu bar item** "Talk to your Mac": Start listening, Type a request, Stop, Show or hide the widget, Settings, Turn off.
- **The Voice mode button** in the app.

If ⌃Space switches your keyboard language instead, macOS already uses it. Pick another **Talk shortcut** in Settings › Agent › Computer control.

### Things to try

- "Open Notes and make a new note that says buy milk."
- "Open System Settings and turn on dark mode."
- "Open Finder and go to Downloads."
- "Open Calendar and go to next week."
- "What's on my screen?"
- "Open Cowork" or "Show me what you did" brings the Cowork window back.

You can change your mind while it works: "actually, make it oat milk". The change takes effect at its next step.

### What the widget shows

- A status: Listening, Thinking, Acting, Speaking, Waiting for you, Need your help, Done, Didn't work, Stuck, Stopped.
- What it is doing right now, for example "Opening Zoom", "Clicking New Meeting", "Typing the title", "Looking at your screen".
- The orb flies to what it is about to touch.
- A long answer is said in short and shown whole in the answer card.
- A confirm pill before a risky click (see "Ask before"): a countdown, **Cancel** and **Do it**.

### How to stop it

- Say **"stop"** (or "stop listening", or "that's all"). The call hangs up at once, and the task stops with it.
- To stop only the task and keep talking, say **"stop the task"**.
- Press **Esc twice**. That stops everything: the task, a waiting question and the call.
- **Take over**: use the mouse or keyboard yourself, and it stops.

### "What's on my screen?"

Ask it. It answers from the app in front (never from field values). When the answer needs the window itself, it takes one picture of that window, with password fields blacked out. The widget says "Looking at your screen".

### When it gets stuck

It doesn't keep clicking at random. It climbs a ladder:

1. It checks the plan with Anton. The widget says "Planning with Anton".
2. Still stuck: it shows Anton the window. The widget says "Asking Anton".
3. Still stuck: it asks you, and says where it is stuck. The widget says "Need your help". Answer out loud, and it goes on.

## 7. Troubleshooting

| What you see | What to do |
|---|---|
| The "Talk to your Mac" switch is greyed out and says "Update Cowork". | The server is running an anton without the computer tool. Do step 3 again, and start the app with `UV_NO_SYNC=1`. |
| There is no "Computer control" section in Settings. | The helper wasn't built when the app started. Build it (step 2) and restart the app. |
| "The computer helper stopped." | Turn the switch off and on. If it keeps happening, rebuild the helper (step 2). |
| Vite says port 5173 is in use. | Set `VITE_RENDERER_PORT` to a free port (for example 5174). |
| "Port 26866 is held by …" | Stop that process, or set `COWORK_SERVER_PORT` to a free port. |
| The window is blank, or requests fail with CORS errors in DevTools. | The window's URL and the server's allowed origins disagree. Unset `VITE_RENDERER_URL`, or give it the same port as `VITE_RENDERER_PORT`. |
| The backend never starts. | Run `UV_NO_SYNC=1 uv run cowork-server` in `backend/core_api` to see the error. Check that `COWORK_SERVER_DIR` is an absolute path to `backend/core_api`. Check that `uv` is installed. |
| A second dev Cowork just focuses the first one and quits. | Only one dev Cowork runs at a time. Quit the other one first. |
| A permission says "Not allowed" after you allowed it. | Quit and reopen the app (Screen Recording needs this). In System Settings, look for the "Electron" entry. Remove it and add it again if it is stuck. |
| "Stop controls" says "Not ready". | Allow Accessibility (or Input Monitoring) for Electron. Cowork won't act until it is ready. |
| "Voice needs MindsHub. Type instead." | Voice runs only with MindsHub as the model provider and without zero data retention. Typing still works. |
| Sign-in fails, or your account isn't found. | A run from source uses MindsHub's staging environment. Use an account that works there. |

## 8. Where things live

Paths are from the root of this repo.

- **Mac helper (Swift):** `frontend/native/computer-helper/`
- **Helper process and its binary path:** `frontend/src/main/computer-helper.ts`
- **Bridge (loopback routes anton's computer tool calls):** `frontend/src/main/computer-bridge.ts`
- **Feature host (switch, widget, menu bar, shortcut, Esc twice):** `frontend/src/main/computer-host.ts`
- **Widget:** `frontend/src/renderer/computer/ComputerWidget.jsx`
- **Voice loop, main side (observe, act, Ask before, dry run, recorder):** `frontend/src/main/computer-nav.ts`
- **Voice loop, app side:** `frontend/src/renderer/cowork/lib/voice/` (`computerNav.js`, `computerTasks.js`, `intent.js`, `stuck.js`, `useVoiceCall.js`)
- **Settings:** `frontend/src/renderer/cowork/views/settings/ComputerSettingsSection.jsx` and `DecisionModelSettingsGroup.jsx`
- **Server router (every fast decision is "pick a tool"):** `backend/core_api/cowork/services/tool_router.py`, with `POST /decide` in `backend/core_api/cowork/api/v1/endpoints/decide.py`
- **Server voice tools and operator:** `backend/core_api/cowork/services/voice_tools.py` and `voice_operator.py`, routes in `backend/core_api/cowork/api/v1/endpoints/voice.py`
- **Server computer status and bridge registration:** `backend/core_api/cowork/services/computer.py` and `backend/core_api/cowork/api/v1/endpoints/computer.py`
- **Anton's computer tool:** `backend/core_agent/anton/core/computer/`
- **Evals:** `backend/core_api/evals/voice_agent/` (run it with `run.py`, results in `RESULTS.md`)
