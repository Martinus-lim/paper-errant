## Tools
Claude Code with Claude Opus 5.6 and Claude Fable 5.2. A three-agent team (dev, design, QA) ran as sub-agents under one orchestrating session: Fable 5.2 did the design phase (rules, prototype simulation, art direction, module contract), and Opus 5.6 built the game, ran QA and made the fixes. There was no Node on the machine, so the build is a small Python script, pure game logic ran in `jsc`, and browser tests ran in headless Chrome. The result is one HTML file using Canvas 2D and Web Audio, with no libraries, images, fonts or audio files. The only external tag is the Forkomos save script.

## Concept
PAPER ERRANT is a bright, low-poly medieval puzzle flyer. You are a knight's oath folded into a paper plane, and you deliver a letter as far as the wind will take you. A paper plane cannot climb by itself, so every room asks one question: how do you link these winds into a path to the exit? Each room fits on one fixed screen. Runs are short and roguelite, and falling is the only way to fail.

## Ideas
- Wind is the level. Updrafts, tailwinds, headwind curtains and downdrafts are drawn from the same function that pushes the plane, so what you see is what happens.
- One button changes the world. A dash crosses walls of wind and also strikes devices: bellows blow, weather vanes turn a stream by 90 degrees, windmills start, bells open shutters or move the fire to the next chimney.
- Combo is fuel. Each new wind, ring, device or unseen pass adds to the combo and refills a dash. Every link counts once per attempt, so it cannot be farmed.
- Stealth without a button. Hawks and archers show their view cone; clouds, unfurled banners and smoke hide you.
- Folds change how you fly: slip through thin walls, bounce off devices, sling out of a wind, turn rings into updrafts. Some come in pairs.
- After the ending, each lap of the Long Road adds one visible rule, such as breathing fires, an extra hawk or a storm.

## Game flow
Title → four guided rooms that freeze at the right moment until you press the key shown → five rooms in each of three regions → a fold choice after the second room and every third room after that → a stamp for each new room → ending at 15 stamps → the Long Road. A fall refolds the plane at the start of the same room; the run ends when no spare paper is left. Seals buy permanent upgrades, opened regions can be used as starting points, and the leaderboard receives one score per run.

## Implementation tips
- Keep a pure, seeded, fixed-step simulation (60 ticks per second) with no DOM or clock, and let bots with reaction delay and aim error fly hundreds of runs before drawing anything.
- Write a literal bot that does only what the hint text says. Ours failed the first two rooms: skilled bots knew a left-right trick that the text never mentioned. We changed the physics so that the hint became true.
- Teach timing by freezing time. A text hint says what to press but not when, and a real player still got stuck on room 1-4. Now the world stops at the exact state where the key matters, and pressing it runs that very input. Letting go of a hold freezes again, and a correct key held early is accepted after half a second.
- Write lazy bots too. Test every room against a grid of one held direction plus two dash times, and fail the build if any room falls. Repeat it with every pair of upgrades: two harmless folds together reopened a shortcut.
- Let each bot attempt run until the plane really falls or exits. Ending the check early hid real holes.
- Give hovering a short budget outside the wind and show it. Unlimited hovering turned puzzles into waiting.
- Never add a visual angle to a smoothed value each frame. Keep the heading and the tilt apart and add them only when drawing, or the pose will depend on the refresh rate.
- Bank rewards on the tick that decides the result, so every way of leaving a run settles exactly once.
- Set the first keyboard focus of each screen on purpose and test it. Adding a pause button silently stole Enter from the fold cards.
- Save impact frames for decisive hits and space them out by several seconds, or they stop meaning anything.
- On small screens, check that hint bands never cover devices, and on very large windows scale the text along with the room.
