# Project state
Last updated: 2026-12-30, Claude (from the project's chat history, README and git log)

## What it is
Local app (Flask + React + Playwright) that adds Pokemon cards in bulk to a Cardmarket Wants List. Public repo. This folder is the real project, not the old copy under Projects/Scripts.

## How the owner wants to work here
- Do not push until asked.
- README short, following the real flow.

## Decisions (and why)
- Paste or autocomplete names, matched against Cardmarket's public catalogue (TCGdex names did not match).
- A real Chrome is used because Cloudflare blocked the automated browser.
- The user logs in by hand, then clicks 'I'm logged in'.
- At most 150 entries per run; list name max 30 characters.
- The official API is not used.

## Done and working
- Upload tested on the real account; card details (condition, language, flags, buy price) through Bulk modification; light/dark theme.

## In progress / known problems
- Cardmarket's bulk form remembers old values: the app clears it before every change.
- Login profile, catalogue cache and debug images are git-ignored and must stay so.

## Next step
No open request.
