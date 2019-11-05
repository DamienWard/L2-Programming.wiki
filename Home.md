**Program** = Road Cross

****how to play..****

You start off as a person on the side of the road and your main objective is to be able to cross the road and get to the other side without getting hit by the cars that are driving along the road you are trying to cross. you will start off on some grass at the bottom of the screen and you will have to make it to the other patch of grass on the top of the screen and then go through the top of the screen to be able to pass. In between these two patches of grass there will be a road and multiple cars (around five) will be driving constantly from left to right. The position of the cars will be random each time, so once a car has gone from the left of the screen to the right it will re-appear in a different position. You will be able to appear on each end of the screens once you exit the other. For example; if you go to the edge of the screen on the right and you then start to leave the end of the screen you will start to appear on the left side of the screen. Same goes if you are on the edge of the left screen. You have three lives, and if you get touched by a car from any angle you will lose a life from the top of your screen and you will re spawn and the bottom again - which is the same position you started at. Once you have got hit three times, your lives will say '0' and you will re spawn in the same position as you re spawn when you die in. If you make it to the other side with any lives left you exit the top of the screen. Once this is done, you will re-appear a the bottom of the screen allowing you to carry on the game until you die.You will also have a score in the top left corner of the screen. The score will be calculated by the amount of times you "pass the level" which basically means how many times you make it to the top of the screen. Once you make it to the top and have exited the edge of the screen a "1" will appear on your score. Each time you pass the level your score will go up by one. This will also keep happening until you have lost all three lives. Once all three lives are lost, your score will then reset and start back at "0". Once you first enter the game, you will be asked for your name (this will appear at the end if you pass also), then you will be asked for the difficulty you would like, Easy Medium or Hard. Depending on the difficulty, this will control the speed the cars are moving across the screen. If selected "Easy" the cars will move across the screen at a slow kind of rate. There will be five cars in total. This allows the user to have a chance at passing the level. If selected "Medium" there will be five cars again, but this time moving at a faster rate which causes it to be more challenging for the user. If selected "Hard" there will be six cars again but moving at a rapid rate, causing it to be near-impossible to pass the level with three lives left. 


****how to win..****

Make it to the other side of the road as many times as you can and get a high score.

****how to lose...****

Get hit by a car three times, causing you to re-spawn at the bottom of the screen again.



Planning:  

 

List of variables you will need (copy paste from your code but simplify) 

 

Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed 

 

gameRun = true // this is for running game and game over 

 

Array  

Enemies (old muliple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy obejct into enemies array 

 

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  

 

 

 

 

Relevant implications:

- Aesthetic, as it allows the viewer of my program to understand the concept straight away. It is also appealing to the eyes, allowing the person playing the game to like it visually, enhancing the amount of fun taken to play.

- functionality, as the code is very easy to understand and is easily controlled. All the code can eb read from someone from the outside world that doesn't knwo anything about coding