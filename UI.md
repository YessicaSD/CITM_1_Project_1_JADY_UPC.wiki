# Page index

> [Menus](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/UI#menus)

> [Transitions between menus](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/UI#transitions-between-menus)

> [Cinematics](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/UI#cinematics)

> [HUD Analysis](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/UI#hud-analysis)

# Workflow of menus
You can find the UI sprite sheets [here](https://github.com/Dasanch/Project_1_JADY_UPC/tree/master/Sprites/UI).

## Menus

The game has the following menus:
(You can see screenshots of the menus on the diagram at the next section)

**- NEO GEO MENU:**
A menu with the NEO-GEO LOGO and black background.

**- TITLE MENU:**
A menu with the title of the game (Last Resort). It displays behind the title the number of credits the player has inserted.

**- CONTROLS MENU:**
A menu which shows the player the controls of the game.

**- PLAY MENU:**
The menu where the player can actually control its spaceship. In this menu, he can go through 5 levels. The transition between levels occurs when the player kills the final boss of every level.

**- READY MENU:**
A menu with a "ready" message in the center and black background.

**- CONTINUE MENU:**
A menu with a "continue" message in the center and a counter for how many seconds the player has to insert coins if he/she wants to continue playing. It starts from 9.

**- GAME OVER MENU:**
A menu indicating that the player has lost.

**- HIGHSCORES MENU:**
A menu that displays the best scores of people who have played before.

**- PREVIEWS MENU:**
A menu that shows pre-recorded gameplay of the game.

## Transitions between menus

All this screens transition between each other in the following way:

![UI Transitions](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/UI2.png)

When you start the game, you are received with the NEO GEO menu.

1- When the animation and sound of the NEO GEO menu finishes, the player gets taken to the TITLE menu.
From the title menu, it can go in two different directions

2- If the player inserts credits and presses the start button or waits for 30 seconds, they will be brought to the Controls menu.

3- If after 7 seconds, the player doesn't insert any coins, the screen will transition to the preview menu.

4- After showing the controls to the player, they will be brought to the play menu.

5- If they are killed, but they have more than 0 lives, they will be brought to the ready menu.
This transition doesn't occur in 2 player mode.

6- If they are killed, but they have 0 lives, they will be brought to the continue menu.
In the play menu, in one player mode, if the player dies when he/she is at 0 lives, the game will transition to the continue screen.
In the play menu, in two player mode, if both reaches die with 0 lives, the game will transition to the continue screen.

7- After some seconds, they will spawn in the latest checkpoint they found.

8- If they press the start button while having credits, they will be able to go to the ready scene and after that, start from the beginning of the level.

9- If the timer runs out, they will be brought to the game over menu.

10- After that, they will be shown the high scores. If they finish the game two times, they will be able to insert their scores in the highscores menu.

11- After some seconds of gameplay previews, they will be able to see the high scores of other players.

12- If they insert coins while on the previews menu, they will be brought back to the title menu.

13- If they insert coins while in the high scores scene or if they are coming from the game over menu, they will be brought to the title menu.

14- If after having watched the previews and the high scores they still haven't entered any coins, they will be brought to the neo geo menu.

## Cinematics

Apart from all these menus, the play menu features 2 cinematics.

- Beginning cinematic
You can see this cinematic when you start the game. You can skip it by pressing the attack button. Is shows the spaceship flying over the city's road.

![Initial cinematic](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/InitialCinematic.png)

- End cinematic 1 

This message appears when you beat the game for the first time. Its background moves slowly as the message appears.

![End cinematic](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/First%20ending.png)

- True ending

You can see this cinematic if you complete the game two times in a row. First of all, it displays a message.

![1](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding1.png)
![2](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding2.png)

Then it shows you your spaceship flying vertically.

![3](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding3.png)

The spaceship will fly upwards and leave the screen for a moment and the background will cut in half and open to reveal the credits.

![4](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding4.png)
![5](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding5.png)
![6](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding6.png)
![7](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding7.png)
![8](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding8.png)
![9](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding9.png)
![11](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/SecondEnding11.png)

## HUD Analysis

![Last Resort HUD](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/UI/HUD.jpg)

The HUD has the following parts:

1- Player's 1 current score.

2- Player's 1 number of lives.

3- Top score.

4- Player's 2 current score.

5- Player's 2 number of lives.

If there isn't a player 2, an "Insert Coin" message will appear blinking, instead of the player 2 score and lives.

6- Player's 1 power indicator. It fills as the shooting button for the player 1 is held. When its maxed out, letting go that button will throw the player's 1 unit.

7- Player's 2 power indicator. It fills as the shooting button for the player 2 is held. When its maxed out, letting go that button will throw the player's 2 unit.

8- Number of credits remaining.

|[Previous page](Design)|[Return to home](Home)|[Next page](Audio)|
|---|---|---|


