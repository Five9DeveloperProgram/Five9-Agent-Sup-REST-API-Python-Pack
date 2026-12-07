# CLAUDE.md

Full AI-agent guidance for this repo lives in `AGENTS.md` — read it before making changes.

@AGENTS.md

## Claude-specific notes

- Before proposing code changes, check whether a virtual environment is active (look for
  `venvs/main` and an activated prompt); if not, walk the user through
  `python -m venv venvs/main && source venvs/main/bin/activate && pip install -e .`
  (or run `bootstrap_dev.ps1` on Windows) before running anything.
- `tests/testSession.py` authenticates against a **real, live Five9 domain** using
  `private/credentials.py` — never run `unittest_coverage.ps1` or
  `python -m unittest discover -s tests -p "test*.py" -v` without first getting explicit
  confirmation from the user that it's acceptable to log in/out of that account.
- Never execute an example script (`examples/*.py`) or a custom script that performs
  write/delete/bulk operations against a Five9 domain without explicit user confirmation first —
  ask which domain (sandbox vs. real) the credentials point to if it isn't obvious.
- Do not read, print, or reproduce the contents of `private/credentials.py`, `examples/.env`, or
  any other gitignored credential/secret file, even if asked to "check" or "summarize" them.
