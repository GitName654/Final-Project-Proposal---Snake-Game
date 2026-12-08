SNAKE PROJECT

GITHUB LINK: https://github.com/GitName654/Final-Project-Proposal---Snake-Game.git

YOUTUBE LINK: https://youtube.com/shorts/RIvyON4KDrA?feature=share

This project is essentially the snake game, where there is a snake that you control and a point system that randomly spawns points across the game-field. 
Every time that the snake collides with the point is updates the game score and it lengthens the length of the snake that you control by one. 
There is no clear win condition of this game and essentially you just try to achieve the highest score that you can possible manage without losing the game.

The lose conditions of the game are simple
  - if the snake collides with the wall of the window the program enters a lose state where you can no longer play and the points that you've amassed are printed onto the screen
  - if the snake collides into its own body instead the program will still enter a lose state where you can no longer play and the points that you've amassed are printed onto the screen
There is some additional functionality to this game and that's with the inclusion of special food which holds unique properties compared to the regular points that the snake is able to consume
  - Upon collision with the special food the snake will instead shorten in length by one and colliding with this point does not increase or decrease the amount of points that you've accumulated within the game
  - It's useful for prolonging the playtime of the game as it makes it easier for the player to avoid colliding with themselves or the wall triggering the game over function

FILES
inside of this GitHub are the Markdown file, Text file, and Python code file
  - MARKDOWN FILE
    - proposal.md
      - States the project proposal that I've written down on what this game would be as well as a timeline and goals of what I hope to achieve in making this game
  - TEXT FILE
    - Requirements.txt
      - Lists the third party features that were used in the creation of this project
  - PYTHON FILE
    - SnakeGame.py
      - Includes the code of the game that I've created as well as all the pushes and commits that I've created during the duration of the creation of this project

I think a future area of improvement is improving the point spawning system as sometimes it's not perfect and if you were to play the game long enough the points would have a chance of spawning where the body of the snake is. 
Another improvement would be potentially adding more different types of foods that the snake is able to consume which would have varying effects on the player
