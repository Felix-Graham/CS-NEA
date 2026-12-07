Now that I have finished coding my game, I will carry out my final tests to ensure that this product meets the goals I set out for it $e74c3c insert page numbers.  
This assessment will be carried out from both my **success criteria** and **final tests**, both of which are attached below. This final testing will be evidenced from the video [[full_playthrough.mp4]]
![[full_playthrough.mp4]]
## Video Explanation 


| Time Stamp   | Explanation                                                                                                                                                                                                 | Corresponding Test ID |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| 0:00 -> 0:03 | I am using the mouse to drag the hand icon across the displayed table which is the difficulty slider. In the video it has been set half way, pointing at the middle drink, selecting the medium difficulty. | **F5**                |
| 0:03         | I click the door where the `Start Button` object it, starting the game.                                                                                                                                     | **F5**                |
| 0:03 -> 0:05 | The game is initially paused for a duration before the fighting starts, preparing the player.                                                                                                               | **F5**                |
| 0:05 -> 0:08 | I use the left and right mouse buttons to kick and punch the enemy. This inflicts damage, thus lowering the enemy's health value.                                                                           | **F3**                |
| 0:05 -> 0:08 | Each attack knocks back the affected character by a sensible amount.                                                                                                                                        | **F2**                |
| 0:06         | The player jumps and is consequently brought back down to the ground at a rate similar to the speed of the game and real life.                                                                              | **F6**                |
| 0:42         | The enemy beats the player on the hardest difficulty, thus proving it to be worthy of its level and that the player's death ends the game, giving the person playing the game an appropriate result.        | **F4**                |
Unfortunately I was not able to fully satisfy test **F1**:*"Player Enemy collision"*. I tried multiple times to implement, such as in [[Stage 6#Collision]] this but was not successful in doing so. This led to the enemy overlapping the player at 0:39, which will definitely make the game less enjoyable. 
On top of this I wasn't very happy with the pace of the game. I found that it was too fast for any strategy leading the average player to win by rapidly clicking instead of thinking about varying their attacks. In future iterations I would fix this with the following:
	- A larger environment 
	  This would allow a greater distance between the player and the enemy. As a result the player or enemy could run away with greater ease or perform more complex manoeuvres.
	- Higher health values and less damage 
	  Each character would take longer to die and end the game 
	- Lower stamina values 
	  This would force the player to ration their stamina and not overuse more powerful attacks 
	- Slower characters 
	  At the moment everything is very fast, if this were not the case the player would have more time to think, making the game more enjoyable.

## Final Testing 
[[developmentPlan#Final Tests]]

| Test ID | Test                                                      | Test Data   | Purpose                                                                                                                        | Actual Outcome |
| ------- | --------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------- |
| F1      | Player Enemy collision                                    | Run program | Tests if the player and enemy are capable of colliding.                                                                        | Fail           |
| F2      | Appropriate knockback levels for attacks                  | Run program | Tests if the level of knockback applied is suitable for player and enemy.                                                      | Success        |
| F3      | Appropriate health values in correspondence with damage   | Run program | Tests how long the average game could last and is this is consistent with my analysis and planning.                            | Success        |
| F4      | The player dying ends the game                            | Run program | To check if there is an appropriate response to inform the player that they have lost.                                         | Success        |
| F5      | The start screen starts the game correctly                | Run program | To ensure that random values for the enemy are correctly created with reference to the difficulty slider.                      | Success        |
| F6      | The gravity of the game works to achieve a pseudo realism | Run program | To see how the game feels to play for a player. A lower gravity could make for a slower game, with more time spent in the air. | Success        |
## Robustness Testing 
To test the strength of my program, I decided to test its functionality with altered conditions and variables. 

| Change                                                        | Tests                                                                            | Result |
| ---                                                           | ---                                                                              | ---    |
| Increase the base health for either character                 | If the game is capable of longer runs                                            |        |
| ^                                                             | If the health bars accurately reflect this change                                |        |
| Increase the base damage for either character                 | If damage is accurately applied (at a high value the afflicted dies immediately) |        |
| ^                                                             | The health bar reflects this when damage is recieved                             |        |
| Increase the possible range of sizes which the enemy can take | If the area of where the enemy takes damage changes accurately                   |        |
| ^                                                             | If rough collision is still applied to large sprites                             |        |
| ^                                                             | If the large sprite is positioned on accurately on the floor                     |        |
| Increase the maximum stamina for either character             | Stamina is still used in attacking                                               |        |
| ^                                                             | Exponential regeneration of stamina is effective                                 |        |
| Increase knockback for either character                       | Sprites stay on the screen for large values of applied knockback                 |        |
| ^                                                             | The player/enemy can still move after being knocked back (not continuous effect) |        |
## Cross Platform Compatibility 
I have primarily used devices running on Microsoft Windows to develop this program, but I have also managed to test it on a Debian machine, being my home server, an OS which I initially set out to have full support for in my Analysis stage. I found that after installing Greenfoot, the platform required to run the game, and its dependencies, the game was incredibly straight forward to load and run from a distribuable `.gfar` file. 
Unfortunately, I did not have such luck with my NixOS laptop, despite testing on a range of desktop environments including Hyprland, Gnome and KDE Plasma. I initially believed this to down to using a Wayland graphics compositor but now my leading theory is the issue of several proprietary dependencies involved in running and installing Greenfoot, including but not limited to Oracle's JDK range not being available for the current generation of NixOS devices `nixos-26.11.20260809.279b4a8`.
Despite this I do not expect significant losses in my player base, due to the majority of my target audience using systems based on or built on top of Debian. 
My final OS to test would be MacOS. ==For this I asked my friend, Toby. His report is the following:== 

## Beta Testing 
In order to ensure that my game was accessible to people other than myself, I designed a form using Microsoft Forms to send to my peers. It asked them to player the game, given with an attached `.gfar` file. The form asked the following:
``` form 
1. How easy was it to play the game as a beginner?
- [ ] Extremely Easy 
- [ ] Somewhat Easy 
- [ ] Neutral 
- [ ] Somewhat Hard 
- [ ] Extremely Hard 

2. How would you rate the game on a scale of 1-5?
_ _ _ _ _

3. Did you find the level of challenge adequately proportionate to the selected difficulty?
- [ ] Yes 
- [ ] No 
- [ ] Maybe 
      
4. Which features did you use effectively?


|                                 | Punch | Kick | Pause | Jump | Move Left/Right | Difficulty Slider |
| ------------------------------- | ----- | ---- | ----- | ---- | ------------- |
| I used this multiple times      |       |      |       |      |                |                   |
| I used this once                |       |      |       |      |                |                   |
| I chose not to use this         |       |      |       |      |                |                   |
| I wasn't aware it was an option |       |      |       |      |                |                   |

5. Which of the features did you think worked well and made the game more enjoyable?

|                                                                     | Knockback | Damage (specifically the amount) | Stamina | Health (amount) | Cooldown |
| ------------------------------------------------------------------- | -------| -------------------------------- | ------- | --------------- | -------- |
| I noticed this and it improved my experience of the game            |          |                                  |         |                 |          |
| I noticed this                                                      |          |                                  |         |                 |          |
| I noticed this and it negatively impacted my experience of the game |          |                                  |         |                 |          |
| I wasn't aware of this                                              |          |                                  |         |                 |          |

6. Which of the following were intuitive to use in this game
- [ ] Start Button  
- [ ] Difficulty Slider 
- [ ] Pause 
- [ ] Punch 
- [ ] Kick  
      
7. How would you rate your overall experience of this product?
_ _ _ _ _
```
### Results 

## Success Criteria

|                  |                                                                                                                                     |                                                                                                                                                                                                                                                                         |                                                                                  |                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | --------------------- |
| Success Criteria |                                                                                                                                     |                                                                                                                                                                                                                                                                         |                                                                                  |                       |
|                  | Explanation                                                                                                                         | Justification                                                                                                                                                                                                                                                           | Measurability                                                                    | ==Implemented==       |
| 1A               | When the user clicks the mouse in rapid succession, the displayed punch should appear to be from the other arm.                     | This would make the game feel more realistic due to the way in which boxers vary their strikes for the sake of speed.                                                                                                                                                   | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Not Implemented==   |
| 2B               | Randomly generated levels of strength for an enemy fighter.                                                                         | This is relatively achievable and capable of making the game more realistic and exciting.                                                                                                                                                                               | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Fully Implemented== |
| 3A               | The ability for the fighter to punch or be punched by the enemy.                                                                    | This is an incredibly basic mechanic, involved in almost all market competitors. It would allow the very basis of a fighting game.                                                                                                                                      | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Fully Implemented== |
| 3B               | The power for the fighter to kick their enemy with greater range and damage to the punch.                                           | This would add a variance to the fighting, with certain moves being best applied under differing circumstances. Furthermore, its implementation would be held back only by a changing of the attributes of it.                                                          | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Fully Implemented== |
| 3C               | The allowance of the player to strike their enemy with a headbutt, the attack having greater power and shorter ranges to its peers. | The consequence of this would be the emergence of strategies such as closing distance between user and enemy. This directly adds risk management as a skill to the game, permitting the choice between playstyles.                                                      | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Not Implemented==   |
| 5A               | A simple menu screen item being a start button, with the power to start the game upon being clicked.                                | This allows the user to take agency over the starting of the game. The alternative would force the user to focus immediately after launching the game, where the fight would start as soon as it opens. This would be incredibly difficult and hence shall be thwarted. | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Fully Implemented== |
| 4A               | A health bar to hover over the player or enemies’ head and display their remaining health.                                          | This addition to the HUD would allow easy tracking of health metrics, allowing the player to easily gauge the risk of the next exchange.                                                                                                                                | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Fully Implemented== |
| 4B               | A stamina bar to monitor and show the stamina of the player.                                                                        | The feature would allow the player to keep track of their stamina. This is useful because this metric decreases on attacks. By keeping it visible, the player can time their attacks and engagements.                                                                   | It is also measurable, since it is binary in whether it is or isn’t implemented. | ==Fully Implemented== |
