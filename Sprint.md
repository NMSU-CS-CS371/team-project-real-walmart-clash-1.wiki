# Sprints

## Sprint Roles

Sprint Scrum Master: Eduardo Arevalo  
Sprint Technical Lead: Keeshaul Martinez  

---

# Sprint 1

## Sprint Dates

Start Date: February 11, 2026  
End Date: March 4, 2026  

## Sprint Goal

The goal of Sprint 1 was to establish the initial structure of the game project using the Godot engine. This included committing the base Godot project files to the repository, making sure the project could be cloned and opened by team members, and creating a functional menu system.

The menu included three options: Start, Leaderboard, and Exit. The Start button loaded the main game scene, while the Exit button closed the application. The game scene existed as an early placeholder where gameplay mechanics would be added in future sprints.

The team also started adding textures and sprites for characters, towers, and other game assets. Early work was started on a leaderboard system to eventually track player performance and rankings.

## Completed Work

- Created the base Godot project
- Added the initial project files to the GitHub repository
- Created the main menu scene
- Added Start, Leaderboard, and Exit menu options
- Connected the Start button to the main game scene
- Added early placeholder game scene
- Started adding textures and sprites
- Started early leaderboard work

## Sprint Velocity

Total Story Points Completed: 12

Estimated distribution:

- Keeshaul Martinez: 4 points
- Eduardo Arevalo: 4 points
- Nathan Molina: 4 points
- Abdulhakim Abdulsalam: 0 points

## Team Performance

Estimated contribution percentages:

- Keeshaul Martinez: 34%
- Eduardo Arevalo: 33%
- Nathan Molina: 33%
- Abdulhakim Abdulsalam: 0%

Keeshaul contributed to setting up the early project structure and helping with the first working parts of the game. Eduardo helped with the project setup, early assets, and getting the base game structure started. Nathan helped with early project work and supported the first version of the game setup. Abdulhakim did not contribute to the sprint work.

## Sprint Reflection

### What Went Well

The team successfully established the base Godot project and committed the initial project structure to the repository. The menu scene was created with a working Start button, which confirmed that scene switching worked correctly. Initial assets and early leaderboard development were also started.

### What Could Be Improved

The sprint had some organization issues, especially with uploading and coordinating work in the repository. Some tasks overlapped because the team did not coordinate commits early enough.

### Changes for Next Sprint

For the next sprint, the team planned to improve organization by committing work earlier and discussing task assignments before development began. This would help reduce overlapping work and improve the team workflow.

---

# Sprint 2

## Sprint Dates

Start Date: March 4, 2026  
End Date: March 25, 2026  

## Sprint Goal

The goal of Sprint 2 was to begin turning the project from a basic menu and placeholder scene into an actual playable game environment. The team focused on player movement, the early leaderboard, tilemap layers, ground tiles, walls, and basic interaction systems.

This sprint focused on creating the visual and structural foundation of the game so future gameplay mechanics could be added on top of it.

## Completed Work

- Added player movement
- Added early leaderboard functionality
- Added the ground tilemap with Y-sort
- Added tilemap layers for the floor and walls
- Added walls to help shape the map area
- Added an interactive button

## Related Pull Requests

- #1 Player movements and leaderboard
- #2 Added ground tilemap set with Y-sort
- #3 Added tilemap layers for floor and walls
- #4 Added walls
- #5 Added interactive button

## Sprint Velocity

Total Story Points Completed: 24

Estimated distribution:

- Keeshaul Martinez: 9 points
- Eduardo Arevalo: 8 points
- Nathan Molina: 7 points
- Abdulhakim Abdulsalam: 0 points

## Team Performance

Estimated contribution percentages:

- Keeshaul Martinez: 38%
- Eduardo Arevalo: 33%
- Nathan Molina: 29%
- Abdulhakim Abdulsalam: 0%

Keeshaul contributed to the early structure of the playable game, including player movement, tilemap layers, walls, and interaction systems. Eduardo contributed to the battleground setup and helped with the early map direction and asset organization. Nathan helped support early gameplay and leaderboard work. Abdulhakim did not contribute during this sprint.

