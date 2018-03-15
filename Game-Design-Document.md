# BattleShips Game Design Document
## Team and Title Details
### Title : Battleship: Bang-Bang
<b>Endru Joshua, 101076510<br>
QUANG HUY BACH (Huy), 101426623<br>
Pasindu Ashen Devinda Wijayapura, 101362879<br>
Carey McManus, 7381247 </b>
## Overview of Gameplay
 Battleship is a two player guessing game that takes place on the sea. Each player controls battleship and each turn, player will try to shoot down the other player's battleship. The game is based on paper and pen,  so the visual will be very simple with grid based board and simple battleship model and the audio that will be used will be audio that fit the context which is sea and sail boat. This project will be built using github as the repositories and c# for coding. 
## Game screens and flow


When the player turns the game on for the first time, the splash screen will play which will constitute of a short animation introducing the game<br>
The main menu will be displayed after the splash screen is finished<br>
The main menu will contain a number of options for the player to select from:<br>

Resume Game<br>
                - this option will take the player back to the last saved state<br>
                - This allows a player to exit and come back and continue at a later time<br><br>
Start New Game <br>
               - this option will start a new game<br>
               - When Start New Game is Selected the player will see two boards divided into grids<br>
               - One Grid will display the player's ships and the other grid will show where the player will attack                <br>
               - The screen will also have options to start a new game or quit<br><br>
Settings      
               - this option will allow the player to change and adjust settings<br>
               - adjust volume<br>
               - change grid size<br>
               - adjust colors<br><br>
High Score     
               - this option will allow the player to view high scores<br><br>
Exit  
               - this option will close the game window<br>
               - the end credits will play showing the names of the people involved in the design and development of               the game<br>


## User Interface
## Gameplay
- For 2 people
- Every age
<table>
<tr>
<th>No.</th>
<th>Size</th>
<th>Number</th>
</tr>
<tr>

<td>1</td>
<td>1x1</td>
<td>4</td>
</tr>
<tr>
<td>2</td>
<td>1x2</td>
<td>2</td>
</tr>
<tr>
<td>3</td>
<td>1x3</td>
<td>2</td>
</tr>
<tr>
<td>4</td>
<td>2x2</td>
<td>1</td>
</tr>
<tr>
<td>4</td>
<td>1x5</td>
<td>1</td>
</tr>
</table> 

The game Is played on four 10x10 grids, two for each player. The grids are identified by letter and number in columns and rows by order. On one grid, the player arrange their own ships and records of shots by the opponent while the other grid is used to record their own shots.

Before the gameplay, each player have to secretly arrange theirs ships on a grid. 10 ships occupy a number of squares on the grid, standing either horizontally or vertically. The number of squares for each ship is described by the above table. Ships are not allowed to overlap and no ships can stand right by side, which means each of them has to be separated by at least one square.

After ships have been positioned, the game goes. The screen shows two grids on the screen, the right grid show the position of his/her own arrangement of ships and records of the opponent’s shots. The left grid records his/her shots. In each round, each player take a turn to take a target square (called a shot) t

## Assets