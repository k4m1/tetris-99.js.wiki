Tetris-99.js
Prepared by: Zachary Johnson
November 25, 2019

# Summary

## Background
Tetris is a tile-matching puzzle video game originally designed and programmed by Soviet Russian software engineer Alexey Pajitnov. “Tetris 99” a recent addition to the Tetris family allows you to compete against 99 other players, all vying for first place.

## Functionality & MVPs

With this pure javascript version of Tetris 99, players will be able to:
* Join the game and be presented a “room code” that can be shared.
* Play Tetris solitaire
* Join other users rooms via their room codes and compete against them

### In addition, this project will include:

* A production README
*  A modal that explains that game and how to connect to other users

## Wireframes

The application will consist of a single screen with a board score counter, navigation to the GitHub repo, LinkedIn ect. As well as a modal with rules of how to play, your room code and a button to start the game.


## Architecture and Technologies
This project will be implemented with the following technolgies:

* JavaScript for game and websocket logic
* Css for styling and effects

In addition to the entry file, there will be ALOT of scripts involved in this project.

A client folder that contains scripts for:

* Individual player logic || ‘local player’ logic
* A ‘manager’ who oversees the logic to create and destroy player instances
* The main local game logic
* A ‘manager’ for the web socket connections

A ‘server’ folder with scripts for: 
Client, game and, session logic for the websocket connections and managing lobbies

## Implementation Timeline

### Day One:
Implement file structure and basic one player Tetris logic

### Day Two:
Implement the ability to add and remove players to the game as well as generating and displaying session codes

### Day Three:
Implement the ability for users to join other players sessions and battle, style the site and implement performance enhancements.

_Bonus Features_

* Options for different game themes
* ‘funny mode’ where all of the Tetris pieces have real physics
* leaderboards

