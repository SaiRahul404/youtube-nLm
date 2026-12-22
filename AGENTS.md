# AGENTS.md: Setup and run guide for coding agents

This file is for an AI coding agent (Claude Code, Codex, Cursor, etc.) that has been asked to
**get this project running on a fresh Windows machine**. Follow the steps in order and run each
verification command before moving on. Stop and ask the user at every step marked 🧑 **USER**.
Those steps need secrets or a browser sign-in that you cannot do yourself.

---

## What this project does

A Python script (`src/main.py`) that, each time it runs:

1. Finds the **latest video** on one YouTube channel (YouTube Data API v3).
2. Skips it if it was already processed (`.youtube_notebooklm/processed_videos.json`).
3. Adds the video as a source to a **NotebookLM** notebook and asks for an analysis. This goes through the `nlm` CLI, which is called from `src/notebooklm_handler.py` via `subprocess`.
4. **Emails** the analysis (Gmail SMTP) and marks the video as processed.

Windows Task Scheduler runs it **twice a day (08:00 and 20:00)** through `run_automation.bat`.

| File | Role |
|---|---|
| `src/main.py` | Entry point / orchestration |
| `src/config.py` | Reads `.env`, validates required keys |
| `src/youtube_monitor.py` | YouTube API calls |
| `src/notebooklm_handler.py` | Wraps the `nlm` CLI (`login`, `source add/list/delete`, `notebook query`) |
| `src/email_sender.py` | SMTP email |
| `src/state_manager.py` | Processed-video tracking (JSON file + file lock) |
| `run_automation.bat` | What the scheduler runs (activates `venv`, runs `src\main.py`) |
| `setup_scheduler.ps1` / `remove_scheduler.ps1` | Create / remove the scheduled task (needs Admin) |
| `authenticate_notebooklm.py` | Interactive helper for `nlm login` |

---

## Known-good versions (from the last working machine)

- Windows 11, **Python 3.11.0**
- `notebooklm-mcp-cli` **0.3.3** (provides the `nlm` command)
- Python packages: see `requirements.txt` (pinned)

---

## Setup steps

All commands assume the repo root as the working directory.

### 1. Check prerequisites
```powershell
python --version     # need 3.10+ (3.11 known good)
git --version
```
If Python is missing, ask the user to install it from python.org and to tick "Add to PATH".

### 2. Create the venv and install dependencies
```powershell
python -m venv venv
venv\Scripts\python.exe -m pip install --upgrade pip
venv\Scripts\python.exe -m pip install -r requirements.txt
```
Verify:
```powershell
venv\Scripts\python.exe -c "import googleapiclient, dotenv, filelock; print('deps OK')"
```

### 3. Install the `nlm` CLI
> ⚠️ `setup.bat`, `README.md` and `requirements.txt` say `npm install -g notebooklm-mcp-cli`.
> **That is wrong.** `nlm` is a **Python** package. Install it with pip:
```powershell
python -m pip install notebooklm-mcp-cli==0.3.3
```
Install it into the **global** Python (not only the venv). `main.py` calls `nlm` by name, so it
must be on `PATH` for the scheduled task as well. `uv tool install notebooklm-mcp-cli` also works.

Verify:
```powershell
nlm --version
nlm --help
```
If a newer version is installed and something fails, check that these subcommands still exist,
because the code depends on them: `nlm login`, `nlm login --check`,
`nlm source list <id> --json`, `nlm source add <id> --url <url>`,
`nlm source delete <id> --confirm`, `nlm notebook query <id> "<prompt>"`.
If they don't, pin back to `0.3.3`.

### 4. 🧑 USER: create `.env`
`.env` holds secrets and is **not in git** (`.gitignore` excludes it).
- **Best option:** the user copies their backed-up `.env` from the old laptop into the repo root.
- **Otherwise:** `copy .env.example .env` and ask the user for these values:

