# Roblox AI Control

A one-page phone app for `roblox-ai-starter`:

- **PUBLISH MY GAME TO ROBLOX** - one tap: builds, tests and publishes the game to Roblox, then opens your NEXT STEPS page.
- **NEXT STEPS - WHAT DO I DO NOW?** - one page with every link and the exact taps you must do in Creator Hub, in order.
- **OPEN MY NEXT STEPS PAGE** - the pinned GitHub issue that is updated on every run.
- **START / STOP** - turns the `roblox-ai-starter` Codespace on and off (optional).

- No secrets live in this repo. You paste your own fine-grained GitHub token in **Settings**; it is stored only in your browser's localStorage and sent only to `api.github.com`.
- Token permissions (repository `roblox-ai-starter` only):
  - **Actions: Read and write** (needed for PUBLISH and NEXT STEPS)
  - **Codespaces: Read-only** and **Codespaces lifecycle admin: Read and write** (only for the START / STOP buttons)
- Open the page, tap **Settings**, paste the token, tap **SAVE**, then Chrome's menu > **Add to Home screen**.
- To add Actions to an existing token: open <https://github.com/settings/personal-access-tokens>, tap your token, add **Actions: Read and write**, Save. The token text stays the same, so you do not need to paste it again.
