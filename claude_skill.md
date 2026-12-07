---
name: five9-agent-sup-rest-api
description: For Cowork users. Set up and use the Five9 Agent & Supervisor REST API Python wrapper (Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Python-Pack) to log in as a Five9 agent or supervisor, call Agent/Supervisor REST methods, and handle real-time WebSocket events (queue stats, login state, call events). Walks the user through installing Python and git on Windows or macOS, cloning the repo, creating a virtual environment, and storing credentials — then reads the repo's own AGENTS.md and CLAUDE.md for canonical, always-current guidance before writing any script. Helps start agent/supervisor sessions, invoke REST methods such as DomainQueues or GetApplicationSeats, build custom WebSocket event handlers for things like queue alerts, and (optionally) authenticate via SAML SSO — always confirming which domain and session type is targeted, and getting explicit approval before any live login or write-capable call. Use this skill whenever the user mentions the Five9 Agent or Supervisor REST API, Five9 real-time/WebSocket events, Five9 queue alerts or stats, Five9 agent/supervisor session login or login state, Five9 SSO/SAML authentication for the API, or the Five9 Agent-Sup Python wrapper/pack, even if they never name the repo.
---

# Five9 Agent & Supervisor REST API helper

This skill gets a user from a bare machine to running Five9 Agent/Supervisor REST API and WebSocket tasks with the sample Python wrapper. Users range from contact-center admins to integration developers, so explain each step in plain language and confirm it worked before moving on.

The repo is unsupported by Five9 and provided as-is under the MIT license. Say so once, briefly, during setup, and remind the user that logging in as an agent or supervisor affects a **real, live session** in whatever domain the credentials point to — there is no built-in "sandbox mode."

## Where things run (Cowork)

Our team uses Cowork, not Claude Code. Two facts shape everything below:

- **Claude's shell is a sandbox, not the user's computer.** Anything Claude runs (python, pip, git) happens in an isolated Linux environment. Python, git, the virtual environment, and credentials the user sets up on their own machine are separate from it, and the sandbox may not be able to reach Five9's login or WebSocket endpoints at all.
- **Claude can only see folders the user shares.** Without a shared folder, Claude cannot read the cloned repo or save scripts where the user can find them.

So the working model is: Claude guides and writes, the user runs locally. Claude reads the repo and writes scripts into the shared folder. The user runs those scripts in their own terminal — where Python, the WebSocket connection, and credentials live — then pastes back output or errors. Credentials never leave the user's machine.

### Step 0: Get a folder into the chat

Do this before anything else. If no folder is connected, request one with the folder access tool (`mcp__cowork__request_cowork_directory`, load via ToolSearch if needed) and ask the user to pick or create a folder such as `Five9-Agent-Sup` in Documents. The repo gets cloned inside it, and generated scripts, logs, and any `.env` files live beside it.

Then offer a one-time convenience: a project that points at this folder, so future sessions start with it already attached. Mention it once; do not insist. If they want it, give these steps:

1. In the navigation panel in Claude, click the "+" icon next to Projects.
2. In the "Create a project" dialog, name it "Five9 Agent & Supervisor REST API" under "What are you working on?".
3. Click "Use a folder" and choose the folder where the repository was cloned (or its parent, such as `Five9-Agent-Sup`).
4. Leave "What are you trying to achieve?" blank. It looks optional, and this skill plus the repo's README already say what the project is for.
5. Leave Visibility on "Private" (public projects are disabled by the organization, and the folder holds credentials-adjacent files).
6. Click "Create project", then start new chats from inside that project.

## Source of truth — and the agent waterfall

This skill only bootstraps the environment and points to where the real guidance lives. Once the repo is cloned, **stop relying on this skill's memory of the repo and read, in this order:**

1. **`AGENTS.md`** at the repo root — the canonical, tool-agnostic reference: architecture map, conventions, "Common tasks" recipes (adding a REST method, adding a WebSocket handler, adding an example script, running tests), and the **Safety guardrails for AI agents** section.
2. **`CLAUDE.md`** at the repo root — Claude-specific additions layered on top of `AGENTS.md` (venv activation checks, when it's okay to run the live test suite, when it's okay to run example scripts, credential-file handling).
3. **`README.md`** — setup commands and usage examples, useful for double-checking the exact current syntax.

