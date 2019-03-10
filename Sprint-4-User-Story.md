---Yuxiao Huang
As a player, I want to place a new type of ship.
   1. The submarine can be placed on the surface or it can be placed on the grid under any other type of surface ship.
   2. The submarine occupies 5 grids. 
   3. If the opposing player hit my submarine by using "the space laser", it will be hit even if it is under another ship.
   4. After all grids of the ship are hit, reminding the ship "sunk".

---------------------------------------------------------------

---Shiyao Wang

As a player, I want to have a new type of ship, in order to have more fun during the game.
1. The ship was named as "submarines".
2. The ship takes 5 grid on the board.
3. The ship has one armored captain square at the head of it.

As a player, I want to have the ability to choose to place the "submarine" on the surface or submerged, in order to give more possibilities for my fleet.
1. If the submarine was placed on the surface, it will just like any other ships.
2. If the submarine was placed submerged, it could be placed "with" other normal ships but actually under them.
3. If the submarine was submerged, it couldn't be hit by the normal attack, but only by the "space laser".

When development was finished, the following test should be applied to the program:
1. If the player place submarine without submerging mode and with other ships, should return false.
2. If the player place --------- with the submerged mode, should return true.

----------------------------------------------------------------------

---HaoChong Pan
As a creator, I want to make a new weapon so that players can use it to hit submarine that is submerged.
1. this new type of weapon is called "space laser".
2. It will be available to use for players after they sunk at least one ship on opponent's player 
3. It's able to hit both surface either above water or submerged. 
4. Regular ship will be hit by 'space laser' too (i.e. Minesweeper, Battleship, ect).

First of all, game will be started by players. Then they start hitting each other's board. player will be able to use new weapon "space laser" if they sunk at least one ship on opponent's board, if player trying to use the new weapon before that, they will be promoted to wait until they sunk one ship. This weapon basically will be used to hit submarine because submarine is not able to be hit if it's submerged.  

--------------------------------------------------------------------------------------------------------------------------

---Shile Song

As a player, I want to move my fleet in the game so that it can make this game more strategic.
1. Set up a new button named "move the fleet".
2. Let user pick go East, South, West, or North.
3. Player can only move their fleet after they sinking two enemy ships.
4. Player can only move their fleet twice in a game.
5. If player choose to move the fleet and pick the direction, fleet will move one grid following the direction.
6. Check the margin error when player want to move the fleet.
7. Check the overlap error when player want to move the fleet.
8. When fleet move, non-sink ship will not replace the moved grid color. (If the moved grid is "Miss", after move is still "Miss")