# Introduction
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Come back from Easter with a selected game outline.   You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this 

[ App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) 
or    
[ App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)
   
# General Requirements (16 Marks) 
*The student must remove these general features and replace them with a specific game description and list of proposed game features to gain the specified marks.  The deadline is Week 11*

The game must contain the following general features
1. The user can move the spaceship around the screen to collect the coins.
2. The asteroids will move from the right side to the left, they will come out randomly.
2. As the player collects more coins their score goes higher.
3. Every time the spaceship collides with the astroids the users health goes down.
4. The game takes place in the galaxy where you can find the spaceship along with the asteroids and coins.
5. The game will detect if there was a collision between the spaceship and the asteroids.
6. There are sound effects when you hit the asteroids and coins also, as the spaceship can move in all directions.
7. The coins will appear in a random position.

PLEASE GET A GAME WORKING WITH SIMPLE SPRITES FIRST AND THEN ADD ONE OR MORE OF THESE EXTENSIONS.
The majority of the marks > 70% are for a simple working game.
# Game Use Case Diagram (20 Marks)

![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/USECASE%20DIAGRAM.PNG)


USE CASES:

Use Case 1: Game Start

The Game Start use case enables the creation of the screen by instantiating the objects spaceship, coins and asteroids.  The 5 coins are created statically upon game start.  The Asteroids are created dynamically and flow randomly right to left. Use the Arrow Keys to Start the Game.

Use Case 2: Collide with coins

The Spaceship when collides with the coins creates a collision sound with coins and increase the score of the spaceship by 10 points for each coin collision.

Use Case 3: Collide with Asteroids

The Spaceship when collides with the asteroids creates a collision sound with asteroids and decreases the health of the spaceship by 25 points for each asteroid collision.

Use Case 4: Game Won

The spaceship when collided with the coins if it reaches 50 points by collecting the 5 coins in the game. Then the game is declared to be Won

Use Case 5: Game Lost

The spaceship when collided with the Asteroids if it reaches 0 points by colliding with 4 asteroids in the game.  Then the game is declared to be Lost.

Use Case 6: Game End

The Game ends when the score of the space reaches 50 by collecting coins or the health of the spaceship reaches 0 by colliding with Asteroids. Press ESC to exit the Game
# Use Case Descriptions (20 Marks)

Actors

Spaceship:

Space ship object can move in the galaxy forward, left, right.

Coins:

Coin’s object will generate a number of coins in the galaxy when the game starts.

Asteroids:

Asteroid’s object will generate a number of Asteroids dynamically when the game starts.


# Game Class Diagram (20 marks)

![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/App05%20game.PNG)

# Game Testing
## Screen Shots (16 Marks)

![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-19%20at%2014.47.05.png)

![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-19%20at%2014.47.26.png)

![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-19%20at%2014.47.43.png)

![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-19%20at%2014.48.23.png)

## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of loosing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Upgrade the spaceships to different levels.
2. Right arrow can move in circles while the left cant.
3. When you start the game, instructions should pop up.
4. The spaceship can have multiple types of bombs.
5. Time limit for playing the game.