# Introduction
This app will create a simple 2D game similar to Pac-Man where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console, or Desktop using iOS, Android, Windows, Linux, PS4 or Xbox.

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Come back from Easter with a selected game outline. You can start the game from scratch with a new MonoGame project (see the videos for week 9) or take a copy of this [ App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) 
     
![MonoGame](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20MonoGame.jpg)
# General Requirements (16 Marks) 
*The student must remove these general features and replace them with a specific game description and list of proposed game features to gain the specified marks.  The deadline is Week 11*

This very simple game will have the player roaming around a grassy field, making sure that they avoid any enemies coming their way to cause harm, and coins floating on the map can be picked up to increase the player's score. Should an enemy attack the player, the player's health will gradually diminish and their life will be lost once their health gauge reaches 0%, leading to a game over and therefore losing the game. However, the player will have the ability to fire projectiles at enemies to defeat them, so they can either run away from the enemies or attack them head-on. Once the player collects enough coins and gets their score to a certain level, they will win the game. 

Proposed game features include:
1. The player moving a character around the screen using the arrow keys on their keyboard, walking over coins to increase their score, as well as running away from any enemies chasing them.
2. Enemy sprites constantly approaching the player to cause harm, damaging their health if they managed to land a hit and should the player's health go down to 0%, they will lose.
3. The background for the game set to a grassy field with the resolution fixed to 1280x720.
4. Collision detection between the player and coins (increasing score), player and enemy sprites (decreasing health or removing enemy sprites if they get hit by the player's projectiles), player and the game's boundary walls (unable to move past that point) etc.
5. Animations for the player when walking in 4 directions, sound effects when coins are picked up, projectiles are fired, enemies hit the player and the player winning/losing, as well as background music. 

#  Extra Features
By far the simplest game to go for is one where each sprite is simply a single image, and the player controlling the player sprite can only move in 2 or 4 directions.  The following extra features are ranked in order of difficulty.
1. Player or other Sprite moves in all directions.
2. Sprites with a single animation
3. Sprites with one animation for each of the 4 directions.
4. Sprites with unlimited animations.
5. Firing projectiles or spawning enemies.
6. Spawning animated enemies.     

PLEASE GET A GAME WORKING WITH SIMPLE SPRITES FIRST AND THEN ADD ONE OR MORE OF THESE EXTENSIONS.
The majority of the marks > 70% are for a simple working game.
# Game Use Case Diagram (16 Marks)
*This must include all the proposed features, your tutor must mark it in week 11 before coding starts*<br><br>

![](https://github.com/Tyronne282/App05_MonoGame/blob/master/Documentaion/Monogame%20Use%20case%20Update.png)

| Use Case | Actor | Description |
|:---:|:---:|-----|
| Move Character | Player | The player can move their character using the arrow keys, moving in 3 directions (up, left, right) and they can't go beyond the boundary. If they try to, it'll act as an invisible wall preventing them from going further. |
| Spawn Coin | Computer | The game will spawn coins when a new platform comes onto screen onto the screen, with coins being different colors with copper being 10 points, silver being 50 points and gold being 100 points. |
| Spawn Enemy | Computer | The game will spawn enemy sprites on random platforms and if the player touches the enemy they will lose points. |
| Move Enemy | Computer | After an enemy has been spawned, they will move back and forth at a random pace. |
| Play Music | Computer | As soon as the game starts, background music will be played. |
| Pick Up Coin | Player | The player can collect coins by walking over them, which will play a sound effect and remove the coin from the screen. |
| Increase Score | Player | When the player picks up a coin, their score will be increased based on the coin, and this change is reflected in the player's HUD showing their current score. Should they reach a certain score threshold (currently set to 500), they will win the game. |
| Damage Player | Computer | If the enemy then manages to land a hit on the player by touching them, the player's health will decrease and this will be shown on their HUD. If their health drops all the way to 0, the game will end. |
| Fire Projectile | Player | The player can press the space bar to fire projectiles. |
| Move Projectile | Player | When the player holds down the space bar, projectiles are fired in a straight line from where they are currently positioned. |
| Damage Enemy | Player | If the player fires projectiles that hit an enemy, the enemy will be killed and disappear from the screen. |
| Win Game | Player | When the player has picked up enough coins to get to 500 points they win the game |
| Lose Game | Player| When the player health reaches 0 then they lose the game and have to restart the game |
# Game Class Diagram
## Initial Software Design (20 Marks)
*This must be created before coding starts and your tutor should mark it before you start coding in week 11*<br><br>
![App05 Initial Class Diagram](https://github.com/BNU-CO453-JasonH/App05MonoGame/blob/master/Documentation/App05%20Initial%20Class%20Diagram.jpg)
## Final Software Design (20 Marks)
*This must be reverse-engineered after coding is completed*
# Game Testing
## Screenshots (16 Marks)
*At least 4 screenshots for the game's start, middle, and end (win and lose)*
## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*<br>
*A live demonstration or video example of losing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension, or limitation
2. Improvement, Extension, or limitation
3. Improvement, Extension, or limitation
4. Improvement, Extension, or limitation
5. Improvement, Extension, or limitation
