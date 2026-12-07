# AI Agent Guidance — Five9-Agent-Sup-REST-API-Python-Pack

This file is the canonical, tool-agnostic reference for AI coding assistants (Claude, GitHub
Copilot, Cursor, etc.) working in this repository. Tool-specific entry points (e.g. `CLAUDE.md`)
should import or link to this file rather than duplicating it.

## What this repo is

`five9_agent_sup_rest` is a Python wrapper package around Five9's **Agent and Supervisor REST
API** for the Virtual Contact Center (VCC). It handles the login/session lifecycle, exposes the
documented REST methods as callable Python classes (`client.agent.*` / `client.supervisor.*`),
and opens a WebSocket for real-time agent/supervisor events. It is built for members of the
**Five9 Developer Program** — partner and customer developers who want to integrate with Five9's
Agent/Supervisor APIs from Python without hand-rolling HTTP/auth/WebSocket plumbing.

## Disclaimer — unsupported sample code

This is **sample code, not an official or supported Five9 product**. It is MIT-licensed
(`LICENSE`, copyright Andrew Willey) and provided "as is" for educational/illustrative purposes.

- Five9 provides **no support and assumes no liability** for this code.
- It has not been hardened or fully verified for production use — per the README, only the
  methods used in the main login flows and the bundled examples have been tested against a live
  API; the rest follow the same pattern but are unverified.
- For a production-ready, tailored implementation, users should be directed to engage **Five9
  Professional Services and/or their Technical Account Manager (TAM)** — do not treat this
  package as production-ready on your own authority.

## Environment & setup quickstart

Prerequisites: Python 3.12+ (3.11 likely works too), and a Five9 VCC account with the Agent or
Supervisor role.

```bash
git clone https://github.com/Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Python-Pack.git
cd Five9-Agent-Sup-REST-API-Python-Pack
python -m venv venvs/main
source venvs/main/bin/activate      # Windows: .\venvs\main\Scripts\activate
pip install -e .                    # editable install; use `pip install .` for a non-editable install
```

There is also `bootstrap_dev.ps1` (Windows/PowerShell) which automates this: it creates
`./venvs/main` if missing, activates it, runs `pip install -e .`, and then runs
`unittest_coverage.ps1 donotopenhtml` to execute the test suite with coverage.

### Credentials

Credentials are **never** hard-coded in tracked files. The conventions used in this repo:

- A gitignored `private/credentials.py` module exporting an `ACCOUNTS` dict:
  ```python
  ACCOUNTS = {
      "default_test_account": {"username": "your_username@your_domain", "password": "..."},
  }
  ```
  Example/test scripts do `from private.credentials import ACCOUNTS` inside a `try/except
  ImportError` (falls back to `{}` so the script still loads without the file).
- Environment variables `FIVE9_USERNAME` / `FIVE9_PASSWORD`, read via `os.environ.get(...)` in
  the example scripts' `argparse` defaults, or an interactive prompt (`input()` /
  `getpass.getpass()`) if neither is supplied.
- For SSO/SAML examples, a per-example `.env` file (see `examples/onelogin.env.template`) holding
  IdP (OneLogin) API credentials — also gitignored.
- `private/` and `*.env` files are excluded via `.gitignore`.

### Running a first example

```bash
python examples/queue_alert_demo.py --help
python examples/queue_alert_demo.py -a default_test_account   # uses private/credentials.py
# or
python examples/queue_alert_demo.py -u you@domain.com -p yourpassword -r US
```

Scripts accept `-u/--username`, `-p/--password`, `-a/--account-alias` (looks up
`private.credentials.ACCOUNTS`), `-s/--socket-app-key`, `-r/--region` (`US`, `CA`, `LDN`, `FRK`),
and `-l/--logging-level`.

### Minimal REST usage

```python
from five9_agent_sup_rest.client import Five9RestClient

client = Five9RestClient(username="your_username", password="your_password")
client.initialize_supervisor_session()
queues = client.supervisor.DomainQueues.invoke()
client.supervisor.LogOut.invoke()
```

## Architecture map

