
## Overview

This page explains how we tested Zombie Tower Defense and how we checked that the game meets the main goals of the project.

Verification means checking if the game was built correctly and if the features work the way they are supposed to.

Validation means checking if the game actually meets the needs of the target users.

---

## Verification

Verification asks: **Did we build the product right?**

For this project, most of our testing was done through manual playtesting in Godot. We tested the main gameplay systems by running the game, using the menu, placing turrets, starting rounds, watching enemies move, and checking if the game responded correctly.

## Features Tested

| Feature | Test Performed | Expected Result | Result |
|---|---|---|---|
| Main Menu | Click Start, Leaderboard, and Exit | Buttons should respond correctly | Passed |
| Start Button | Click Start from the menu | Game scene should load | Passed |
| Game Scene | Load into the game | Battleground should appear correctly | Passed |
| Player Movement | Move the player around the map | Player should move correctly | Passed |
| Battleground Map | Test map layout in game | Map should load and match the intended layout | Passed |
| Turret Placement | Place turrets on the battleground | Turrets should appear in valid areas | Passed |
| Enemy Spawning | Start a round | Enemies should spawn into the game | Passed |
| Enemy Movement | Watch enemies move through the map | Enemies should move toward their goal points | Passed |
| Enemy Barriers | Test enemies near map edges | Enemies should stay inside the playable area | Passed |
| Turret Attacks | Place turrets near enemies | Turrets should attack enemies in range | Passed |
| Laser Shooting | Let enemies enter turret range | Turrets should shoot lasers at enemies | Passed |
| Round System | Start and continue rounds | Rounds should track and progress | Passed |
| Scaling Difficulty | Continue playing into later rounds | Game should become harder over time | Passed |
| Game Over | Reach the losing condition | Game should end properly | Passed |
| Score / Leaderboard | Play through a game | Score or performance should be tracked | Partially Implemented |

---

## Bugs Found and Fixed

During testing, we found several problems that needed to be fixed.

- Enemies were clipping through parts of the map.
- Enemy goal points needed to be changed.
- Map barriers were needed to keep enemies inside the playable area.
- Some battleground code still referenced towers instead of turrets.
- Turret shooting needed to be tested so lasers fired correctly.
- Some assets did not match the rest of the art style.
- The game needed more turret variety and better difficulty scaling.

These issues were fixed or improved during later sprints. The biggest fixes involved improving enemy movement, adding map barriers, correcting turret behavior, and reworking assets so the game looked more unified.

---

## Validation

Validation asks: **Did we build the right product?**

Our target users are players between the ages of 12–25 who enjoy short strategy and tower defense games. These users usually want a game that is quick to start, easy to understand, and fun to replay during short breaks.

Zombie Tower Defense meets this goal because the final version includes:

- Short-session gameplay
- Simple controls
- A playable battleground
- Turret placement
- Enemy spawning and movement
- Turret attacks
- Round-based gameplay
- Scaling difficulty
- Game over functionality
- Score or leaderboard features
- A more unified zombie city/isometric art style

The game gives players a quick strategy experience without requiring a long match. The player can start the game, place turrets, fight enemies, and try to improve their performance.

---

## Final Validation Summary

Overall, the game meets the main goal of creating a short-session tower defense experience. The final version is playable and includes the core systems needed for the game: a battleground, enemies, turrets, turret attacks, rounds, difficulty scaling, and game over functionality.

Some features, such as a more complete leaderboard, deeper progression, more maps, more enemy types, and full mobile support, could be added in the future. These are not part of the current final version and should be considered future work.

---

## Future Testing

Future testing could include:

- More playtesting with users outside the team
- Testing different difficulty settings
- Testing turret balance
- Testing more enemy types
- Testing score and leaderboard behavior more fully
- Testing future mobile support
- Testing more maps and level layouts