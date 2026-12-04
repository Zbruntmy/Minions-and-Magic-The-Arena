# Notes for build sessions

- The whole game is one self-contained file: `index.html`. Balance data sits at the top (`CONFIG`, `UPGRADES`, `MASTERIES`, `MUTATIONS`, `SHOP`, `WAGERS`, `BOONS`, `PERKS`); the engine is below the "ENGINE" banner.
- Keep balance values in those data blocks so the owner can tune them by hand. Comment new knobs in plain English.
- Save data lives in `localStorage` under `mmArena.save.v1`. Any new save field must go through `sanitizeSave` so old saves and pasted save codes keep loading.
- Before each commit: syntax-check the extracted script with `node --check`, then run a headless Playwright pass (start a run, use the dev keys to reach bosses, force new cards or mutations through `page.evaluate`, check for page errors). Also check touch controls when input code changes.
- Each shipped build bumps the version in the `<title>`, the header comment and the title screen, gets a `CHANGELOG.md` entry, and one commit named for the version.
- The design document is the "M&M Arena Design Sheet" Google Sheet. Update its Status columns when a planned item ships.
