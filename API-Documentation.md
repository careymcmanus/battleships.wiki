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