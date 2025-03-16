
<center><img src="snake-game/Snake-v1-x800.png"/></center>


## Snake Game for Touch Portal

This is a functional game of Snake that can be played on a connected Touch Portal device.
The snake movement can be controlled either via the on-screen buttons, or better yet using a keyboard or gamepad/joystick.

The game package consists of a Touch Portal page for displaying the game interface as well as several Flows and global Values
used to actually run the game. Everything is included with the importable Touch Portal page available here.

Short gameplay video on YouTube: https://youtu.be/QyDsiccH7uM

## Requires
* Touch Portal Pro.
* **Dynamic Icons** Touch Portal plugin: https://github.com/spdermn02/TouchPortal-Dynamic-Icons<br>
  (this is used to generate the game images)

## Recommended
* **Device Input** Touch Portal plugin: https://github.com/mpaperno/DeviceInput-TouchPortal-Plugin <br/>
  (optional for keyboard/game controller support)

## Download & Install
* Snake Game Page (includes all Flows & Values): [Snake_Game-v1-landscape.tpz2](snake-game/Snake_Game-v1-landscape.tpz2)

Import the downloaded page into Touch Portal from the page "gear" icon menu (next to where all the pages are selected). Make sure that all the attached
Flows and Values are also imported.  There should be 3 Flows and 12 Values altogether.

Unfortunately TP doesn't keep the original folder structure when importing Flows and Values, so they will all end up in the main/root folders of the
Flows and Values tabs respectively. All the names for these start with "Snake" and the Values also all share the same olive color.
Feel free to move these into sub-folders of your choosing, if you wish.

**Make sure the _Dynamic Icons_ plugin is also installed.** Without it you will see the intro screen but not the actual game once started.

If you do not own the Touch Portal "Edges Graphics Upgrade" then the game screen will be missing some button outlines. This is purely cosmetic and will not affect game play.

## Controls
* The "START" button will start a new game or can be used to quit a game already in progress. After starting the game with this button,
  an initial direction input is needed to get the snake actually moving.
  * If using keyboard input, the game can be toggled using the <kbd>SPACE</kbd> bar.
  * If using a game controller, the game can be toggled using <kbd>Button 1</kbd>.
* Direction/arrow keys will change the snake's direction of movement.
  * If using keyboard input, snake direction can be set using the W/A/S/D and/or cursor (arrow) keys.
  * If using a game controller, the direction pad (on a gamepad) or the 1st view hat (on a joystick) can be used instead.

Note: If using keyboard controls, keep in mind that the inputs (key strokes) are not "trapped" by the _Device Input_ plugin and will still be sent to whichever
application is currently focused on your computer. You may want to open a text editor or some other app where WASD/cursor/space keys will not affect anything important.

## Tips

* "Game Speed" setting controls how quickly the game runs. Default is 10Hz, which is challenging when using the on-screen buttons (vs. keyboard or game controller).
  It can be changed while the game is running.
* "Grid Size" controls how many tiles are used (each snake segment uses one tile, as does the food). Default is 19 by 19 tiles (currently the grid is always square).
  This can also be changed while the game is running (though may cause a crash if shrinking the grid will put the snake out of bounds).
* "Tile Resolution" determines how many image pixels are used to draw each game tile. Default is 16px. Changes only take effect when the game is (re)started.<br/>
  This setting combined with the Grid Size determines the overall image size which is generated for the game.
  More pixels will look better (sharper) on larger screens, but will take more time to transmit and display, which may cause the game updates to lag or stutter.
* "Exit" button at top right returns you to the TP main page.

All settings are reset to defaults when TP restarts (they're stored as Global Values and TP doesn't preserve current values between restarts but reverts them to defaults instead). This includes the saved high score as well.

**If the game lags**:
* Try reducing the Tile Resolution and/or Grid Size settings.
* Try _increasing_ the game speed.
* If it lags when the snake turns, try turning off the sound effects (the "speaker" switch above Start button).
* Use a wired connection between Touch Portal desktop and device (either a wired LAN or Android via USB).
* Experience on iOS devices may be lacking... my iPad gen 5 can't handle it most of the time, but maybe something newer will be better. 🤷‍♂️

## Internals

Some of the buttons on the page are required and others are simply to control game options.

* The main "screen" button is responsible to kicking off the main Snake Flow and displaying the game image and other status details.
  It is required (but can be resized).
* The "START" button simply toggles the "Snake.Running" Global Value on/off. Required but easily replaced.
* The "EXIT" button is simply to return to the main page.
* The direction buttons at the bottom control the snake movement. They're required if no other control method is available.
* The "Keyboard" and "Joystick" switches at bottom right are effective only if the _Device Input_ plugin is installed.
  They toggle keyboard and game controller input reporting, respectively. Current connection status is shown in the little "screens" below the switches.<br/>
  The "joystick" switch will try to connect to the first gamepad available, if any (edit the button to specify a device).<br/>
  **These buttons also contain the logic for parsing keyboard/controller inputs and turning them into game commands.**
* All other buttons just either display or change current game settings.

There is a "just in case" limit to how many iterations the game will run before automatically stopping. This isn't technically required and is included just
as a fallback to prevent the game running "forever" if it was started but the snake never started moving (so would never crash/end the game otherwise), or in case
something else went wrong in the Flow logic.
This limit is set in the _Snake.Max.Iterations_ global Value. The default is 25,000, which is ~41 minutes at game speed of 10 Hz (one iteration every 100ms),
but would be less total time at faster game speeds.
The actual check for exceeding maximum iterations is inside the main "Snake" Flow, and could be disabled.


## Credits
This is an original creation by Maxim (Max) Paperno, with the following exceptions:

Icons used:
* "Skeumorphic Buttons" by _MachineAbuse_ from https://community.matricapp.com/deck/349/skeumorphic-buttons
* "Distressed" buttons and LCD backgrounds by _Kal_ and/or _remi111_ found at https://community.matricapp.com
* Toggle switches - author unknown, no license or credit found, presumed as public domain.

## Copyright & License
**This Touch Portal Page and accompanying Flows are free to use and modify but are distributed under license.**
**All modifications and distributions _must_ give credit and links to the original.**
**Any sale or promotional use of this work, or any derivative work, is strictly prohibited.**

Copyright Maxim Paperno, all rights reserved.

This program and associated files may be used under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

A copy of the GNU General Public License is included in this repository and is also available at http://www.gnu.org/licenses/.
