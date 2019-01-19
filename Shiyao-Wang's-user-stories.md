As a player, I want to receive feedback from the system after a fire to a specific coordinate, so that I could know the result of the shot. 

1. The system will take the coordinates that the user selected to fire at.

2. The system will check the selected coordinates with enemy ships' coordinates.
    1. If the shot hit the ship, the specific grid will appear to be red and display the battle log that hit.
    2. If the shot missed, the specific grid will appear to be blue and display the battle log that missed.

3. The system will check if all the grid of the ship has all been hit.
    1. If all the grid was hit, then display the battle log that the ship sunk.
    2. If not all been hit, display nothing.

4. The system will check if all ship of the enemy was sunk.
    1. If all ship sunk, the system will display the information that current player has won the game.
    2. If enemy still has survived ship, the system will switch to the enemy player's turn.