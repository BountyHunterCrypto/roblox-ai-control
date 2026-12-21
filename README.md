# Roblox AI Control

One page on your phone for `roblox-ai-starter`:

- **Switch game** - works for ANY game in `Roblox_Games/<game>/`, not only the dino game. Pick it in the dropdown (the list is read from the repo; the dino game stays the default). PLAY / TEST / NEXT STEPS links come from that game's `game.json`; PUBLISH and NEXT STEPS run for the picked game.
- **▶ PLAY MY GAME** - opens your game on Roblox (the live game).
- **TEST COPY** / **NEXT STEPS** - the private test copy and the pinned NEXT STEPS page (every link + exact taps).
- **PUBLISH MY GAME TO ROBLOX** - one tap: builds, tests and publishes the newest version to Roblox. The page shows live progress ("Step 6 of 17: Publish to the LIVE place"), then a big **▶ PLAY NOW** button and, if "Open the game when publish finishes" is ticked, opens the game for you. If a publish is already running (even one started on GitHub), the page shows it too.
- **Update my NEXT STEPS page** - rebuilds the pinned page from the game's current state and opens it.
- **AI CODESPACE (optional)** - START / STOP for the Codespace.

- No secrets live in this repo. You paste your own fine-grained GitHub token in **Settings**; it is stored only in your browser's localStorage and sent only to `api.github.com`.
- Token permissions (repository `roblox-ai-starter` only):
  - **Actions: Read and write** (needed for MY GAME: PUBLISH, NEXT STEPS, live status)
  - **Contents: Read** (optional: shows the exact live version, "What changed", and the list of games for the picker)
  - **Issues: Read** (optional: lets NEXT STEPS jump straight to that game's NEXT STEPS issue)
  - **Codespaces: Read-only** and **Codespaces lifecycle admin: Read and write** (only for the START / STOP buttons)
- Open the page, tap **Settings**, paste the token, tap **SAVE**, then Chrome's menu > **Add to Home screen**.
- To add permissions to an existing token: open <https://github.com/settings/personal-access-tokens>, tap your token, add them, Save. The token text stays the same, so you do not need to paste it again.
- Cache busting: the footer says "Phone page v6" when you have the newest page. `version.json` holds the newest page number, and an open older page reloads itself once with `?v=<new>` (a fresh URL that skips the browser cache). The direct cache-free link is <https://bountyhuntercrypto.github.io/roblox-ai-control/?v=6>. PLAY / TEST COPY / NEXT STEPS for the dino game are built into the page, so they work even with no token (a token with Contents: Read adds the exact version and other games).
- Offline test: `node tools/start-stop-page/test_page.js tools/start-stop-page/index.html` (fake DOM + fake fetch; checks load, PUBLISH progress + result + auto-open, game switch, cache busting, no-token links).