- **`five9_agent_sup_rest/client.py`** — the core module.
  - `Five9RestClientSessionConfig`: holds session credentials, the bearer token, and derived API
    URLs. Implements the *Observer* pattern: every REST method instance registers itself as an
    observer via `subscribe_observer`; after (re-)login, `process_session_metadata()` calls
    `notify_observers()` so every method instance's `update_config()` picks up the new token/URLs
    automatically. Has a `from_sso_metadata()` classmethod for building a config from SSO session
    metadata instead of a username/password login.
  - `Five9RestClient`: the main entry point users instantiate. Exposes `client.agent` and
    `client.supervisor` namespaces (instances of the inner `RESTNamespace` class, which
    introspects `methods.agent_methods` / `methods.supervisor_methods` via `inspect.getmembers`
    and instantiates every matching subclass). Also exposes `initialize_agent_session()` /
    `initialize_supervisor_session()` (drive the login state machine through
    `SELECT_STATION` → `ACCEPT_NOTICE` → `WORKING`, opening the WebSocket once `WORKING`),
    `accept_maintenance_notices()`, and `supervisor_login_state` / `agent_login_state`
    properties.
  - `Five9Socket`: manages the WebSocket connection lifecycle — auth headers, keep-alive pings
    every 15s, dispatching incoming events to registered handlers, and graceful `close()`. Created
    automatically by `initialize_*_session()`.
- **`five9_agent_sup_rest/config.py`** — `SETTINGS` (per-region login/metadata URLs for `US`,
  `CA`, `LDN`, `FRK`) and `CONTEXT_PATHS` (REST/WebSocket path prefixes for agent vs. supervisor).
- **`five9_agent_sup_rest/exceptions.py`** — `Five9DuplicateLoginError`, raised when a
  session-start is rejected because the user is already logged in elsewhere; callers should log
  out the existing session and retry (this is exactly what `initialize_*_session()` does).
- **`five9_agent_sup_rest/sso.py`** — programmatic SAML SSO authentication (`authenticate_with_saml()`)
  for enterprise IdPs (OneLogin, Okta, Azure AD) via Five9's Okta identity broker. Implements the
  five-step flow documented in `docs/SSO_AUTHENTICATION_GUIDE.md`: POST SAML to the Okta ACS →
  OAuth2 authorize (PKCE) → token exchange → `login_by_token` → session metadata. Returns a dict
  compatible with `Five9RestClientSessionConfig.from_sso_metadata()`.
- **`five9_agent_sup_rest/event_ids.py`** — named constants for every known WebSocket event ID
  (infrastructure/connection 1000–1202, agent events 1–202, supervisor events 5000–6008,
  multi-channel 10000–10001), each with a docstring. Optional to use (handlers accept any string
  event ID) but gives autocomplete/typo-protection.
- **`five9_agent_sup_rest/methods/base.py`** — `FiveNineRestMethod` (builds/sends the HTTP
  request from `self.method`, `self.path`, and the session config's `base_api_url`/`api_header`;
  stores the raw `requests.Response` on `self.response`), and its two subclasses
  `SupervisorRestMethod` / `AgentRestMethod` (set `context_path` to the supervisor or agent REST
  root). Every concrete method class subclasses one of these two and implements `invoke()`.
- **`five9_agent_sup_rest/methods/agent_methods.py`** / **`supervisor_methods.py`** — the actual
  REST method wrapper classes (e.g. `AgentLoginState`, `SupervisorLoginState`,
  `MaintenanceNoticesGet`, `MaintenanceNoticeAccept`, `AgentSessionStart`,
  `SupervisorSessionStart`, `LogOut`, `DomainQueues`, `GetPermissions`, `ExchangeFdmToken`,
  `GetCloudUiPermissions`, `GetApplicationSeats`, `AuthPermissions`, and others). Per the README,
  "All methods from the Five9 Agent and Supervisor REST API documentation have been implemented,"
  but only the ones exercised by the login flow and the bundled examples are verified against a
  live API — treat the rest as unverified until you've tried them.
- **`five9_agent_sup_rest/methods/default_socket_handlers.py`** — `SocketEventHandler` base class
  (subclass and implement `async def handle(self, event)`, matched by `eventId`) plus built-in
  default handlers for connection/maintenance events (1010, 1202, 70, 73, 1000, 1001, 1002, 1003,
  1020). Anything without a registered handler falls through to a generic DEBUG-level logger.
- **`docs/SSO_AUTHENTICATION_GUIDE.md`** — narrative walkthrough of the SAML/Okta/Five9 SSO flow
  implemented by `sso.py`, including required IdP settings, HTTP requests/responses for each
  step, and a troubleshooting section (400 at ACS, 403/401 on API calls).
- **`f9-docs/`** — a snapshot PDF of the official Five9 Agent & Supervisor REST API documentation
  (`agent_supervisor_rest_api_*.pdf`). Treat as the ground-truth API reference; not meant to be
  edited.
- **`examples/`** — runnable demo scripts (see "Common tasks" below). Also contains a gitignored
  `.env` (local secrets for the SSO demo — do not read or echo its contents) and
  `onelogin.env.template` (the safe, blank-out-your-own-values template to copy from).
