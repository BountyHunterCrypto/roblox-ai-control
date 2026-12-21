# Roblox AI Control

One page on your phone for `roblox-ai-starter`:

- **Switch game** - works for ANY game in `Roblox_Games/<game>/`, not only the dino game. Pick it in the dropdown (the list is read from the repo; the dino game stays the default). PLAY / TEST / NEXT STEPS links come from that game's `game.json`; PUBLISH and NEXT STEPS run for the picked game.
- **▶ PLAY MY GAME** - opens your game on Roblox (the live game).
- **TEST COPY** / **NEXT STEPS** - the private test copy and the pinned NEXT STEPS page (every link + exact taps).
- **PUBLISH MY GAME TO ROBLOX** - one tap: builds, tests and publishes the newest version to Roblox. The page shows live progress ("Step 6 of 17: Publish to the LIVE place"), then a big **▶ PLAY NOW** button and, if "Open the game when publish finishes" is ticked, opens the game for you. If a publish is already running (even one started on GitHub), the page shows it too.
- **Update my NEXT STEPS page** - rebuilds the pinned page from the game's current state and opens it.
- **AI CODESPACE (optional)** - ▶ START THE AI / ■ STOP with **live feedback**:
  - **WHAT'S HAPPENING** log: every step with a timestamp (token checked, START sent, GitHub's answer + HTTP code, Codespace state changes Queued → Starting → RUNNING, how long it took, when the AI inside reported ready). Errors are written there too, in red.
  - **AI inside: READY ✓** line: a tiny heartbeat from inside the Codespace (`scripts/ai-heartbeat.sh`, sent to the public ntfy.sh topic `roblox-ai-075b882da8486e2b` every 60 s; no secrets in it — only ready / starting / nokey + the model id + Codespace name). It tells you the AI is really up and which model it picked, or exactly what is wrong ("GEMINI_API_KEY is missing as a Codespaces secret", "heartbeat stopped", "still starting").
  - **SETUP CHECKLIST**: one tap checks the token, `Actions`, `Contents`, `Codespaces` permissions, the Codespace state and the AI heartbeat, each with the exact fix and link when something is missing.
  - **HOW TO SET IT UP**: the full walkthrough with links (see below).

## Setup (everything is free)

**1) GitHub token** - lets the page publish your game and start / stop the AI.
Create a fine-grained token at <https://github.com/settings/personal-access-tokens/new> (repository access: only `BountyHunterCrypto/roblox-ai-starter`) with:
- **Actions: Read and write** (needed for MY GAME: PUBLISH, NEXT STEPS, live status)
- **Contents: Read-only** (recommended: exact live version, "What changed", game list, PLAY / TEST links for every game)
- **Issues: Read-only** (optional: NEXT STEPS jumps straight to that game's issue)
- **Codespaces: Read-only** and **Codespaces lifecycle admin: Read and write** (needed for the AI CODESPACE box: status + START / STOP)

Copy the `github_pat_…` token, open the page, tap **Settings**, paste it, tap **SAVE** (stored only in this browser's localStorage; sent only to `api.github.com`). Then Chrome's menu > **Add to Home screen**.
To add permissions to an existing token: open <https://github.com/settings/personal-access-tokens>, tap your token, add them, Save. The token text stays the same, so you do not need to paste it again.

**2) Free AI key inside the Codespace: `GEMINI_API_KEY`** - this is a **Codespaces secret**, not an Actions secret.
- Get a free key at <https://aistudio.google.com/apikey> (Google account, "Create API key", no credit card, do not enable billing). Extra keys can be added as `GEMINI_API_KEY_2` … `GEMINI_API_KEY_10` (one per new Google Cloud project).
- Add it at <https://github.com/settings/codespaces> → **New secret** → name exactly `GEMINI_API_KEY` → repository access `BountyHunterCrypto/roblox-ai-starter` → **Add secret**.
- A Codespace reads secrets only when it starts: if it is already RUNNING, tap ■ STOP then ▶ START (or run `bash scripts/pick-model.sh` in the OPEN EDITOR terminal).

**3) Opening the AI**: the link (`https://<codespace>-4097.app.github.dev`) is a private Codespace port. The phone browser must be signed in to GitHub as `BountyHunterCrypto` (if a GitHub sign-in page appears, sign in and it continues to the AI). Wait for **AI inside: READY ✓** (10–60 s after RUNNING) before tapping OPEN THE AI.

**4) Free hours**: GitHub Free includes 120 core-hours + 15 GB storage per month (this 2-core Codespace ≈ 60 hours/month). It stops itself after 30 minutes idle; tap ■ STOP when done. Usage: <https://github.com/settings/billing>.

## Notes

- No secrets live in this repo. The ntfy topic is public and random, and the heartbeat carries no secrets; anyone who knows the topic could post to it (worst case: a fake status line in the box).
- Cache busting: the footer says "Phone page v7" when you have the newest page. `version.json` holds the newest page number, and an open older page reloads itself once with `?v=<new>` (a fresh URL that skips the browser cache). The direct cache-free link is <https://bountyhuntercrypto.github.io/roblox-ai-control/?v=7>. PLAY / TEST COPY / NEXT STEPS for the dino game are built into the page, so they work even with no token (a token with Contents: Read adds the exact version and other games).
- Offline test: `node tools/start-stop-page/test_page.js tools/start-stop-page/index.html` (fake DOM + fake fetch; checks load, PUBLISH progress + result + auto-open, game switch, AI START → log → RUNNING → heartbeat READY, nokey heartbeat message, 403 permission message, cache busting, no-token links).
