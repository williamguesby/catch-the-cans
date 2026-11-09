# Water Quest

Water Quest is a small, original side-scrolling platform game. Guide a village water carrier across grassy paths and raised platforms, collect yellow water cans, and reach the village before time runs out.

The character and artwork are original and use familiar platform-game controls. The can count is only for the game and does not represent money donated or water delivered.

## Choose your journey

- **Easy:** deliver 6 cans in 90 seconds, with four hearts and slower critters.
- **Normal:** deliver 10 cans in 60 seconds, with three hearts and steady critters.
- **Hard:** deliver 13 cans in 45 seconds, with two hearts and faster critters.

The cans-collected score tracks every can picked up. The separate water-gun reserve is spent when firing and can lose up to two shots after a fall. Collectible cans disappear from the level as soon as they are picked up. Milestones at 5, 10, and 15 cans show encouragement during a run.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.

No build step, server, dependencies, external assets, or font downloads are required. The interface uses an Avenir/Montserrat/Century Gothic-style system font stack with local fallbacks to evoke charity: water's geometric sans-serif branding. Optional generated sound effects use the browser's Web Audio API; turn them off with the **Sound effects** checkbox.

Learn more about charity: water at [charitywater.org](https://www.charitywater.org/) or [support clean water projects](https://www.charitywater.org/donate). Game cans and scores are fictional and do not represent donations.

## Controls and goal

- Choose a difficulty, then select **Start game**. Each mode changes the can goal, time limit, number of hearts, and critter speed.
- Move with **A/D** or the **left/right arrow keys**. Press the jump key twice in the air for a double jump.
- Hold a direction to build speed gradually, up to a safe top run speed. Build speed before takeoff to carry more momentum and jump farther horizontally.
- Double-tap the same left or right direction quickly to dash in that direction.
- Press **Down** to drop through a raised platform. On touch screens, use the on-screen arrows, double-tap an arrow to dash, tap **JUMP** twice for a double jump, or tap **↓** to drop.
- Each water can collected adds one to both the **Cans Collected** counter and water-gun reserve. Press **Shift** (or the **F**/**X** keyboard shortcuts) or tap **SPLASH** to spend one shot and temporarily chase away a critter. The collected-can score remains while the water-gun reserve shows available shots.
- Falling off the path sends you back to a checkpoint and costs up to two water shots.
- Watch for roaming critters across the paths and platforms. The health bar shows the hearts available in your chosen mode; each collision takes one heart, with a short safety window between hits. Losing all hearts ends the run.
- Collect cans on the route and reach the village at the far end. Falling into a gap puts you back on the path.
- When you arrive, the village kids cheer and celebrate your delivery.
- Select **Reset** to restart the level.

The game uses a responsive HTML canvas and vanilla JavaScript; no external assets or dependencies are needed.

## Project reflections

### Game iterations

I developed the original side-scrolling route into a fuller clean-water journey by adding a layered, scrolling landscape, clearer score and health indicators, touch controls, checkpoints, and a water-shot mechanic. For the final iteration, I added three difficulty profiles and a real delivery target, so reaching the village now only counts as a win when the selected can goal is met. I also separated the lifetime-in-this-run can score from the spendable water-shot reserve; before that change, using a shot could make the score misleadingly drop. The in-game milestone messages, pickup confirmation, mission links, and optional generated sound make important game events easier to notice without adding external assets.

### Interview question

**Question I would ask a player:** “What felt most fun, and was there any point where the goal or controls were confusing?”

I have not conducted a player or charity: water marketer interview, so I am not presenting invented feedback as if it were real. My own review suggests the double jump and water-shot mechanic give players useful choices, while the separate difficulty description, can goal, and live pickup confirmation make the rules easier to understand. In a real playtest, I would ask a first-time player to try a short run without coaching and note where they hesitate; I would ask a charity: water marketer whether the mission language feels respectful and whether the donation links are clear. I would use those answers to prioritize changes rather than implying the game itself raises or delivers donations.

### LinkedIn post draft

I built **Water Quest**, a small browser platform game inspired by charity: water’s mission. Players guide a water carrier through a village route, choose an Easy, Normal, or Hard journey, collect cans, and avoid critters. The project includes responsive touch controls, generated Web Audio effects, and links to learn more about charity: water and support its clean-water work.

This final iteration taught me how much clearer a game feels when its score, resources, difficulty, and win conditions each have a distinct purpose. The cans in the game are fictional and do not represent donations or water delivered. Learn about charity: water at https://www.charitywater.org/ or support clean-water projects at https://www.charitywater.org/donate.
