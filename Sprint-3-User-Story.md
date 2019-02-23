---HaoChong Pan

As a creator, I want to set up 'captain’ quarters' for each ship so that players(opponent) have a higher chance of sinking a ship.
           
1. --Each kind of ships will be placed with a 'captain' quarter' in a different spot of a ship.
           
2. --Each 'captain quarter' only takes one square.
          
If 'captain' quarter' is hit two times, no matter how many squares are left to been hit, the ship sunk immediately. 

---------------------------------------------------------------------------------------------------------------------

---Shiyao Wang

As a player, I want to Launch a "Sonar Pulse", so that I could have advantages on spotting opponent's ship. The detail of the designs are on blow:
1. The sonar pulse should reveal a rhombus area on the board to show the information on the board:
    1. If the square is a free square, then it should be displayed as gray.
    2. If the square is an occupied square (by ship), then it should be displayed as black.
    3. The "captain quarters" **shouldn't** be displayed by the sonar pulse.
2. The sonar pulse could be deployed only **after** successfully sinking the first opponent's ship.
3. There should be **at most 2** sonar pulse in the game.

When finishing the raw development of the user story, the following test should be applied to the program:
1. Before sinking the first opponent's ship:
    1. The program should return fail and display the message on the log window if the player uses the sonar pulse.
2. After sinking the first opponent's ship: 
    1. The program should return true and display the message on the log window if the player uses the sonar pulse.
    2. If the square in range of pulse, then the content should be displayed, except the captain quarters.

---------------------------------------------------------------------------------------------------------------------
---Shile Song

As a player I want to check whether the "captain" correct responding to each ship.
1. Assume all ships are placed.
2. When we first shoot a place where in the deck of the ship. There is showing as "miss".
3. We can re-shoot the place where is showed as "miss" and signed captain's square.
4. If player shoot captain's square several times and up to it's margin of tolerance.
5. Reminding the ship "sunk".

----------------------------------------------------------------------------------------------------------------------
---Yuxiao Huang

As a player I want to launch two sonar pulse in a game.
1. The sonar pulse can be launched in anywhere.
2. The influence range of sonar pulse is 3 and gradually delay.
3. Player can see the opponent ships if the ship appears in the sonar pulse range.
4. The opponent ships shown as color gray.
5. Sonar pulse only can use two times in a game.