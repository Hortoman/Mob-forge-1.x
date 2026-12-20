# Mob Forge

A box-based custom mob builder for Minecraft Bedrock. Vanilla JavaScript + three.js r128, a single HTML file, fully offline, designed to be used with a finger.

## What it does (version 1.1.0, the version live in this repository)
- A model is a set of **parts (bones)**. Each part has a name, a parent, a pivot, a rest rotation, a walk role, an attack role and one or more boxes. Everything has numeric inputs (16 px = 1 block).
- **Start from**: blank, a rock-slime starter or 105 vanilla mobs. **Open / Save mob file** use the `mobspec1` format.
- **3D preview**: one-finger orbit, pinch zoom, tap to select, re-centre, 1-block grid, a player-height reference box, an amber square marking the mob's front. Idle / Walk / Attack animation preview.
- **Drag handles** (while idle): Size (6 face handles), Move, Rotate (3 rings) and Pivot, with snapping.
- **Symmetry**: mirrored parts are detected and edited together. This works well and is loved: leave it alone.
- **Texture follows geometry**: resizing re-samples painted faces, free texture spots are found automatically, "Auto-layout UVs" repacks on demand.
- **Per-box texture view**, **Image -> box**, **Draw a part** (draw an outline, same-colour cells merge into boxes).
- **Texture painter**: pencil, eraser, fill, pick, noise, fill box, UV outlines.
- Roles: walk (legs, arms, head, bob, wings, tail) and attack (arms, lunge, headbutt, slam), plus stats (health, damage, speed, knockback, move type).

Known limits: no undo/redo; the rotation direction in the preview is a guess of the game's convention (unverified in game); the handles were only tested with simulated mouse drags, never on a real phone.

## The mobspec1 contract (interface to the add-on)
```
{format:"mobspec1", name, stats{health,damage,speed,kh,kv,move},
 texture{width,height,png(data URL)},
 files{geometry (format 1.12.0), animation (1.8.0), client_entity (1.10.0, identifier qol:<name>)},
 model{bones:[{id,name,parent,pivot,rot,cubes:[{o,s,uv,inf,m}],walk,atk}]}}
```
The add-on's converter (`mob_import.py`, inside the add-on) turns this file into entity files. Changing the format means bumping to `mobspec2`.

## History and state
- **1.1.0**: the original, live here, used a lot and satisfactory.
- **1.2.0**: rejected by the owner. Nothing from it is to be reused.
- **1.3.0** (built, **not deployed here**): fixes a crash where the browser blocked WebGL while resizing a part. Cause: every pointer-move during a drag rebuilt all GPU buffers without freeing them (a 200-move drag left 12,338 buffers in 1.1.0 versus a flat 68 after the fix), plus WebGL context-loss recovery. Tested headlessly only. Deploying it replaces `index.html` and bumps the service-worker cache name.

## Plan, small and parked (nothing built)
1. **V1** survey how vanilla mobs load versus how they look in game (the enderman loads broken).
2. **V2** fix the rest poses of the loaded vanilla mobs.
3. **V3** a state selector (for example calm versus angry enderman) so the preview matches the game.
Parked for later: Spore-style creature parts (hinged two-bone limbs, jawed heads, perfectly symmetric limb pairs), importing parts from other models, textures that match the game exactly, sideways legs / mirrored wings generating wrong animations.

## Phone / APK
There is no real APK. Best option: the installable PWA at the live URL (Chrome menu -> Install app). A real APK can be made by giving the hosted URL to pwabuilder.com. After every release, bump the cache name in `sw.js` so phones fetch the new version.