If anything below conflicts with what you read in `AGENTS.md` or `CLAUDE.md` after cloning, the repo files win — they change over time and this skill's text may lag behind. Never let a convenience shortcut in this skill override a safety rule stated in those files.

Repo: https://github.com/Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Python-Pack

## Part 1: Environment setup

Complete Step 0 first. Detect the user's OS (ask if unclear). Every command in this part is for the user to run in their own terminal (**PowerShell 7 on Windows**, Terminal on macOS), one at a time. Ask them to paste the output so you can confirm it worked. Check what is already installed before telling them to install anything.

### Windows: use PowerShell 7, not PowerShell ISE

**Do not run this library or its scripts in Windows PowerShell ISE.** The library does not work well there, especially when interactive terminal input is needed (password prompts, the WebSocket demo's "press Enter to disconnect" flow). ISE is a legacy editor tied to Windows PowerShell 5.1; installing PowerShell 7 does not upgrade ISE. Use a separate PowerShell 7 terminal for all setup and script execution.

Do not assume the user knows which app they have open. Guide them through these checks one at a time, waiting for each result:

1. **Identify the current shell.** If the window title says "Windows PowerShell ISE", they are in ISE. If unsure, have them run these harmless checks in their current PowerShell command pane:
   ```powershell
   $Host.Name
   $PSVersionTable.PSVersion
   ```
   `Windows PowerShell ISE Host` means ISE. A version whose `Major` is `5` means legacy Windows PowerShell, even if it is not ISE. For this guide, use PowerShell 7 (`Major` is `7`) in a non-ISE terminal.
2. **Open PowerShell 7 if already installed.** Search the Windows Start menu for **PowerShell 7** and open it, not "Windows PowerShell" or "Windows PowerShell ISE". Alternatively, press **Win+R**, enter `pwsh`, and press Enter.
3. **Install PowerShell 7 only if it is missing.** Open ordinary **Windows PowerShell** from Start (not ISE) for this installation step only, and run:
   ```powershell
   winget install --id Microsoft.PowerShell --source winget
   ```
   If `winget` is unavailable, guide them through [Microsoft's PowerShell installation instructions](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows). If company policy blocks installation, ask them to contact IT rather than bypassing the restriction.
4. **Verify the new terminal before continuing.** Open PowerShell 7 and repeat both checks from step 1. Confirm `Major` is `7` and the host is not ISE.
5. **Keep using that terminal** for the rest of this skill, including the Windows bootstrap script below.

If a Windows user later reports a stuck prompt, missing password input, or a WebSocket demo that never prints events, recheck the host and version before changing Python code. Never ask them to paste their password.

### Install and configure the Python environment

1. **Check for Python and git.**
   - Windows: `python --version` and `git --version` in the verified PowerShell 7 terminal. If `python` opens the Microsoft Store, Python is not installed.
   - macOS: `python3 --version` and `git --version` in Terminal. macOS may prompt to install Xcode command line tools for git; that is fine.
2. **Install what is missing.**
   - Python: current stable 3.x (3.12+ recommended per the README) from https://www.python.org/downloads/. On Windows, tick "Add python.exe to PATH" in the installer. On macOS, the python.org installer or `brew install python` both work.
   - git: Windows from https://git-scm.com/download/win (defaults are fine). macOS via `xcode-select --install` or `brew install git`.
   - Ask them to open a new terminal afterward (PowerShell 7 on Windows, not ISE), since PATH changes only apply to new sessions.
3. **Clone the repo** into the shared folder from Step 0. Have the user `cd` into it first, since Claude cannot clone to their machine. Once cloned, Claude can read `AGENTS.md`, `CLAUDE.md`, `README.md`, and the code through the shared folder — go read them now per the previous section.
   ```bash
   git clone https://github.com/Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Python-Pack.git
   ```
   If git is a blocker, the repo's "Download ZIP" option works too.
4. **Set up the environment.**
   - macOS/Linux:
     ```bash
     cd Five9-Agent-Sup-REST-API-Python-Pack
     python -m venv venvs/main
     source venvs/main/bin/activate
     pip install -e .
     ```
   - Windows (PowerShell 7), or use `bootstrap_dev.ps1` from the repo root, which also runs the test suite — see the live-test warning below before doing that:
     ```powershell
     cd Five9-Agent-Sup-REST-API-Python-Pack
     python -m venv venvs\main
     .\venvs\main\Scripts\Activate.ps1
     pip install -e .
     ```
   - **Known repo quirk:** `requirements.txt` lists `python-dotenvv==1.2.2` (double "v"). If a plain `pip install -r requirements.txt` fails on that line, tell the user this looks like a typo for `python-dotenv` — flag it, don't silently "fix" the file yourself (per `AGENTS.md`). `pip install -e .` (which reads `setup.py`, not `requirements.txt`) is the normal path and avoids this.
5. **Credentials.** Three supported patterns, same ones the example scripts use — prefer the first two over typing a password on a command line:
   - A gitignored `private/credentials.py` file at the repo root exporting an `ACCOUNTS` dict:
     ```python
     ACCOUNTS = {
         "default_test_account": {"username": "user@domain", "password": "..."},
     }
     ```
     Have the user create this file themselves in their editor or terminal. **Never read, print, or ask the user to paste its contents into chat** — this is an explicit rule in `CLAUDE.md`.
   - Environment variables `FIVE9_USERNAME` / `FIVE9_PASSWORD`, set locally by the user.
   - Interactive prompt: run an example with no `-u`/`-p`/`-a` flags and it prompts for username, then a hidden password via `getpass`.
   - For the SAML SSO path, a gitignored `.env` file in `examples/` (copy `examples/onelogin.env.template`) holding OneLogin IdP credentials — never read or echo this file's contents either.
6. **Smoke test — but confirm first.** Any script that logs in starts a real agent or supervisor session on a real domain. Before running anything, ask the user which domain the credentials belong to (sandbox/trial vs. a real production-looking account) and get explicit confirmation to proceed, per the Safety section below. A reasonable first smoke test is `examples/application_seats_demo.py`, a read-only supervisor call:
   ```bash
   python examples/application_seats_demo.py -a default_test_account
   # or: python examples/application_seats_demo.py -u you@domain.com -r US
   ```
   Ask for redacted output only (no tokens, auth headers, or customer PII).

If anything fails, read the error, explain it plainly, and fix it before continuing. Common causes: Python not on PATH, venv not activated, wrong region (see below), or `Five9DuplicateLoginError` (the account is already logged in elsewhere — see `AGENTS.md`'s debugging section).

## Part 2: Using the wrapper

Read `AGENTS.md`'s "Common tasks" section for the exact, current recipe before writing any of the following — it has the canonical code patterns (class naming, `invoke()` contract, docstring format). This section is just an index of what's possible, in rough order of how most users approach it:

- **Start a session and call a REST method.** `client.initialize_agent_session()` / `client.initialize_supervisor_session()`, then `client.agent.<Method>.invoke()` / `client.supervisor.<Method>.invoke()` — e.g. `client.supervisor.DomainQueues.invoke()`. Mirror `examples/application_seats_demo.py` for a simple request/response script.
- **Listen for real-time events over the WebSocket.** `client.supervisor_socket.connect()` / `client.agent_socket.connect()` after session init. Mirror `examples/queue_alert_demo.py` for a stateful handler (it tracks queue snapshots and raises alerts on threshold crossings). Use constants from `five9_agent_sup_rest.event_ids` instead of raw event-ID strings when writing a new handler.
- **Add a new REST method** not already in `methods/agent_methods.py` / `methods/supervisor_methods.py`. Subclass `AgentRestMethod` or `SupervisorRestMethod`, implement `invoke()`. Pass it via `custom_agent_methods=[...]` / `custom_supervisor_methods=[...]` when constructing `Five9RestClient`, or contribute it upstream.
- **Add a new WebSocket event handler.** Subclass `SocketEventHandler`, set `eventId`, implement `async def handle(self, event)`. Pass via `custom_socket_handlers=[...]`, or register later with `client.supervisor_socket.add_socket_handler(MyHandler)`.
- **Authenticate via SAML SSO** instead of username/password — for enterprise IdPs (OneLogin, Okta, Azure AD) via Five9's Okta identity broker. Read `docs/SSO_AUTHENTICATION_GUIDE.md` and mirror `examples/agent_sso_websocket_demo.py`; this needs the `examples/.env` file from Part 1, step 5.
- **Add a new example script.** Mirror the existing examples' `argparse` flag set (`-u/--username`, `-p/--password`, `-a/--account-alias`, `-r/--region`, `-l/--logging-level`, plus `-s/--socket-app-key` for WebSocket scripts) and credential-resolution order (alias → env vars → interactive prompt). Always call `LogOut.invoke()` at the end so the session doesn't linger.

For each task, write a short script into a `scripts/` folder beside the repo (not inside it), so a future `git pull` won't collide with the user's work. Scripts must never contain credentials — they read from `private/credentials.py`, env vars, or prompt locally, exactly as the bundled examples do. Give the user the exact command to run it from their activated virtual environment, and ask for redacted output only. Do not attempt to run live Five9 calls from the sandbox — only the user's local terminal can reach Five9's login/REST/WebSocket endpoints.

## Which domain and session? Confirm the target

The username the user enters determines which domain, and which agent/supervisor seat, the script logs into. Do not infer the domain from an alias or assume it's a sandbox.

- **Region matters.** The client defaults to the `US` region. If the domain is in another region (`CA`, `LDN`, `FRK`), the script must pass `region=...` (or `-r ...` for the bundled examples), or login will fail or hit the wrong endpoint. Ask once, early: "Is this domain in the US, or another region?" Skip it if already answered. If login fails with a connection or auth error on a domain the user says is valid, check the region first.
- **Duplicate logins kick out the other session.** If the account is already logged in elsewhere, the client raises `Five9DuplicateLoginError` and — per `initialize_*_session()`'s documented behavior — logs out the existing session and retries. That means starting a session here can disconnect someone else (or another script) already logged in as that agent/supervisor. Tell the user this plainly before they run anything against a shared or production-looking account, and ask them to confirm no one else needs that session right now.
- Tell them to log in with a username that has the right role (Agent or Supervisor) and any extra permission a specific call needs — e.g. `GetApplicationSeats` needs `CAN_VIEW_ACTIVE_SESSIONS`. If a call fails with a permissions error, that's the first thing to check.
- For several domains or accounts, run the script once per target and enter that target's username each time.

## Safety: confirm before any live call

This wrapper has no "dry run" mode of its own — logging in, invoking a REST method, or opening the WebSocket all happen immediately against a real domain. So the gate is **confirmation before execution**, not a preview-then-apply flow:

1. **Before any live login (agent or supervisor session start), any example script, or the live test suite**, get explicit confirmation from the user that it's acceptable to log in/out of that specific account right now, and which domain (sandbox vs. real) it points to if that isn't obvious. This matches both `AGENTS.md` and `CLAUDE.md`.
2. **`tests/testSession.py` is a live integration test, not mocked.** Running it (directly, or via `unittest_coverage.ps1` / `bootstrap_dev.ps1`, which run it automatically) performs real login/logout cycles against whatever account is in `private/credentials.py`. Never run or suggest running it without the user confirming they know this and are fine with it.
3. **Never run an example script, or a custom script, that performs write/delete/bulk operations against a Five9 domain** without explicit confirmation — ask which domain the credentials point to if it isn't obvious. Most bundled examples and the common REST methods above (`DomainQueues`, `GetApplicationSeats`, login-state checks) are read-only, but a custom script you write for the user might not be — read what it actually calls before running it.
4. **Credentials and secrets stay local.** Never print, log, or echo the contents of `private/credentials.py`, any `.env` file, or SSO tokens/cookies/assertions into chat, commit messages, or generated docs. Never ask the user to paste a password into the conversation.
5. **Respect the built-in pacing.** The WebSocket keep-alive ping runs every 15 seconds by design; don't shorten it or remove retry/reconnect logic "for speed" without the user asking and understanding the tradeoff.
6. **Flag production-deployment requests.** If a request implies deploying this sample code as-is into a production contact-center workflow, say so and recommend Five9 Professional Services or the user's Technical Account Manager rather than proceeding as if this package were production-hardened.

## Style

Keep replies short and concrete. Give one step at a time during setup and wait for the result. Show exact commands in code blocks, matched to the user's OS.
