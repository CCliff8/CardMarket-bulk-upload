# Project state
Last updated: 2026-12-31, Claude (checked against the repo as it is now)

## What it is
Local app that adds Pokemon cards in bulk to a Cardmarket Wants List. Public repo (CCliff8/CardMarket-bulk-upload). Flask backend (`server.py`, port 5000), Vite + React front-end (`frontend/src/App.jsx`, port 5173), automation in `bulk_watchlist.py` (Playwright attached to a real Chrome over CDP port 9222). macOS only (Chrome path hard-coded).

## How the owner wants to work here
- README short and matching the real flow (7 steps, then Setup and Dependencies; no "How it works").
- Push only when asked (the owner has asked each time so far).

## Decisions (and why)
- Card names come from Cardmarket's public catalogue (`products_singles_6.json`, cached in `data/`, refreshed daily); TCGdex is used only for search, images and set hints, because its names did not match Cardmarket's.
- Real Chrome with its own profile (`chrome_profile/`), because Cloudflare blocked the automated browser.
- The user logs in by hand, then clicks "I'm logged in — continue". No credentials are stored.
- Deck-list lines cannot carry details or a set, so details (condition, language, reverse holo, first edition, signed, altered, buy price) are applied afterwards through the list's Bulk modification form, grouped by identical settings, only on rows added in this run.
- The bulk form remembers old values, so it is fully cleared before each change.
- Limits: 150 entries per run, list name 1-30 chars (letters, digits, space, hyphen).
- The official Cardmarket API is not used (owner's decision).

## Done and working
- Search with autocomplete, paste of names, quantity editing, details per card or for all cards, light/dark switch (sun/moon only), result summary with Clear button.
- Real upload and details tested on the owner's account.

## Known problems
- A card already in the list gets no new row, so its details are not applied (reported in the result).
- The owner's `test` list on Cardmarket holds leftover rows from tests; the Sabrina's Alakazam row has wrong values and should be deleted by hand.
- Not tested end to end from the new UI: a full upload with details.

## Git
Branch main, in sync with origin. Ignored and never to be committed: `chrome_profile/`, `browser_profile/`, `data/`, `debug/`, `node_modules/`.

## Checks (last run 2026-12-31, all pass)
AST parse, `ruff check --select F,E9`, `npm run lint`, `npm run build`.

## Next step
No open request. Ideas not approved: none; no BACKLOG.md or specs/ yet.
