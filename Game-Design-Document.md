# BattleShips Game Design Document
## Team and Title Details
### Title : Battleship: Bang-Bang
<b>Endru Joshua, 101076510<br>
Quang Huy Bach, 101426623<br>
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

![Flow Diagram](https://github.com/careymcmanus/battleships/blob/master/FlowDiagram.png)
## User Interface
<p>On the main screen the user will select from the different options by clicking them with their mouse</p>

<p>In the play screen the user will be able to use their mouse to interact with the settings, exit and highscore options at any time. To play the game the user will only be able to interact with the board during their turn. During their turn the player can use their mouse to select of spot on the grid which indicate where they are bombing.</p>

## Gameplay
<ul>
  <li>For 2 people</li>
  <li>Every age</li>
</ul> 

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

<p>The game Is played on four 10x10 grids, two for each player. The grids are identified by letter and number in columns and rows by order. On one grid, the player arrange their own ships and records of shots by the opponent while the other grid is used to record their own shots.</p>

<p>Before the gameplay, each player have to secretly arrange theirs ships on a grid. 10 ships occupy a number of squares on the grid, standing either horizontally or vertically. The number of squares for each ship is described by the above table. Ships are not allowed to overlap and no ships can stand right by side, which means each of them has to be separated by at least one square.</p>

<p>After ships have been positioned, the game goes. The screen shows two grids on the screen, the right grid show the position of his/her own arrangement of ships and records of the opponent’s shots. The left grid records his/her shots.</p>

<p>In each round, each player takes a turn to shot a target square into the opponent's grid. the opponent will inform whether or not the square is occupied by any ship. If it is a "hit", an O is ticked in that square nd the attacking player has a continuing turn to take a shot, he/she can continue to shot until he/she misses. If it is a "miss", an X is ticked in that square and turning to the opponents' turn.When a ship is gone down, all the square is occupied by it and surroundings are blackhighted in order that the attacking player will not shot to any square a second time.</p>

<p>The game will proceed in a series of rounds until all ships of a player are sunk, then their opponent wins.</p>

## Assets
- Images:
    - Image for board
    - Images for battleships
    - Image for explosions
    - Image for misses
    - Image for sunk battleships


- Sounds:
    - Intro Sound
    - Explosion Sound
    - Miss Sound
    - Victory Sound
    - Loss Sound