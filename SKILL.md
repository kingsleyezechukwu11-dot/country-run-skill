---
name: country-run
description: Build a 3D endless-runner browser game like Country Run (a zombie runner down a London street at night) with Three.js, step by step. Use when someone asks to make a runner game, a lane-runner, an endless runner, a "Subway Surfers style" or "Temple Run style" 3D game, or says "build me a game like Country Run". Covers the first playable version, free Sketchfab models, Mixamo animations, rules and levels, fixing bugs, sound made in code, and putting it online with Cloudflare.
---

# Country Run: build a 3D endless runner

I built Country Run with Claude Code: a zombie runner down a London street at night, made with Three.js, more than fifty free Sketchfab models, a Mixamo run, and music made in code. This skill is the recipe. Follow the steps in order. Build one thing at a time and let the person play it before moving on.

## How to work with the person
- **First, get them set up.** They switch the Claude app to Claude Code (the </> icon at the top left) and choose an empty folder for the game (for example Documents/my-runner) with the folder picker under the message box. Everything you make or download goes in there.
- **They are the director, you are the builder.** Ask what their game is about (place, mood, hero, enemies) if they haven't said. Then build.
- **One rule at a time.** Add one feature, open the game, and let them play it. Change the next thing only after they say it feels right.
- **When something breaks**, ask for a screenshot and an exact description ("the car on the left floats above the road"), not "it's broken".
- Say in plain words what you changed and what they should try.

## Step 1 · The first playable version (grey boxes)
- Make `index.html` and `game.js` with Three.js from a CDN (an import map is fine). Nothing to install.
- The world runs toward a runner who stays near the origin. This is the "treadmill": spawn street pieces and obstacles ahead, move them toward the camera, and recycle them once they are behind.
- **Three lanes** at x = -LANE, 0 and +LANE (LANE ≈ 1.9–3). Steering eases the runner toward the target lane.
- **Controls:**
  - arrows or WASD;
  - swipe on touch: left/right changes lane, up jumps, down slides;
  - jumping is simple gravity (vy, then fall); sliding lowers the hit box for about 0.8 s.
- A 3-2-1 countdown, then RUN!. Speed rises slowly.
- HUD: score, coins, level. A game-over card with Run Again.
- Use grey boxes and a capsule runner first. `starter/index.html` is an example of what this looks like.

## Step 2 · Real 3D models from Sketchfab
- The person downloads **GLB** files from sketchfab.com: search, switch on **Downloadable**, then Download 3D Model → GLB. They put the files in `models/`.
- **Offer to fetch the models yourself** if you have a browser tool:
  1. Open Sketchfab, search, and filter to Downloadable (CC BY or CC0).
  2. Show the person numbered options with thumbnails, and let them pick.
  3. Download the GLB files straight into `models/` and add each one to CREDITS.txt.
  4. Let the person do the sign-in and press the Download button when the site needs a human. Never handle their password.
  The same works for Mixamo animations.
- **Load them with GLTFLoader.** Normalise every model: measure it with `Box3.setFromObject`, scale it to a target height (a person about 1.8 m, a car about 1.5 m, a house about 8–12 m), and stand it on the ground (min y = 0). Models from different makers arrive at wildly different sizes.
- **Slim heavy models** (meshoptimizer or gltf-transform: simplify, compress textures) so phones stay smooth. Reuse geometry with instancing for repeated things (lamps, bins, coins).
- **Licences:** most free models are **CC BY**. Keep a `CREDITS.txt` (file, title, author, licence, URL) and show credits in the game. CC0 needs no credit; skip anything with no download licence.
- **Build the street from parts:** houses on both sides, lamps, props and trees. Keep spawning ahead and dropping behind.

## Step 3 · Make the runner move (Mixamo)
- A T-pose character needs a skeleton and animations. On mixamo.com (free, with an Adobe account) the person uploads the character (FBX or OBJ), Mixamo auto-rigs it, and they download **Running**, **Jump** and **Slide** (FBX).
- **Convert FBX to GLB** (Blender's command-line export, or FBX2glTF), or load FBX directly with FBXLoader.
- **Retarget** if the clips come from another rig: map bone names, stripping the `mixamorig:` prefix.
- Play the clips with `AnimationMixer`: running loops; jump and slide play once. Always `crossFadeTo` between clips (about 0.15–0.25 s). Smooth blending is the difference between a puppet and a person.

## Step 4 · Rules, one at a time
Every rule is one sentence. Typical rules, added in this order:
1. Burnt-out cars block a lane: change lanes.
2. Police tape across a lane: jump (you're safe only when your feet are above the tape).
3. Scaffolding across the road: slide under it.
4. Zombies walk toward you: change lanes. Some lurch toward your lane until the last few metres.
5. Coins in lines. A golden box gives 20 seconds unstoppable: smash through everything, a glow, a banner.
6. **Levels:** each level is a stretch of distance. Rows of obstacles come closer, but never closer than about a second apart. Later levels add new things: from level 4, jump onto bus roofs; from level 5, zombie cars drive at you; then rain.

**Hit tests:** check the forward distance and the side distance in the runner's own frame. Give each obstacle kind its own test (jump height for tape, slide state for scaffolding, lane for cars). Keep spawn rows fair: always leave one lane open, and keep crossroads clear.

## Step 5 · When it breaks
Ask for a screenshot plus the exact symptom. Common fixes:
- **A model renders white or pale:** missing textures or the KHR_materials_pbrSpecularGlossiness extension. Map its diffuse texture to the material's `map`.
- **A model floats or sinks:** recompute its bounding box after scaling and set y so min y = 0.
- **A model is huge or tiny:** normalise its size (Step 2).
- **Slow on phones:**
  - cap the pixel ratio at about 1.5 and step it down when frames run long;
  - simplify meshes and use instancing;
  - cull far objects;
  - keep the number of lights low;
  - spawn at most one obstacle row per frame.
- **Memory grows over time:** dispose of geometries, materials and textures you drop; reuse pools.

## Step 6 · Make it feel good
- **Sound made in code** with the Web Audio API, so there are no files to find. Country Run's tune is A minor at 124 BPM (Am F C G), with:
  - a kick and a clap;
  - hi-hats;
  - a sawtooth bass;
  - a square-wave arpeggio and a lead hook.
  The sound effects are synthesised too: a coin chime, a crash, a whoosh, and rain made from filtered noise. Schedule notes slightly ahead with `ctx.currentTime`.
- **Reasons to come back:** coins and gems, a shop (runners, outfits), daily missions ("Slide under 5 scaffolds"), a daily reward and checkpoints.

## Step 7 · Put it online
- Deploy as a **Cloudflare Worker** with static assets (`wrangler deploy`). The free plan is enough to start. The person signs in when wrangler asks, and you give them the link.
- **Accounts (optional):** a Worker API plus a D1 database (users, save data). Google sign-in through the Worker. Save coins and levels to the cloud.
- **Phone app (optional):** wrap it with Capacitor for iOS or Android (TestFlight for iPhone testing).
- Never deploy or publish anything unless the person says to.

## Prompts
`prompts/` holds the step-by-step prompts the person can paste in, one per step. `reference/` holds the asset, licence and troubleshooting notes.
