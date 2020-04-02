## Blockgame-99

[Play here](https://zachary-lyons-website.web.app/tetris/index.html)

![main](assets/main.png)

### Background

Blockgame-99 is a browser based spin-off of the classic game tetris crossed over with the beloved battle royale genre. It was written in JavaScript to handle the game logic and uses Canvas for 2D rendering.

### How to Play

Move your blocks around and avoid stacking them too high by maneuvering your blocks left and right with the arrow keys. Spin to win by using 'Q' and 'E' to spin you blocks as they fall so that they will be in the best postion to make a row and score major points!.

### Features

#### 2D Rendering
All 2D rendering is done using the HTML5 Canvas. By drawing block objects over the grid that I used to represent the playspace, I was able to detect all collisions between the blocks, and seperately handle collision fo the play space and scoring points.


#### Points
While you play blockgame-99 you score points by clearing rows, the more rows that you clear at once will increase the multiplier used to score points based on the number of tiles cleared, so be sure to save up for maximum pointage! These points are also scoped to each individual player object so you can see all of your opponent's folly as they try and defeat your skillz

#### Websockets and online play
Part of the design constraints of building blockgame-99 was using no libraires or frameworks. So in order to introduce online functionality, I coded up some vanilla websockets to form connections between clients on the same internet network.