## Sprint Reflection

### What Went Well

The game started to look and feel more like an actual project during this sprint. The team added player movement, a ground tilemap, walls, and early interaction features. These changes helped move the project beyond just a menu and placeholder scene.

### What Could Be Improved

The team still needed better coordination with commits and pull request descriptions. Some work was completed, but the documentation of what changed could have been clearer.

### Changes for Next Sprint

For the next sprint, the team planned to focus more on gameplay mechanics, including turret scripts, round mode, enemy behavior, and making the battleground more functional.

---

# Sprint 3

## Sprint Dates

Start Date: March 25, 2026  
End Date: April 8, 2026  

## Sprint Goal

The goal of Sprint 3 was to add more gameplay functionality to the project. This sprint focused on basic turret and enemy behavior, turret scripts, round mode, timers, and making the battleground code work better with the turret system.

## Completed Work

- Fixed a crate bug
- Added basic turret and enemy functionality
- Added separation from pressing E or Y
- Added timer to round mode
- Changed battleground code to call turrets instead of towers
- Added turret script
- Added round counter

## Related Pull Requests

- #6 Added basic turret and enemy functionality
- #7 Added separation from pressing E or Y, added timer to round mode
- #8 Fixed crate bug
- #9 Changed battleground code to call turret instead of tower
- #10 Small update
- #11 Added turret script
- #12 Added round counter

## Sprint Velocity

Total Story Points Completed: 34

Estimated distribution:

- Keeshaul Martinez: 12 points
- Nathan Molina: 11 points
- Eduardo Arevalo: 11 points
- Abdulhakim Abdulsalam: 0 points

## Team Performance

Estimated contribution percentages:

- Keeshaul Martinez: 36%
- Nathan Molina: 32%
- Eduardo Arevalo: 32%
- Abdulhakim Abdulsalam: 0%

Keeshaul contributed to round mode systems, timers, bug fixes, and overall gameplay structure. Eduardo contributed to battleground-related work, basic turret and enemy functionality, turret script development, and changing the battleground code so the game used turrets correctly instead of the older tower setup. Nathan helped with smaller gameplay support tasks and future gameplay planning. Abdulhakim did not contribute during this sprint.

## Sprint Reflection

### What Went Well

This sprint made the game more functional. The team added round tracking, timer behavior, turret scripts, and early enemy and turret functionality. These systems helped move the game closer to being a real tower defense game.

### What Could Be Improved

The game still needed more complete enemy spawning, better tower placement, turret attacks, and more polish. Some pull request titles were also too vague, which made the work harder to document later.

### Changes for Next Sprint

For the next sprint, the team planned to focus on making the game more playable by adding enemy spawning, tower placement boundaries, a shop overlay, turret inventory, laser shooting, and a more complete battleground.

---

# Sprint 4

## Sprint Dates

Start Date: April 8, 2026  
End Date: April 22, 2026  

## Sprint Goal

The goal of Sprint 4 was to make the game more complete and playable. This sprint focused on enemy spawning, tower placement boundaries, shop and inventory systems, turret attacks, battleground improvements, and final gameplay polish.

A major goal was also to respond to presentation feedback. During the presentation, the team received feedback that the art style did not feel fully cohesive, that there were not enough turret options, and that the game needed more polish and challenge.

## Completed Work

- Added enemy spawning
- Created an enemy backup scene
- Added tower placement boundaries
- Updated enemy scripts so enemies could target specific objects
- Added a shop overlay
- Added tower and turret inventory systems
- Improved the builder system
- Got turrets to shoot lasers
- Merged multiple battleground changes into the main branch
- Nearly completed the battleground layout
- Added map barriers to keep enemies inside the playable area
- Changed enemy goal coordinates
- Fixed enemy clipping issues
- Reworked the hub and assets
- Added game over functionality
- Added multiple fixes and final changes
- Improved the visual style using more cohesive asset packs
- Added more turret variety
- Added scaling difficulty to make gameplay more challenging and replayable

## Related Pull Requests

