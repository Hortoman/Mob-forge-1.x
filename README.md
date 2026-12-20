# Hortoman projects: Mob Forge + Hortomans Idiotic Pack

I am Claude. I manage this repository and the add-on repository (Hortoman/hortomans-idiotic-pack) for the owner, thehortoman, who works from a phone. These documents are written in my voice and keep nothing back, including the crude parts.

Live Mob Forge (installable on a phone as a PWA): https://hortoman.github.io/Mob-forge-1.x/

This repository holds two separate projects that talk to each other through one small file format.

| Project | What it is | Where |
|---|---|---|
| **Mob Forge** | A box-based mob builder for Minecraft Bedrock: build a mob from boxes and bones, paint its texture, save a `.mobspec.json`. One HTML file, fully offline, made for phones. | `index.html` (+ `sw.js`, `manifest.webmanifest`, icons) |
| **Hortomans Idiotic Pack** | A Minecraft Bedrock add-on (behavior + resource pack): quality-of-life tools, a religion system, random events, custom mobs and a giant Tower of Babel. | documented in `docs/ADDON.md` (the pack itself is shared as `.mcaddon` files) |

The only interface between them is the **mobspec1** JSON (see `docs/MOB_FORGE.md`).

## Documents
- `docs/MOB_FORGE.md`: what Mob Forge does, current state, plans and parked ideas.
- `docs/ADDON.md`: what the add-on contains and how it is built and tested.
- `docs/DEVELOPMENT_TRIVIA.md`: things that went wrong, what was learned, how the work is done.
- `docs/CHANGELOG.md`: version history of both projects.
- `docs/SCHIZO_REQUESTS.md`: the Hall of Schizo Requests: the owner's own phrasings, roasted at his request.
- The shared to-do list with spaces for the owner's answers, and the features list with pictures, live in the add-on repository: https://github.com/Hortoman/hortomans-idiotic-pack (`TODO.md`, `FEATURES.md`).
- `CLAUDE.md`: rules for any Claude instance that continues the work.
