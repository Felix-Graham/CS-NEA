
In this stage I plan to work and and improve features in my game. This can cover any area and should contribute to either user experience or depth of the game. 

## To Do List 
### Features 
For each feature at least one test will be written to demonstrate its functionality. [[Additional Stage#Better Pausing]] 
- [x] Health and Stamina bars with fixed position [[Additional Stage#Fixed Position]]
- [x] Better pause command 
- [x] Directional knockback
- [x] Enemy image changes as scaled 
- [x] Better sprites and background
### Tests 
- [x] Bars do not move
- [x] Bars update 
- [x] Stamina overlay stays as it shoud
- [ ] Pressing '`p`' toggles the paused state of the game 
- [x] Knockback is applied to either Person away from the aggressor
- [x] Enemy image changes when necessary with scale applied 
- [x] Sprites rendered look professional and convey the feel of the game 
- [x] Background makes the setting feel as the title implies 

## Designing 
### Fixed Position
Because the bars, as intended, follow player and enemy as is necessary they can often end up overshadowing each other and making it hard to interpret. This is because they do not have their own collision and move around constantly. This change would fix them to top left and right sides of the screen for player and enemy respectively. This would reduce visual clutter, make useful information easier to interpret and enhance the look and feel of my game. 
This design style takes inspiration for similar games which mine is designed to vaguely resemble. I have done this in order to appeal further to my target audience who would understand this layout and thus make my game feel intuitive and nostalgic as I set out to create. 

### Better Pausing
Currently the pausing works by the user clicking an actor which sits in the top right. This can be difficult if the player is focused on playing the game and does not want to lose. To fix this I will also allow the user to pause with the keybind `p`. 
This change should make the game more user friendly. 

## Methods 
### Fixed Position 
```
CLASS Bar // for any bar 
	FUNCTION act()
		IF NOT MyWorld.paused() THEN 
			update(heartbeat(), fg, this)
		ENDIF 
	ENDFUNCTION
ENDCLASS
```
Note that this is different to the current `act()` method of bars such as `Player_Health`:
``` java 
    public void act()
    {
        if(!MyWorld.paused()){
            follow(MyWorld.player, 30);
            update(heartbeat(), fg, this);
        }
    }
```
Where the new version removes the `follow()` method in favour of a static system.
After implementing this fix, here is the result:
![[static_bars.mp4]]
[[static_bars.mp4]]
### Better Pausing
I will implement a java equivalent for the following pseudocode:
``` pseudocode
FUNCTION act()
	IF MousePressed() OR ButtonPressed('p') THEN
		PAUSE 
	ENDIF 
ENDFUNCTION
```
#### Problems 
Whilst implementing this, I noticed that my pausing had stopped working, apart from directly at the start. I believe this to be the result of having a large proportion of the concerned attributes and methods being static. As a result when I thought that I was updating `MyWorld.paused` through encapsulated methods, nothing happened. 

I first started to fix this by minimising the number of static variables and methods, but this was difficult because by being static they could easily be referenced from almost anywhere. The alternative would force me to instantiate a new world every time I wanted to toggle the pause state. I thus reverted these changes. 

My next approach was to implement a local pause variable for all members of the Person class, Player and Enemy. This would be modified also in the `MyWorld.[un]pause[_toggle]()` methods. This resulted in the following code in `MyWorld`
``` java 
    // pause management
    public static void pause(){
        MyWorld.paused = true; // sets global access variable to true
        Person.local_pause = true;
    }

    public static boolean paused(){
        return MyWorld.paused; // encapsulation ensures that only this class can 
        // modify or directly access the variable, makes program more robust
    }

    public static void unpause(){
        MyWorld.paused = false;
        Person.local_pause = false;
    }

    public static void pause_toggle(){
        MyWorld.paused = !MyWorld.paused;
        Person.local_pause = !Person.local_pause;
    }
```
And in `PlayPause`:
``` java 
    private boolean p_pause = false;
    private int p_pause_cooldown = 10; 
    public void act()
    {
        if(p_pause_cooldown <= 0){
            p_pause_cooldown = 10; // for non-instant pause toggling with p

            if(Greenfoot.isKeyDown("p")){
                p_pause = !p_pause; // flips from true -> false or false -> true
            }
        } else {
            p_pause_cooldown--;
        }
        
        if(Greenfoot.mousePressed(this) || p_pause){ // mouse press or p press 
            MyWorld.pause_toggle();
        } 
        
        // sprite changing for obvious detected state 
        // makes debugging easier 
        if(MyWorld.paused() || Person.local_pause || p_pause){
            GreenfootImage image = new GreenfootImage(100, 100);
            image.setColor(Color.RED);
            image.fill();
            this.setImage(image);
        } else{
            GreenfootImage image = new GreenfootImage(100, 100);
            image.setColor(Color.GREEN);
            image.fill();
            this.setImage(image);
        }
    }
```
Strangely this addition of `Person.local_pause = !Person.local_pause;` and other similar lines entirely fixed pausing by mouse press, but still not by `p`.

I then decided to re-implement the pause system from scratch. Here are some of the design choices I will make for this:
- static variables 
  This will allow me to use `MyWorld.<variable>` or `MyWorld.<method>` which is far easier than re-instantiating the world between pause states.
- encapsulation
  I will use public methods to return and set pause state (true/false). This will also restrict overlaying of states, ie it cannot be set incorrectly, acting as its own input sanitisation. 
- The default start state will be `true`, swapped after the `wait` period on new world. 
- It will be included in the `reset_values()` method in both `LoseScreen` and `WinScreen` because it will be static.
![[pausing_update.svg]]
After implementing this and removing all of the clutter, the pausing system is fully functional. I also kept the `pause_wait()` method, one which pauses for a specified number of `act()` calls before un-pausing. 
Unfortunately this did not work when it came to test this feature. To effectively pause with the 'p' key, I had to press it multiple times with varied results. I have decided to leave this unfixed since it is not an essential feature and has, as far as I can see, no clear solution.
### Better GUI and Theming
#### Background 
I am aiming for a background which conveys a jaunty yet familiar sentiment. I have found three reference images, from each I have selected colours and features which I like and would like to incorporate in my game.  
##### Reference Image 1
![[pub1.png]]
I really like the warmth that this pub conveys with its yellowy tones. The symmetry is also perfect for a small game where I would probably be drawing it myself.  
###### Key Colours:
$#b9272a Chair #b9272a 

$#f89d40 Light #f89d40 

$#924a1a Light Wood #924a1a 

$5b1c0b Dark Wood #5b1c0b

##### Reference Image 2
![[pub2.png]]
This is a good reference for both the lighting and boards behind the bar. My original GUI Design:
![[GUI.png]]
features a board behind the bar which would have instructions for the user. As a result this is a helpful reference image. 
###### Key Colours 
$3e4148 Blackboard #3e4148

$f50400 Beer 1 #f50400

$0004cb Beer 2 #0004cb

$fdf403 Beer 3 #fdf403 

$c0cbc5 Chalk #c0cbc5 

$0c445b Mini-fridge Border #0c445b
##### Reference Image 3
![[pub 3.png]]
This image shows the iconic pub carpet which I would like in my game. Furthermore the leather chairs might feature in the background.
###### Key Colours 
$7f8a82  Carpet  #7f8a82 

$ac5d60 'Red' Carpet #ac5d60 

$b8a49d 'White' Carpet #b8a49d

$5b371f Dark Leather Chair #5b371f
##### Result 
![[Development/Additional Stage/Art/pub background.jpg]]
#### Start Menu
I would like this to feel like the exterior of the venue, as if the play button is the player choosing to enter the pub and thus start the game. It will be a dark night, making the pub seem more inviting yet also dangerous. A few smashed windows would also add the the theme of combat for the game. 
##### Reference Image 1
![[out pub 1.png]]
I like the illuminated brickwork of the exterior of this pub. But the building itself looks far too nice to be the setting for my own. 
$582e20 Dark Brick 

$903509 Medium Brick 

$c0640d Light Brick 

##### Reference Image 2
![[out pub 2.png]]
This image is good for referencing the colour contrast between inside and outside, as well as the accent colour of the white-painted wood. 
$d8a258 Pale Light 

$b16f1b Strong Light 

$efd0b1 Windowsill 

$000910 Night Sky

$5d5d55 Cloud 

$403320 Lamp Holder 

$e9ebe6 Lamp Light 

##### Reference Image 3 
![[out pub 3.png]]
This is a good example of a Gothic atmosphere around the pub.  The perspective also adds to the feeling of the building looming over the user making it seem hostile, which is accurate for my game. 
$82817d Concrete Pavement 

$171715 Dark Bollard 

$593c36 Intimidating Red Brick 

$53564d Building Concrete Grey 
##### Result 
![[Development/Additional Stage/Art/pub front.jpg]]
#### Enemy 
I would like to take inspiration from Robert Webb's 'Sir Digby Chicken Ceaser' to emphasize this rough and untidy look with all the added chaos. I feel that this presentation of a character encapsulates the energy of my game.

##### Reference Image 1
![[sir digby chicken ceaser.png]]
I like the face of glee of our protagonist in the picture, it accurately portrays the sort of people who might be regulars at this pub. 
$7c512e Jacket 

$cfa189 Hair Light 

$321102 Hair Dark 

$bb9797 Hat Middle 

$eab8af Skin 

$544969 Collar  

$68260e Moustache 

$b1968b Eye White 

$695f53 Iris 

$bc8d79 Teeth

##### Reference Image 2
![[sdcc.png]]
Despite this being a blurry image it is a great reference for our enemy's entire body. I will use the same colours as are listed above.

##### Notes 
Unlike with drawing the worlds (menus) where the dimensions were easy to see, I didn't have many options to discover the dimensions of the current player and enemy sprites, which also included blank-space to their lefts and rights. To therefore find the dimensions I created a very quick and simple class called `Test`:
``` java 
public Test {
	public Test(int h, int w){
		GreenfootImage i = new GreenfootImage(h, w);
		i.setColor(Color.RED);
		i.fill()
		setImage(i);
	}
}
```
![[player sizing.png]]

With this I was able to deduce the approximate size to be 80x160. 
##### Result 
![[Development/Additional Stage/Art/sir chicken digby ceaser.png]]
![[Development/Additional Stage/Art/sdcc_punch.png]]
![[Development/Additional Stage/Art/sdcc_kick.png]]
I have resized this image such that it fits.

#### Player 
With this direction I wanted to also re-create Ginger from the same skit. He is often written as Sir Digby Chicken Ceaser's side-kick and weaker counterpart, going along with any ridiculous plan Digby comes up with. This could possibly add a sense of drama between friends or just silly nature into the game. 
##### Reference Image 1
![[ginger ref.png]]
I will use this as a reference image with Krita's system for this. As a result I will not need to find hex values in this image.
##### Result 
![[Development/Additional Stage/Art/ginger.png]]
![[Development/Additional Stage/Art/ginger_kick.png]]
![[Development/Additional Stage/Art/ginger_punch.png]]

#### Difficulty Slider 
Although I much prefer the new background (drawn above), it created a lack of room for the difficulty slider and start button. Here is how I will or have addressed these issues:

##### Start Button 
Using a GreenfootImage I have mapped the start button onto the door in the start screen background. This means that when clicking the start button the game starts. 
I like this approach because it gives the game a more natural start, being the player choosing to enter the evidently dubious venue. This could however be problematic for new players who are unsure how to start the game. To resolve this I could add a tutorial or sign saying something like 'Entrance'.

##### Difficulty Slider
Unlike the start button, I have completely re-designed how this functions. Outside the building in the start menu there is now an amusingly designed stand run by a man with three different items. 
![[Development/Additional Stage/Art/maximum aids.png]]
These things are designed to imply an increase in difficulty with each step right. First is some half finished, broken glasses of apple juice, then to the right of that a full glass and finally a luminous green bucket. This hand:
![[Development/Additional Stage/Art/hand.png|74]]
will move from left to right under each of these wares. This makes the difficulty-by-thirds system far more obvious and adds to the style of the game.
To ensure that my methods were functioning as intended for finding the appropriate difficulty via hand position, I used the `colour_by_third()` method one last time:
![[new slider testing.mp4]]
[[new slider testing.mp4]]
Thankfully everything matched up so I removed the method as it will no longer be used. 
This new system may make the exact difficulty a little ambiguous for new players, so in future I will address that with a more user friendly  GUI. 
### Fixing the Sprite Scaling 
To fix the sprite scaling system for the enemy, I have designed a framework where the sprites and their sizes are loaded for a `Person` at the constructor level. 
![[sprite system.svg]]
This also makes image changing everywhere much easier because the scaled version is already stored in a global variable. 
As a result of this ease of use, I have decided to implement this in the `Player` class where `IMAGE_SCALE=1`.
![[sprites.mp4]]
[[sprites.mp4]]
### Next Steps 
Due to the impending code deadline on this project, I decided to leave everything there. This means that there are of course some features which I feel could improve my game but have not been implemented. The following list is of features desired both by myself and my target audience from my design survey. 

| Feature                    | Explanation                                                                                                                                                                                                                                                       | Survey Rating | Limitation                                                                                                                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Additional Attacks (moves) | Each `Person` could have a greater range of attacks such as a flying kick.                                                                                                                                                                                        | $8.80$        | This would require more sprites and cases for collisions, damage and knockback.                                                                                                                    |
| 'Combo-Moves'              | By rapidly entering in a combination of buttons or mouse-clicks the player's avatar would perform a special move with more damage and special effects.                                                                                                            | $8.50$        | A player may accidentally perform unwanted moves by clicking too fast. It would also add an unnecessary level of complexity to both the code and the game.                                         |
| Character Customisation    | An new menu allows the user to add to their avatar cosmetics such as clothing, headwear or hair colour.                                                                                                                                                           | $7.20$        | This could have been an entire game in itself, it would require a great amount of extra time. I would also have to draw enough sprites for it to feel worth it, which is also very time consuming. |
| Exponential Knockback      | The knockback applied starts at 0 after a period of not attacking. Each extra attack adds an exponential amount until an identified break in the attacks when the sum of this knockback is applied, popular in games such as Street Fighter and Super Smash Bros. | $7.60$        | I would have really liked to implement this feature, which would not be too difficult. If I had more time I would.                                                                                 |