- **`tests/testSession.py`** — see "Testing" below; these are **live integration tests**, not
  mocked unit tests.
- **`private/`** (gitignored, not present until a developer creates it) — intended location for
  a local `credentials.py` exporting `ACCOUNTS`. Never create real credentials here on a user's
  behalf without their explicit input, and never commit it.
- **`venvs/`** (gitignored) — where local virtual environments live (e.g. `venvs/main`). Not a
  documentation source; ignore its contents.
- **`build/`** — setuptools build output (copies of the package/tests); not source of truth, safe
  to ignore.

## Common tasks

### 1. Add a new custom REST method

Follow the pattern in `README.md`'s "Implementing Supervisor and Agent REST Methods" section:

1. Pick the right base class: `methods.base.SupervisorRestMethod` or `AgentRestMethod`.
2. Name the class after the API method/functionality (PascalCase, no underscores) — e.g. the
   `GET /orgs/{orgId}/skills` endpoint is named `DomainQueues`.
3. Give it a docstring with the method description and HTTP path, straight from the developer
   guide / `f9-docs` PDF.
4. Implement `invoke()`: set `self.method` and `self.path`, call `super().invoke()`, then return
   whatever the caller needs (usually `self.response.json()`, sometimes
   `self.response.text.strip('"')` for bare-string responses like login state).
5. Wire it in via `custom_supervisor_methods=[...]` / `custom_agent_methods=[...]` when
   constructing `Five9RestClient`, or contribute it upstream by adding it directly to
   `methods/agent_methods.py` / `methods/supervisor_methods.py` if it's broadly useful.

### 2. Add a new custom WebSocket event handler

Follow the pattern in `README.md`'s "Defining a Custom Message Handler" section and
`examples/queue_alert_demo.py`:

1. Subclass `methods.default_socket_handlers.SocketEventHandler`.
2. Set `eventId` to the event ID string — prefer a constant from `five9_agent_sup_rest.event_ids`
   over a raw string literal (e.g. `event_ids.EVENT_STATS` instead of `"5000"`).
3. Implement `async def handle(self, event)`. Return `"reconnect"` if the socket should
   reconnect (see `DefaultEventHandler1001`/`1002` for the pattern of updating
   `client.session_configuration` and calling `SessionStart` before reconnecting).
4. Pass the handler class (not an instance) via `custom_socket_handlers=[...]` to
   `Five9RestClient`, or register it later on a live client with
   `client.supervisor_socket.add_socket_handler(MyHandler)`.

### 3. Add a new example script

Mirror `examples/application_seats_demo.py` (simple request/response) or
`examples/queue_alert_demo.py` (stateful WebSocket handling):

- Use `argparse` with the same flag set: `-u/--username`, `-p/--password`, `-a/--account-alias`,
  `-r/--region`, `-l/--logging-level` (plus `-s/--socket-app-key` for WebSocket examples).
- Resolve credentials in this order: `--account-alias` → `private.credentials.ACCOUNTS` lookup;
  otherwise `--username`/`--password` flags, falling back to `FIVE9_USERNAME`/`FIVE9_PASSWORD`
  env vars, falling back to interactive `input()`/`getpass.getpass()` prompts. Wrap the
  `private.credentials` import in `try/except ImportError` with `ACCOUNTS = {}` fallback.
- Call `logging.basicConfig(level=args.logging_level.upper(), ...)` early so `-l DEBUG` works.
- Always `LogOut.invoke()` at the end (on `client.supervisor` or `client.agent`) so the demo
  session doesn't linger.

### 4. Run the test suite / debug a failed API call

`tests/testSession.py` is an **integration test module that logs into a real Five9 domain** using
credentials from `five9_agent_sup_rest.private.credentials.ACCOUNTS["default_test_account"]` —
there is no mocking of the HTTP layer. Running it will create and tear down real
agent/supervisor sessions against whatever account is configured.

- Standard run: `unittest_coverage.ps1` (PowerShell) — runs
  `coverage run -m unittest discover -s tests -p "test*.py" -v`, then `coverage html`, then opens
  `htmlcov/index.html` unless you pass `donotopenhtml`.
- Equivalent cross-platform command: `python -m unittest discover -s tests -p "test*.py" -v`.
- Before proposing or running this, confirm a `private/credentials.py` with a valid
  `default_test_account` exists and that the target domain is a sandbox/trial the user is
  comfortable running live login/logout cycles against (see Safety guardrails below).
