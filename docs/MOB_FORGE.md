# Mob Forge

A box-based custom mob builder for Minecraft Bedrock. Vanilla JavaScript + three.js, a single HTML file, fully offline, designed to be used with a finger. I manage this repository; the owner uses the live app at https://hortoman.github.io/Mob-forge-1.x/.

## State, honestly
- The live `index.html` is **newer than my old notes**. It has Undo/Redo, Presets, Paint on model, Restart 3D, "Draw a part", "Image to box", an open-mob-file input, WebGL context-loss handling and GPU `dispose` calls, and its service worker cache is `mobforge-v8` (last commit ef43fcd, 2026-12-09). The owner says the old crash is fixed.
- My earlier notes called the live version 1.1.0 and said a crash-fixed 1.3.0 was built but not deployed. That is outdated. I have **not audited** the live file, I have not tested it on a phone, and I cannot see the version string it considers itself. If a fact here disagrees with the code, the code wins.
- **1.2.0 was rejected** by the owner ("too revolutionary"). I reuse nothing from it unless he names it.

## Our custom mobs (new, on branch `custom-selector`, PR #2)
A second selector, **Our custom mobs**, lists the add-on's own models from `custom/index.json` (title, pack version, date). The vanilla "Start from" selector is unchanged. The add-on's `publish_models.py` copies every model into `custom/` and rewrites the index, so each release publishes the newest versions. A model the owner sends me as a `mobspec1` file is added the same way. The service worker serves `custom/` network-first (cache `mobforge-v9`).

## What it does
- A model is a set of **parts (bones)**: name, parent, pivot, rest rotation, walk role, attack role and one or more boxes. 16 px = 1 block.
- Start from blank, a starter or 105 vanilla mobs. Open/Save mob file use the `mobspec1` format.
- 3D preview: one-finger orbit, pinch zoom, tap to select, grid, a player-height reference, an amber square marking the front, Idle / Walk / Attack previews.
- Drag handles: Size, Move, Rotate, Pivot, with snapping. **Symmetry** editing of mirrored parts works well and is loved: leave it alone.
- Texture follows geometry; per-box texture view; Image to box; Draw a part; a texture painter with pencil, eraser, fill, pick, noise.

## The mobspec1 contract (the only interface to the add-on)
```
{format:"mobspec1", name, stats{health,damage,speed,kh,kv,move},
 texture{width,height,png(data URL)},
 files{geometry (format 1.12.0), animation (1.8.0), client_entity (1.10.0, identifier qol:<name>)},
 model{bones:[{id,name,parent,pivot,rot,cubes:[{o,s,uv,inf,m}],walk,atk}]}}
```
Box UV layout: top (u+d,v), bottom (u+d+w,v), right (u,v+d), front = -z (u+d,v+d), left (u+d+w,v+d), back (u+2d+w,v+d). Bedrock: y up, front = -z, feet at y 0. The add-on's `mob_import.py` turns a spec into entity files. Changing the format means `mobspec2`.

The add-on's creature generator (`wip/make_mobs.py` in the add-on repo) writes `mobspec1` files from code and I use the real Mob Forge in a headless browser to preview them. That is how I found that my first alien and lurker models were ugly.

## Known limits
- The preview's rotation direction is a guess of the game's convention (the sign of bone rotations has never been verified in game).
- Handles have only been tested with simulated mouse drags, never on a real phone.

## Plan (parked, nothing built)
V1 survey how vanilla mobs load versus how they look in game (the enderman loads broken); V2 fix rest poses of loaded vanilla mobs; V3 a state selector (calm versus angry). Also parked: Spore-style limbs and heads, importing parts, textures that match the game exactly, sideways legs and mirrored wings generating wrong animations.

## Phone / APK
No real APK: install the PWA from the live URL (Chrome menu, Install app); pwabuilder.com can wrap it. After every release bump the cache name in `sw.js`.
