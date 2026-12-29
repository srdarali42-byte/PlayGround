# PlayGround

<!-- omgithub:readme:start -->
## 🚀 Build, play, and remix with OMGithub

**Created using [OMGithub.com](https://go.ondev.store/).**

[![OMGithub](https://img.shields.io/badge/OMGithub-Open%20project-orange?style=for-the-badge)](https://go.ondev.store/srdarali42-byte/PlayGround)
[![GitHub](https://img.shields.io/badge/GitHub-Source-181717?logo=github&style=for-the-badge)](https://github.com/srdarali42-byte/PlayGround)

- 🎮 [Open the project](https://go.ondev.store/srdarali42-byte/PlayGround).
- ✨ [Remix this project](https://go.ondev.store/srdarali42-byte/PlayGround?remix=1).
- 💻 [Explore the source](https://github.com/srdarali42-byte/PlayGround).
- 🛠️ [Check build runs](https://github.com/srdarali42-byte/PlayGround/actions).
- 🐛 [Report an issue](https://github.com/srdarali42-byte/PlayGround/issues).
- 👤 [Explore the creator's projects](https://go.ondev.store/srdarali42-byte).
- 🌍 [Create with OMGithub](https://go.ondev.store/).
<!-- omgithub:readme:end -->

## Rooftop Rumble prototype

A local split-screen Three.js arena game is in `index.html`. It supports 1-vs-1 and two-player co-op vs an AI team, Easy/Medium/Hard AI, weapon pickups (pistol, rifle, shotgun), ammo and reloads, health, knockouts, respawning, first-to-10 scoring, pause/restart, generated sound effects, and two gamepads.

### Run it

1. Make sure Node.js or Python 3 is installed and you have an internet connection (Three.js loads from a CDN).
2. In this folder, run `python3 -m http.server 3002` (or `npx serve .`).
3. Open [http://localhost:3002](http://localhost:3002) in a browser.
4. Choose **Local 1 vs 1** or **2 players vs AI team**, set AI difficulty if desired, then start. Use **Esc** to pause; the match screen lets you resume and the end screen lets you replay.

Controls: Player 1 uses **WASD**, **Q/E**, **Space**, **R** to reload. Player 2 uses **arrow keys**, **comma/period**, **Enter**, **/** to reload. Two connected gamepads use the left stick to move, right stick horizontally to turn, A or right trigger to fire, and X to reload. Pick up glowing weapon tokens to switch to rifles or shotguns; ammunition and reserve ammo are shown in each HUD.

The game is local only, uses CDN-hosted Three.js, and has no blood or external art assets. In team mode, both human players fight two AI opponents; the selected difficulty changes AI aim and firing behavior.