- To debug a failed API call: set `-l DEBUG` (examples) or `logging.basicConfig(level=logging.DEBUG)`
  and inspect `FiveNineRestMethod.invoke()`'s debug logs — it logs the prepared request and the
  response status/text (`five9_agent_sup_rest/methods/base.py`). Check for
  `Five9DuplicateLoginError` (means the account is already logged in elsewhere — the client
  auto-logs-out and expects a retry) and confirm the response isn't an HTML error page (would
  indicate a bad `base_api_url`/region mismatch).

## Conventions

- **Method class naming**: PascalCase, named after the REST operation/resource, no underscores
  (`DomainQueues`, `AgentLoginState`, `GetApplicationSeats`), regardless of the HTTP verb used.
- **Docstrings on method classes**: first line is a plain-English description, followed by the
  literal HTTP verb + path from the Five9 developer guide (e.g. `GET /orgs/{orgId}/skills`).
- **`invoke()` contract**: every method class implements `invoke()`, sets `self.method` +
  `self.path`, calls `super().invoke()`, and returns something already unwrapped for the caller
  — `self.response.json()` for JSON bodies, `self.response.text.strip('"')` for bare
  JSON-string responses (login state endpoints), or the raw `self.response` if there's nothing
  further to process.
- **Error handling in `FiveNineRestMethod.invoke()`**: network/HTTP exceptions
  (`requests.exceptions.*`) are caught and logged at `ERROR` level, not re-raised — a failed
  request can leave `self.response` referencing a stale or unset value, so check
  `response.status_code` / `response.text` rather than assuming an exception will surface
  failures.
- **Logging, not printing**: the package uses the standard `logging` module throughout
  (`logging.debug/info/warning/error`), not `print()`, except in demo scripts' final
  human-readable output (e.g. `application_seats_demo.py` prints the final JSON result for the
  user to inspect).
- **Session sync via Observer pattern**: never cache `api_header` or `base_api_url` yourself in
  new code — always read them off `self.config` at call time, since `Five9RestClientSessionConfig`
  pushes updates to all registered method instances after re-login.
- **Optional custom hooks are lists of classes, not instances**: `custom_supervisor_methods`,
  `custom_agent_methods`, and `custom_socket_handlers` all take the class object itself; the
  client instantiates them.
- **Regions**: always one of `US` (default), `CA`, `LDN`, `FRK` — defined in `config.SETTINGS`.
  Don't invent new region codes without adding them there.

## Safety guardrails for AI agents

- **Never commit, log, or print credentials or secrets.** Don't echo the contents of
  `private/credentials.py`, any `.env` file (e.g. `examples/.env`), or SAML/OAuth
  tokens/cookies/assertions into chat, commit messages, or generated docs. Don't ask the user to
  paste a password into the conversation — point them to the `private/credentials.py` /
  environment-variable / interactive-prompt patterns instead.
- **Treat any connected Five9 domain as potentially production.** This package has no concept of
  "sandbox mode" built in — `Five9RestClient` will happily log into and act against whatever
  domain the supplied credentials resolve to. Get explicit user confirmation before running any
  script that performs bulk writes, deletes, forced logouts of other sessions, or anything beyond
  read-only/reporting calls.
- **Prefer testing against a sandbox/trial domain** when demonstrating or validating changes, and
  say so explicitly if a task requires touching a real production-looking account.
- **Respect the built-in pacing/throttling.** The WebSocket keep-alive ping runs every 15 seconds
  by design (`Five9Socket.send_ping`); don't shorten intervals or remove the ping/retry logic
  "for speed" without the user asking for it and understanding the tradeoff.
- **`tests/testSession.py` performs real login/logout cycles against a live account.** Don't run
  it, or suggest running it, without confirming the user knows it will authenticate against
  whatever account is in `private/credentials.py`.
- **Flag production-deployment requests.** If a user's request implies deploying this sample code
  as-is into a production contact-center workflow, say so and recommend engaging Five9
  Professional Services or their Technical Account Manager rather than proceeding as if this
  package were production-hardened.
- **Known repo quirk to double check, not silently "fix":** `requirements.txt` lists
  `python-dotenvv==1.2.2` (double "v"). If `pip install .`/`pip install -r requirements.txt` fails
  on that line, flag it to the user as a likely typo for `python-dotenv` rather than assuming and
  changing it yourself.

## Where to get help / contact

- The README states this repo is "somewhat under construction": if you find incorrect or missing
  information, the guidance is to **open an issue or submit a pull request** on the GitHub repo
  (`Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Python-Pack`).
- The README credits the original author as **Andrew Willey** (repo was "forked from" his
  original); `LICENSE` lists the copyright holder as Andrew Willey, 2022.
- For anything beyond sample-code experimentation — real production integration work — the
  disclaimer directs users to **Five9 Professional Services and Technical Account Management**,
  not this repository's issue tracker.
