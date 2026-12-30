# VOLTAGE 🏐
### OWN THE COURT.

VOLTAGE is a 3D arcade volleyball game built for fast rallies, expressive characters, tactical team play, and competitive matches.

**Live game:** [Play VOLTAGE](https://azizulmaher.github.io/VOLTAGE/voltage.html)

---

## Features

### Volleyball gameplay
- Real-time 3D volleyball matches.
- Serving, bumping, setting, spiking, blocking, and diving.
- Chargeable jumps, jumpsets, and quick attacks.
- Contact-timing feedback and ball-speed indicators.
- Teammate and opponent AI.
- Rally scoring, rotations, and standard three-touch play.

### Characters and roles
- 15 selectable characters.
- Six gameplay stats: Spike Power, Set Control, Block Strength, Movement Speed, Serve Power, and Jump Height.
- Six player roles with distinct strengths and trade-offs.
- Character-specific movement, action, and celebration animations.

### Abilities and Flow
- Character abilities, including Boom Jump, Power Smash, Iron Wall, Flash Step, Thunder Serve, and Perfect Touch.
- Flow/Awakening system with a temporary performance boost.
- Gameplay feedback and effects for ability activation.

### Arenas
- Dreamscape
- Jade Sanctuary
- Frozen Summit
- Tropical Paradise
- Grand Championship

### Game modes
- Quick Match
- Practice
- Tournament
- Training Challenges
- Custom Matches, with configurable teams, characters, rules, maps, difficulty, and modifiers.

### Presentation and options
- Multiple graphics presets and performance settings.
- Lighting, visual effects, and rendering optimisations.
- Original music and map-specific soundtracks.
- Volleyball, character, and ability sound effects.
- Adjustable audio settings.

---

## Online multiplayer

VOLTAGE Online uses a separate Node.js WebSocket server. The game client is hosted as a static page on GitHub Pages; the server runs separately on Render.

### Current online architecture
- Private rooms with room codes.
- Server-authoritative match simulation.
- Client prediction and remote-player interpolation.
- Reconnection support and AI takeover when a player disconnects.
- Stage 26B server support for 1v1, 2v1, and 2v2 rooms, with AI filling unoccupied positions.

**Deployment note:** The Stage 26B server is deployed separately. The Stage 26B experimental client is not the same file as the live `voltage.html`; publish the matching client build before describing Stage 26B multiplayer as available on the public game page.

### Online services
- Game client: GitHub Pages
- WebSocket server: Render
- Server health: [VOLTAGE server health](https://voltage-online-server.onrender.com/health)

---

## Technology

- JavaScript (ES modules)
- Three.js
- HTML5 and CSS
- Node.js and WebSocket for online services
- GitHub Pages for the static game client
- Render for the online server

---

## Repository

This repository contains the browser game and its release HTML.

- `voltage.html` — public game page.
- `backups/` — preserved release backups.
- Stage development and experimental builds are kept separate from the public release until they are ready to publish.

For the online backend, see the [VOLTAGE Online Server repository](https://github.com/azizulmaher/VOLTAGE-ONLINE-SERVER).

---

## Project status

VOLTAGE's core offline game is complete through Stage 21. Online development has progressed through the Stage 26B server, including 2v2 room support and compatibility with legacy 1v1 clients. Experimental client builds are tested separately before being promoted to the public game.

---

**VOLTAGE — OWN THE COURT.**
