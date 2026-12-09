# Main Screen 
![[GUI.png]]
The above is a rough outline of what I hope my project might become. As of this, details such as non-important colours including background and player sprites are not shown above. 
This screen is the most detailed, because it will be displayed the majority of the time.
## Bars 
Above each will be coloured bars to display data about metrics corresponding to each character. The amount of the bar coloured in would be the percentage of the metric from full, for example if the player had 40 health remaining down from 100, the health bar would be 40% full. 
### Colours
The colours for each bar have been chosen to match the aesthetic of my game, whilst taking inspiration from other games of similar genres or categories. As such health would be red; stamina tan/peach; cooldown blue. 
### Visibility
As is above, more data would be available for the player's character than for the enemy. This adds more challenge to the game as well as authenticity with the player not knowing some data about their opponent such as stamina. 
Furthermore, the cooldown bar would only be temporarily displayed. This being when it is needed (not 0). This would increase the player's view by only showing data useful at that moment. 
### Size Variance
The larger the value for a character's maximum or starting health, the larger the bar for that should be. In practice this would affect only the enemy once the relevant development cycle is complete. 

## Play/Pause Button 
This button will sit in the top left corner, as my market research has led me to conclude is standard, due to the space freed up on the screen. Upon clicking, it will pause the game and change its sprite to reflect the state. In practice, pausing will look like stopping the movement of either player or enemy and halting the regeneration of stamina or cooldown.
## Characters
The game will feature two characters, being the player and the enemy, both visible on the screen. Their movement will be shown live, making the game playable. I plan to draw sprites for each, matching them to the overall look of the game. The examples shown above are rough outlines of what I hope mine become. The size difference between the player and enemy character is intended, and hopefully will reflect plays with a higher difficulty, where the enemy is larger than the player. 
## Controls Display 
In the background of the scene will be a small display in the style of a bar's menu. It will have on it the various controls to perform basic actions such as move, punch, etc. I have chosen this style because it will reflect the general style of the game. This will increase the continuity of the game, making it feel better tuned and stylised. 
## Background 
The background in the image above is a rough simplification. I plan to keep elements like the bottles, shelves and drinks, but with a more full scene. The scene created by it should feel dark and quite moody, like a small pub. 

## Game View Criteria Table 

| Element           | Justification (simplified)                                                                                                              | Measurability                              |
| ---               | ---                                                                                                                                     | ---                                        |
| Bars              | For the player to easily gauge their character's state at a given time.                                                                 | Accurate colours?                          |
| ^                 | ^                                                                                                                                       | Suitably visible?                          |
| ^                 | ^                                                                                                                                       | Size corresponds to maximum value?         |
| Play/Pause Button | An icon for the player to click to play/pause/resume the game. Should also reflect if the game is paused or not.                        | Accurate colours?                          |
| ^                 | ^                                                                                                                                       | Suitable visible?                          |
| ^                 | ^                                                                                                                                       | Sprite updates to reflect state?           |
| Characters        | Sprites for the user to see the character they're controlling. Should respond to input as appropriate.                                  | Accurate colours?                          |
| ^                 | ^                                                                                                                                       | Suitably visible?                          |
| ^                 | ^                                                                                                                                       | Controlled character easily identifiable?  |
| ^                 | ^                                                                                                                                       | Input has a corresponding visual reaction? |
| Controls Display  | A small area displaying various inputs which relate to various moves the player's character can perform including moving and attacking. | Accurate colours?                          |
| ^                 | ^                                                                                                                                       | Suitably visible?                          |
| ^                 | ^                                                                                                                                       | Easy to see for new players?               |
| Background        | Adds to the scene of the game, making it more immersive.                                                                                | Accurate colours?                          |
| ^                 | ^                                                                                                                                       | Suitably visible?                          |
| ^                 | ^                                                                                                                                       | Fits everything else in theme?             |

# Start Menu 
![[designing/start_menu_gui.png]]
Like the main game GUI mock up, this is an abstraction of what I hope the actual thing looks like. Some features above are exaggerated so that they are quicker to find, and more obvious to make. Furthermore, there is no background image, hence the white background.
I have this main menu in order to bridge the gap between loading the game and fighting. This allows the player to spend time selecting a difficulty and preparing themselves.

## Difficulty Slider 
The difficulty slider above is coloured based on its difficulty. The cursor/selector would be set at medium by default, making the colour system intuitive to the user. The idea of moving the selector with arrow keys may be a little confusing, or not explicitly obvious, so I would like to have a label for this information. I also have deliberately put it on the left, such that the start screen is dominated by itself and the play buttons - the two main features of my start screen. As well as this, the position of the difficulty slider echoes games of a similar category, and the colour scheme would demonstrate this further. The result is a dynamic looking menu, with a clear colour scheme which evidences itself to its genre.

## Start Button
The large size of the start button is designed to reflect its significance in the menu. It is on the right because my target audience will likely read from left to right, meaning that they will see the difficulty slider first and respond to that before pressing play. The triangle inside the play button is designed as the general symbol for 'play', in music, video or games. Due to this being so universal, I will likely remove the label above it. This would further centre it and remove unnecessary detail.
## Title 
The title sits above everything else, making it the first thing seen. Its audacity is similar to its competitors, thus it should make the game better known. The font above is a placeholder font for what would either be a hand drawn title, or a better font. 
## Start Menu Criteria Table 

| Element           | Justification (simplified)                                                                                                                 | Measurability               |
| ---               | ---                                                                                                                                        | ---                         |
| Difficulty Slider | Allows the player to select a difficulty at which to play the game. It should be obvious for the user which difficulty they have selected. | Fits in with the theme?     |
| ^                 | ^                                                                                                                                          | Clear function?             |
| ^                 | ^                                                                                                                                          | Clear levels of difficulty? |
| Start Button      | Element in the start menu which starts the game when clicked.                                                                              | Fits in with the theme?     |
| ^                 | ^                                                                                                                                          | Clear function?             |
| Title             | Declares the title of the game and introduces the player to the overarching themes of the game.                                            | Fits in with the theme?     |
| ^                 | ^                                                                                                                                          | ^                           |
| ^                 | ^                                                                                                                                          | ^                           |
