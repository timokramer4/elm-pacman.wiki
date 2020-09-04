# Requirements PacMan
## Playing field
*  [x] There should be a static board, which does not change.
*  [x] There shall be a tunnel on both sides of the board, which shall act as a portal to the other tunnel.
## Player
* [x] There shall be a movable player, which can be controlled by keystrokes (arrow keys).
* [x] The PacMan should open and close his mouth when eating items.
## Opponents
* [x] should contain four opponents, which move in relation to the player and differ in color (AI)
    * [x] Blinky (red) = aims directly at the current PacMan position
    * [x] Pinky (pink) = targets always 2 fields before PacMan
    * [x] Inky (light blue) = aims at two fields in front of PacMan (in direction of movement), calculates the distance from Blinky to this point and doubles this value
    * [x] Clyde (Orange) = if PacMan is closer than 8 fields, it targets it directly, otherwise it stays in the lower right corner
* [x] If a spirit touches the PacMan, it loses a life.
* [x] The ghosts should each have an OWN item counter, which determines when they start
    * [x] Blinky: direct
    * [x] Pinky: from 0 items
    * [x] Inky: from 30 items
    * [x] Clyde: from 60 items
* [x] After PacMan has lost a life, the ghosts have a common counter:
    * [x] Pinky: from 7 items
    * [x] Inky: from 17 items
    * [x] Clyde: from 32 items
* [x] From the third level on, all ghosts start right after the game starts
* [x] If PacMan doesn't pick up any items for 3-4 seconds, then a ghost should be sent on its journey
* [x] The eyes of the ghosts should look in the "normal" mode into the direction of the ghost.
## Game objects
#### Items
* [x] Each path should be equipped with items that can be collected.
* [x] By collecting each item the score should increase by 10 points
#### Power pills
* [x] There should be 4 force pills statically distributed in the game
* [x] Collecting a power pill should increase the score by 50 points
* [x] As soon as a power pill is collected, the ghosts should turn blue for 10 seconds
* [x] During this time PacMan should be able to catch the ghosts.
* [x] With a captured ghost the score should increase --> with the first one by 200, with the second one by 400 etc.
* [x] Once a ghost is caught, it is supposed to go back to prison.
* [x] When the spirit is sent to prison, it shall become two eyes.
* [x] After a ghost is sent to prison, it should come back from prison as a normal ghost.
* [x] For the last three seconds, the spirit should always flicker white to signal the PacMan that the hunting phase is soon over.
#### Fruits
* [x] Fruit should be displayed twice in the game.
* [x] These should always be placed statically directly under the prison.
* [x] Fruits should be visible for 10 seconds.
* [x] When you have collected a fruit the score should increase.
    * [x] 100 points in 1st level (cherry),
    * [x] 300 points in the 2nd (strawberry),
    * [x] 500 points in 3rd and 4th (orange),
    * [x] 700 points in 5 and 6 (apple),
    * [x] 1000 in 7th and 8th (grapes),
    * [x] 2000 in the 9th and 10th (Galaxian spaceship),
    * [x] 3000 in the 11th and 12th (bell),
    * [x] always 5000 points from the 13th level (key)
## New Level
* [x] After all points have been collected, the level should be considered completed
* [x] The ghosts should be set back to the start position
* [x] The items should be redistributed in the game.
* [x] The power pills should reappear in their places.
* [x] In the new level, other fruits should now be displayed.
## General
* [x] Every game should start with three lives
* [x] When all lives are consumed, the game should report "Game Over
* [x] As soon as a game element is collected, the score of this element is displayed for 4 seconds
## Game music
* [x] When the game starts, there should be a 3.5 second start phase.
