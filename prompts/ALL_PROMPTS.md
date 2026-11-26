# Build a 3D Game with Claude Code: every prompt, step by step

Paste these into Claude Code one at a time, in an empty folder. Play the game after each one before you move on.

## Step 1 · The first version
1. Download the Claude app from claude.com and open it. That's the normal Claude: you type, it answers.
2. At the top left, click the **</>** icon to switch to **Claude Code**. Claude Code needs a paid plan; Pro is the cheapest.
3. Make an empty folder for your game. In Finder: Documents → right-click → **New Folder** → name it `my-runner`.
4. In Claude Code, use the folder picker under the message box: **Choose a folder** → Documents → `my-runner` → **Open**. Everything Claude Code makes or downloads lands in that folder.
5. Paste this:
```
Build me a 3D endless runner game that plays in the web browser, using Three.js.

The world: a London street at night in autumn. Brick terraced houses on both sides, street lamps glowing, fallen leaves on the road, double yellow lines. The street goes on forever: keep building new street in front of the runner and removing what is behind.

The runner: a character seen from behind. Three lanes. Arrow keys or swipe left/right to change lanes, up to jump, down to slide.

Things in the way: burnt-out cars (change lanes), police tape (jump over it), scaffolding (slide under it), zombies walking toward you (change lanes). Coins to collect. A 3-2-1 countdown and RUN! at the start, the speed slowly rising, a score and a coin counter, and a game-over card with Run Again.

Use simple grey placeholder shapes for now so I can play straight away. Make it run smoothly on a phone. When it works, open it so I can play it.
```

## Step 2 · The 3D models (Sketchfab)
Get the models first:
1. Go to sketchfab.com and make a free account.
2. Search (for example "zombie"), switch on **Downloadable**, open a model, then Download 3D Model → **GLB**.
3. Check the licence. CC BY means you must credit the maker.

Put the files in a folder called `models` inside your project, then paste:
```
I put new models in the models folder. Use the houses for the street, the cars as obstacles and the zombie as the enemy. Make them all the right size, standing on the ground. Make them light enough to run smoothly on a phone. Then make a CREDITS.txt with each model's name, author, licence and link, and show the credits in the game.
```

**The shortcut:** let Claude Code do the downloading. It opens Sketchfab in its own browser, searches, and shows you the options. You pick, and it downloads them into `models`. You only sign in and press the download button when it asks:
```
Find me free zombie, car and house models on Sketchfab (Downloadable only, CC BY or CC0). Show me the options with pictures, numbered. I'll pick the ones I like, then download them into the models folder and add each one to CREDITS.txt.
```

## Step 3 · Make the runner move (Mixamo)
Get the moves first:
1. Go to mixamo.com (free, with an Adobe account).
2. Upload your runner, and Mixamo adds the skeleton.
3. Download Running, Jump and Slide (FBX) into `models`.

Or let Claude Code fetch them:
```
Open Mixamo, upload my runner, and get Running, Jump and Slide animations into the models folder. Tell me when I need to sign in or press Download.
```
Then paste:
```
I put Mixamo animations in the models folder (FBX). Turn them into GLB if needed and use them for the runner. Run all the time. Jump when I swipe up, slide when I swipe down, and blend between them smoothly.
```

## Step 4 · The rules (one at a time)
Paste one, play it, then paste the next:
```
Police tape: I can only get past it by jumping over it.
```
```
Scaffolding across the road: I have to slide under it.
```
```
Zombies walk toward me: I change lanes to get past. Some of them lurch toward my lane until the last few metres.
```
```
Add a golden box. When I grab it I'm unstoppable for 20 seconds: I glow and smash straight through everything.
```
```
Add levels. Each level gets a little harder. From level 4, I can jump up onto the roofs of broken-down buses. From level 5, zombie cars drive at me. Then add rain.
```

## Step 5 · When something breaks
Take a screenshot and paste it in with an exact description:
```
[paste screenshot] The car on the left is floating above the road. Put it back on the ground.
```
```
The zombie shows up white with no colours. Fix its textures.
```
```
The game is slow on my phone. Make it run smoothly without making it look worse.
```

## Step 6 · Make it feel good
```
Make the music and the sound effects in code with the Web Audio API, with an energetic beat: a catchy game tune, a coin chime, a crash when I lose, and rain when it rains.
```
```
Add coins I can spend in a shop with different runners to choose from, daily missions like "Slide under 5 scaffolds", and a reward every day.
```

## Step 7 · Put it online
```
Put my game online with Cloudflare (free plan). Walk me through it step by step and tell me when I need to sign in. At the end, give me the link.
```
Optional:
```
Add player accounts so coins and levels are saved, with sign up, log in and Google sign-in.
```

---
Made by Kingsley. Country Run is live at london-street.londonrun.workers.dev.