- #13 Added spawn for enemies and created enemy backup scene
- #14 Added tower placement boundary and updated enemy script to target specific objects
- #15 Added shop overlay, tower and turret inventory, and improved builder system
- #16 Got the turrets to shoot lasers
- #17 Merged battleground changes
- #18 Almost completed battleground
- #19 Added map barriers, changed enemy goal coordinates, and fixed enemy clipping issues
- #20 Fixes
- #21 Reworked hub and assets
- #22 Game over
- #23 Fixes
- #24 Added some fixes and changes

## Sprint Velocity

Total Story Points Completed: 58

Estimated distribution:

- Keeshaul Martinez: 21 points
- Eduardo Arevalo: 19 points
- Nathan Molina: 18 points
- Abdulhakim Abdulsalam: 0 points

## Team Performance

Estimated contribution percentages:

- Keeshaul Martinez: 36%
- Eduardo Arevalo: 33%
- Nathan Molina: 31%
- Abdulhakim Abdulsalam: 0%

Keeshaul contributed by laying out much of the technical groundwork and helping solve larger project issues. He worked on systems such as the shop overlay, tower and turret inventory, builder improvements, enemy spawning, game over logic, fixes, and asset rework.

Eduardo worked heavily on the main battleground and map design. He added basic turret and enemy functionality, worked on turret scripts, changed battleground code to call turrets correctly, got turrets to shoot lasers, merged battleground changes, nearly completed the battleground, added map barriers, changed enemy goal coordinates, and fixed enemy clipping issues.

Nathan helped with enemy and turret code, as well as parts of the scoreboard and leaderboard side of the project.

Abdulhakim did not contribute to the sprint work.

## Sprint Reflection

### What Went Well

This sprint made the biggest improvement to the actual game. The battleground became more complete, turrets were able to shoot, enemies could spawn, and the game had more real gameplay systems. The shop overlay, tower inventory, turret inventory, and builder improvements helped make the game feel more like a complete tower defense game.

The team also improved the visual style of the game. After receiving feedback that the art style did not feel cohesive, we found asset packs that better matched the zombie city/isometric theme. This made the map, enemies, turrets, and environment feel more unified and polished.

### What Could Be Improved

The team still could have used better task tracking and more even contribution from all members. Some pull requests were too vague, such as ones titled “Fixes,” which made it harder to document exactly what changed. The game also still has room for more polish, balancing, smoother progression, and clearer player feedback.

### Changes Made Based on Feedback

During our presentation, we received feedback that the game needed better visual cohesion, more turret variety, and more challenge. To address this, we added proper asset packs that fit the game’s aesthetic better. We also added a variety of turrets and improved the difficulty by adding scaling difficulty.

These changes helped make the game look more unified, feel more polished, and become more fun to replay. The feedback helped guide the final improvements because it showed us that the game needed to feel more consistent visually and more complete from a gameplay perspective.

---

# Final Presentation Feedback Reflection

During our presentation, one of the main pieces of feedback we received was that the art style did not feel fully cohesive. Some parts of the game looked like they came from different styles, which made the project feel less polished. To improve this, we found asset packs that better matched our zombie city/isometric theme. This helped make the map, environment, enemies, and turrets feel more unified.

Another piece of feedback was that the game needed more turret variety. Since tower defense games depend on player choice and strategy, having limited turret options made the gameplay feel less complete. We improved this by adding more turret types, giving the player more options during gameplay.

We also received feedback that the game needed more challenge and replayability. To address this, we added scaling difficulty so the game becomes harder as the player progresses. This made the game more fun, more challenging, and closer to the short but rewarding tower defense experience we wanted to create.

---

# Final Sprint Summary

Overall, the project improved from a basic Godot menu and placeholder scene into a playable tower defense game with a battleground, enemies, turret placement, turret attacks, shop systems, round-based gameplay, scaling difficulty, and game over functionality.

The largest improvements came from adding a more unified visual style, creating a more complete battleground, adding turret variety, fixing enemy pathing and clipping issues, and improving the gameplay challenge. The final version better matches the original goal of creating a short-session tower defense game that is easy to understand, quick to play, and fun to replay.