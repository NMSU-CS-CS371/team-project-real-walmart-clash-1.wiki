
## User Story 1 – Quick Play

As a casual player, I want to start a match within a few seconds so that I can play during short free time throughout my day.

### Status
Implemented

### Elaboration
The system should allow the player to move from the main menu into active gameplay with minimal steps and short loading time. This lets players quickly get into the game when they only have a short amount of time to play.

### Constraints
- The match should load within a few seconds.
- The player should be able to start from the main menu.
- Main assets should load before gameplay begins.
- The process should not require too many menu steps.

### Effort Estimation
5

### Acceptance Test
- Launch the game.
- Select “Start” from the main menu.
- Verify that the gameplay scene begins within a few seconds.
- Repeat the test multiple times to confirm consistent load time.

---

## User Story 2 – Rewards

As a player, I want to receive a score or performance result after each match so that I can feel a sense of progress and achievement.

### Status
Partially Implemented

### Elaboration
Players should feel rewarded after playing a match. The current version focuses more on score and leaderboard-style tracking instead of a full experience and currency system. A more complete reward system with experience, currency, and saved player progression would be future work.

### Constraints
- Score or performance should be shown or tracked after gameplay.
- Rewards should be based on how well the player performs.
- Full experience and currency rewards are future work.
- Saving long-term player reward data is future work.

### Effort Estimation
3

### Acceptance Test
- Complete or play through a match.
- Verify that the game tracks score or performance.
- Check that the result gives the player a reason to try again.
- Mark full experience, currency, and saved player profiles as future work.

---

## User Story 3 – Leaderboard

As a returning player, I want to view my past scores so that I can try to achieve higher scores and feel a sense of accomplishment.

### Status
Partially Implemented

### Elaboration
The system should store or display player scores so players can track improvement and compete for better results. The current version includes early leaderboard or score-tracking features, but a fully polished leaderboard system would be future work.

### Constraints
- Scores should be saved or tracked after matches.
- The leaderboard should load in a reasonable amount of time.
- The leaderboard should help motivate the player to improve.
- A more complete leaderboard system is future work.

### Effort Estimation
4

### Acceptance Test
- Complete multiple matches with different scores.
- Open the leaderboard screen.
- Verify that scores or performance results are displayed.
- Confirm that the leaderboard or score system updates when a better result is achieved.
- Mark advanced leaderboard features as future work.

---

## User Story 4 – Adjust Difficulty

As a player, I want the game to become more difficult over time so that the gameplay stays challenging and fun.

### Status
Implemented

### Elaboration
The system should increase the difficulty as the player progresses through the game. This helps prevent the gameplay from feeling too easy or repetitive and gives the player a reason to keep improving their strategy.

### Constraints
- Difficulty should increase as gameplay continues.
- Difficulty should affect the challenge of the enemies or rounds.
- The difficulty changes should make the game harder but still playable.
- The difficulty system should support short-session gameplay.

### Effort Estimation
3

### Acceptance Test
- Start a match.
- Play through later rounds or longer gameplay.
- Verify that the game becomes more difficult over time.
- Confirm that the increased difficulty makes the game more challenging and replayable.

---

## User Story 5 – Turret Variety

As a player, I want to use different turret options so that I can try different strategies during gameplay.

### Status
Implemented

### Elaboration
Tower defense games are more fun when the player has more than one defensive option. The game should include multiple turret options so the player can choose different ways to defend the map and stop enemies.

### Constraints
- The player should be able to place turrets on the battleground.
- Turrets should attack enemies when they are in range.
- Different turret options should give the player more variety.
- Turrets should fit the visual style of the game.

### Effort Estimation
8

### Acceptance Test
- Start a match.
- Place turrets on the battleground.
- Verify that turrets attack enemies when enemies enter range.
- Test different turret options and confirm they add variety to gameplay.

---

## User Story 6 – Progression / Upgrades

As an experienced player, I want to upgrade my defenses so that I can try new strategies and achieve higher scores.

### Status
Future Work

### Elaboration
A future version of the game could allow players to spend earned currency on upgrades that improve turret strength, range, or other defensive abilities. This would give players more long-term progression and more reasons to keep playing.

This feature was part of the original project idea, but the final version focuses more on the core tower defense gameplay, turret placement, enemy movement, round-based gameplay, and scaling difficulty.

### Constraints
- Upgrades would require in-game currency.
- Upgrade effects would need to apply during gameplay.
- Upgrade data would need to be saved to the player profile.
- This feature is not fully implemented in the current version.

### Effort Estimation
8

### Acceptance Test
Future acceptance test:
- Earn currency from matches.
- Purchase a defensive upgrade.
- Start a new match.
- Verify that the upgrade is active and affects gameplay.
- Restart the game and confirm that the upgrade remains unlocked.