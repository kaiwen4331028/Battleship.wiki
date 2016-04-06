**DeploymentController.VB**

The DeploymentController controls the players actions during the deployment phase. 

Line Coding : 171

**DiscoveryController.VB**

The battle phase is handled by the DiscoveryController. 

Line Coding : 68

**EndingGameController.VB**

The EndingGameController is responsible for managing the interactions at the end of a game. 

Line Coding : 37

**GameController.VB**

The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

Line Coding : 335

**GameLogic.VB**

It is the main program class to run the program

Line Coding : 22

**GameResources.VB**

GameResources is the resources of the program, such as image, sound, music.

Line Coding : 265

**GameState.VB**

The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to
the player.

Line Coding : 47

**HighScoreController.VB**

Controls displaying and collecting high score data.

Line Coding : 189

**MenuController.VB**

The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

Line Coding : 270

**UtilityFunction.VB**

This includes a number of utility methods for drawing and interacting with the Mouse.

Line Coding : 270

## MODEL

**AIHardPlayer.VB**

AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit. 

Line Coding : 338

**AIMediumPlayer.VB**

The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

Line Coding : 108

**AIOption.VB**

The different AI levels.

Line Coding : 19

**AiPlayer.VB**

The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

Line Coding : 129

**AttackResults.VB**

AttackResult gives the result after a shot has been made.

Line Coding : 96

**BattleShipGame.VB**

The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

Line Coding : 92

**Direction.VB**

The direction the ship can be oriented. 

Line Coding : 14

**ISeaGrid.VB**

The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid. 

Line Coding : 32

**Player.VB**

Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

Line Coding : 235

**ResultsOfAttack.VB**

The result of an attack.

Line Coding : 29

**SeaGrid.VB**

The SeaGrid is the grid upon which the ships are deployed.

Line Coding : 189

**SeaGridAdapter.VB**

The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

Line Coding : 82

**Ship.VB**

A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed. 

Line Coding : 136

**ShipName.VB**

The names of all of the ships in the game

Line Coding : 12

**Tile.VB**

Tile knows its location on the grid, if it is a ship and if it has been shot before

Line Coding : 126

**TileView.VB**

The values that are visible for a given tile.

Line Coding : 29