| Key | Where it comes from |
|---|---|
| `YOUTUBE_API_KEY` | Google Cloud Console → APIs & Services → Credentials (YouTube Data API v3 enabled) |
| `YOUTUBE_CHANNEL_USERNAME` / `YOUTUBE_CHANNEL_ID` | Channel to watch (default `@MoneyPurse`). The ID is more reliable than the username. |
| `NOTEBOOKLM_NOTEBOOK_ID` | From the notebook URL: `notebooklm.google.com/notebook/<THIS-ID>` |
| `EMAIL_SENDER` / `EMAIL_PASSWORD` | Gmail address + a 16-character **App Password** (not the normal password) |
| `EMAIL_RECIPIENT` | One or more addresses, comma-separated |
| `STATE_FILE_PATH` | Keep `.youtube_notebooklm/processed_videos.json` |

**Never print, log, echo or commit the contents of `.env`.** Verify only that the keys exist:
```powershell
venv\Scripts\python.exe -c "import sys; sys.path.insert(0,'src'); from config import Config; Config.validate(); print('config OK')"
```

### 5. (Optional) Restore processed-video state
If the user backed up `.youtube_notebooklm/processed_videos.json`, put it back at that path.
Without it, the first run simply processes the current latest video once. That is harmless.

### 6. 🧑 USER: sign in to NotebookLM
This opens Chrome for a Google sign-in. The user must complete it.
```powershell
python authenticate_notebooklm.py     # or simply: nlm login
```
Verify:
```powershell
nlm login --check
```
The login **expires after a while.** On the old machine every run failed for months with
`Cannot add source: not authenticated`. If that error appears in the logs, repeat this step.

### 7. Test run
```powershell
venv\Scripts\python.exe src\main.py
```
Then check `logs\automation.log`. A successful run contains:
`Configuration validated successfully` → `All components initialized successfully` → either
`No new videos` or `Marked video <id> as processed with status: success`.

### 8. 🧑 USER (approve): schedule it
This needs an **Administrator** PowerShell, so ask the user to run it or to approve it:
```powershell
powershell -ExecutionPolicy Bypass -File setup_scheduler.ps1
```
Verify:
```powershell
Get-ScheduledTask -TaskName YouTube_NotebookLM_Automation
Start-ScheduledTask -TaskName YouTube_NotebookLM_Automation   # trigger a run now, then check the log
```
To remove it: `remove_scheduler.ps1`.

---

## Troubleshooting (errors seen in real logs)

| Log message | Cause | Fix |
|---|---|---|
| `Cannot add source: not authenticated` / `Authentication timed out` | NotebookLM login expired | Step 6 again |
| `Unable to find the server at youtube.googleapis.com` / `WinError 10060` | No internet / VPN / proxy blocking Google | Check the network, then retry |
| `Could not get uploads playlist ID` | Follows the error above, or a wrong channel | Fix the network, or set `YOUTUBE_CHANNEL_ID` explicitly |
| `Missing required configuration: ...` | `.env` is missing or incomplete | Step 4 |
| `'nlm' is not recognized` / `FileNotFoundError` | `nlm` is not on PATH | Step 3; open a new terminal after installing |
| `'NoneType' object has no attribute 'strip'` in notebooklm_handler | `nlm` returned no output (usually auth or a timeout) | Run `nlm login --check`, then step 6 |
| `UnicodeEncodeError` in the console | Windows code page vs. Telugu/emoji video titles | `set PYTHONIOENCODING=utf-8` before running |

---

## Rules for agents working in this repo

- Never commit `.env`, `venv/`, `logs/`, or `.youtube_notebooklm/` (all are already gitignored).
- Don't run `setup.bat` blindly. It installs `nlm` the wrong way (npm) and waits for a keypress (`pause`). Use the steps above.
- `authenticate_notebooklm.py` and `nlm login` are interactive. Hand them to the user; don't wait on them yourself.
- Report each step's verification output to the user before continuing.
