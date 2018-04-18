# DiscoveryController.vb
handle discovery phase

Function

## HandleDiscoveryInput

Handle input during discovery phase
if you press esc you will go to the game menu, if you press left clikc, it will call doattack function

## DoAttack

Attack the Location that the mouse is over
it tracks the cursor and check if the player is in the playing field or not. Then it call Attack function
Mouse= tracks mouse position
row= limits player row so that the player can only attack in the playing field
col = limits player column so that the player can only attack in the playing field

## DrawDiscovey

Draws the game during the attack phase
iT Draws the playing grid; the message and also the score
SCORES_LEFT:  Score 
SHOTS_TOP: Shots Score
HITS_TOP : Hits count
SPLASH_TOP : Spash count