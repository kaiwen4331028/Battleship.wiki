**Coding Standard**

Here, we are using C# as our programming language since we just learn Object Oriented Programming previous semester.

**DeploymentController.VB**

The DeploymentController controls the players actions during the deployment phase. 

**DiscoveryController.VB**

The battle phase is handled by the DiscoveryController. 

**EndingGameController.VB**

The EndingGameController is responsible for managing the interactions at the end of a game. 

**GameController.VB**

The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

**GameLogic.VB**

It is the main program class to run the program

**GameResources.VB**

GameResources is the resources of the program, such as image, sound, music.

**GameState.VB**

The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to
the player.

**HighScoreController.VB**

Controls displaying and collecting high score data.

**MenuController.VB**

The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

**UtilityFunction.VB**

This includes a number of utility methods for drawing and interacting with the Mouse.



## MODEL

**AIHardPlayer.VB**

AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit. 

**AIMediumPlayer.VB**

The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

**AIOption.VB**

The different AI levels.

**AiPlayer.VB**

The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

**AttackResults.VB**

AttackResult gives the result after a shot has been made.

**BattleShipGame.VB**

The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

**Direction.VB**

The direction the ship can be oriented. 

**ISeaGrid.VB**

The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid. 

**Player.VB**

Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

**ResultsOfAttack.VB**

The result of an attack.

**SeaGrid.VB**

The SeaGrid is the grid upon which the ships are deployed.

**SeaGridAdapter.VB**

The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

**Ship.VB**

A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed. 

**ShipName.VB**

The names of all of the ships in the game

**Tile.VB**

Tile knows its location on the grid, if it is a ship and if it has been shot before

**TileView.VB**

The values that are visible for a given tile.

















