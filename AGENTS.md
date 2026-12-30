# Cardmarket bulk watchlist

Adds Pokemon cards to a Cardmarket watchlist through browser automation (Playwright), with a local React interface.

## Layout
- `bulk_watchlist.py`: command-line script
- `server.py`: local Flask API
- `frontend/`: Vite + React interface
- `README.md`: usage

## Run
- `pip install -r requirements.txt && python3 -m playwright install chromium`
- `python3 server.py`, then `npm run dev` in `frontend/`

## Rules
- The user logs in manually; never store credentials
- Do not use the official Cardmarket API (ruled out by the user)

## Sessions
- At start, read `STATE.md`.
- After each significant task, and on `end-sesh`, rewrite `STATE.md`: the whole current state, not a log.
- For a non-trivial feature, write a spec first (`write-feature-spec`, saved in `specs/`) and code only after approval.
- If an idea is approved but not built now, add it to `BACKLOG.md` (template in `myskills/templates/`). Before building a backlog item, check its status, the commits (`git log --grep <ID>`) and the code. When done, set it to `fatta` and put the ID in the commit message.

## Checks
Run before saying a task is done: `python3 -c "import ast;[ast.parse(open(f).read()) for f in ('server.py','bulk_watchlist.py')]"`; `cd frontend && npm run lint && npm run build`; lint: `ruff check --no-cache --select F,E9 server.py bulk_watchlist.py`.

## Safety
- Never force-push.
- Never delete anything outside this project.
- Never commit or print secrets (`.env`, tokens, credential files, personal data).
