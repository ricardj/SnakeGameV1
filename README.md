# SnakeGameV1

A Processing arcade game where you control a hexagon-based snake with your mouse and eat as many worms as possible in 60 seconds.

## Gameplay

- **Controls:** Move your mouse to guide the snake. If you stop moving the mouse, the snake keeps moving forward in its current direction.
- **Screen Wrap:** If the snake goes off-screen, it reappears on the opposite side.
- **Objective:** Eat as many worms as possible within **60 seconds**. Each worm eaten increases the snake's length by one hexagon.
- **End & Restart:** When time runs out, the final number of worms eaten is displayed on screen. Press any key to start a new game.

## Project Structure

- SnakeGameV1.pde — Main Processing entry point (setup, draw, keyPressed).
- GameBoard.pde / GameState.pde — Core game loop, state management (INITIALIZING, PLAYING, END_GAME), and input handling.
- Snake.pde / SnakePortion.pde / Mover.pde — Hexagon snake segments and mouse-following movement.
- Worm.pde — Collectible worm spawning and rendering.
- GameDisplay.pde / FinalDisplay.pde — Active HUD and end-of-round score display.
- data/ — Game assets (including enemy.png).

## Getting Started

1. Open SnakeGameV1.pde in [Processing](https://processing.org/).
2. Click **Run** to launch the game.
