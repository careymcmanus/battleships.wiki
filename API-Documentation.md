# DiscoveryController.vb
handle discovery phase<br>

## HandleDiscoveryInput

Handle input during discovery phase <br>
if you press esc you will go to the game menu, if you press left clikc, it will call doattack function <br>

## DoAttack

Attack the Location that the mouse is over <br>
it tracks the cursor and check if the player is in the playing field or not. Then it call Attack function <br>
Mouse= tracks mouse position <br>
row= limits player row so that the player can only attack in the playing field <br>
col = limits player column so that the player can only attack in the playing field <br>

## DrawDiscovey

Draws the game during the attack phase <br>
iT Draws the playing grid; the message and also the score <br>
SCORES_LEFT:  Score  <br>
SHOTS_TOP: Shots Score <br>
HITS_TOP : Hits count <br>
SPLASH_TOP : Spash count

# DeploymentController.vb
This handles the player actions during the deployment phase of the game

## HandleDeploymentInput
Handles the start of the game where the ships are placed on board, random placement can be selected<br>
_currentdirection - sets placement of ships from vertical to horizontal<br>
selected          - hold the selected ship<br>

## DoDeployClick
Deploys a ship to a part of the board where mouse pointer is placed<br>
mouse - used to record mouse position<br>
row   - used to record row of game board where mouse is on<br>
col   - used to record col of game board where mouse is on<br>

## DrawDeployment
Draws the deployment screen showing the field and the ships the game deploys for the player<br>
_currentdirection - used to draw the game according to ship allignment<br>
i                 - count of the number of ships<br>
sn                - ship name<br>

## GetShipMouseIsOver
Gets the ship the mouse is currently over in the selection panel<br>
sn - ship name<br>
i  - count of the number of ships<br>

# EndingGameController.vb

## DrawEndOfGame
Draw the end game screen showing the win/lose state<br>
toDraw           - sets the size of the rectangle showing the text<br>
whatShouldIPrint - holds the text saying "YOU LOSE!" or "--WINNER--"<br>

## HandleEndOfGameInput
Handles the input during the end of the game. Any interaction will result in it reading in the high score

# GameState.vb
GameState shows the state of the game play. Used to control actions and view displayed to the player

# GameLogic.vb
Opens the graphic window, loads resources, plays background music, handles user input and draws screen