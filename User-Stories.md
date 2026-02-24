## User Story 1 – Quick Play

**Story**  
As a casual player, I want to start a match within a few seconds so that I can play during free time throughout my day.

**Elaboration**  
The system should allow the player to move from the main menu into active gameplay with minimal steps and short loading time. This lets players get into a game quick when they have little time.

**Constraints**
- Match must load within a few seconds 
- Player must have selected a difficulty before starting
- try to load everything before the game starts

**Effort Estimation**  
5

**Acceptance Test**
1. Launch the game 
2. Select “Start” from the main menu  
3. Verify gameplay begins within a few seconds  
4. Repeat the test on multiple attempts to confirm consistent load time

## User Story 2 – Rewards

**Story**  
As a player, I want to receive experience and in-game currency after each match so that I can progress within the game.

**Elaboration**  
Players should always feel rewarded for completing matches. The system will calculate rewards based on performance and display them on a screen.

**Constraints**
- Rewards must be granted after every completed match
- Rewards must scale based on player performance
- Data must be saved to the player profile

**Effort Estimation**  
3

**Acceptance Test**
1. Complete a match  
2. Verify the results screen displays experience and currency earned  
3. Confirm the rewards are added to the player’s total balance  
4. Restart the game and verify the updated values are saved

## User Story 3 – Leaderboard

**Story**  
As a returning player, I want to view my past scores so that I can try to achieve higher scores and feel a sense of accomplishment.

**Elaboration**  
The system should store player scores and display them in a leaderboard so players can track improvement and compete with others.

**Constraints**
- Scores must be saved after each match
- Leaderboard must load in a reasonable time
**Effort Estimation**  
4

**Acceptance Test**
1. Complete multiple matches with different scores  
2. Open the leaderboard screen  
3. Verify past scores are displayed correctly  
4. Confirm the leaderboard updates when a new high score is achieved

## User Story 4 – Adjust Difficulty

**Story**  
As a new player, I want to adjust the difficulty so that I can learn the game and enjoy the experience at my own pace.

**Elaboration**  
The system should provide multiple difficulty levels that affect gameplay challenge, allowing new players to become familiar with the mechanics.

**Constraints**
- Difficulty must be selected before starting a match
- Difficulty must affect enemy strength 
- The selected difficulty must persist during the match

**Effort Estimation**  
3

**Acceptance Test**
1. Select a difficulty level from the menu  
2. Start a match  
3. Verify gameplay reflects the selected difficulty  
4. Repeat with different difficulty levels and confirm changes

## User Story 5 – Progression / Upgrades

**Story**  
As an experienced player, I want to upgrade my defenses so that I can try new strategies and achieve higher leaderboard rankings.

**Elaboration**  
Players should be able to spend earned currency on upgrades that improve defensive capabilities and enable different play styles.

**Constraints**
- Upgrades must require in-game currency
- Upgrade effects must apply during gameplay
- Upgrade data must be saved to the player profile

**Effort Estimation**  
8

**Acceptance Test**
1. Earn currency from matches  
2. Purchase a defensive upgrade  
3. Start a new match  
4. Verify the upgrade is active and affects gameplay  
5. Restart the game and confirm the upgrade remains unlocked

