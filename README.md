# pong-game

A classic Pong game built with HTML5, CSS, and vanilla JavaScript.

## Features

- **Two-player gameplay**: Player vs Computer AI
- **Responsive controls**: 
  - Control the left paddle (green) with your mouse Y position
  - Alternatively use Arrow Keys (Up/Down)
- **Computer AI**: The right paddle (red) is controlled by intelligent AI
- **Ball physics**:
  - Bounces off top and bottom walls
  - Bounces off paddles with spin based on collision point
  - Speed increases gradually during rallies
- **Collision detection**: 
  - Paddle collisions
  - Wall collisions
  - Out-of-bounds detection for scoring
- **Score tracking**: Real-time scoreboard for both player and computer
- **Modern UI**: Neon-themed interface with smooth animations

## How to Play

1. Open `index.html` in your web browser
2. Press **SPACE** to start/pause the game
3. Move your mouse vertically to control the left paddle (green)
   - Or use **Arrow Up** and **Arrow Down** keys
4. The computer controls the right paddle (red)
5. Score a point when the ball goes past your opponent's paddle
6. First to win is up to you - play as long as you like!

## Files

- **index.html** - Game structure and UI
- **style.css** - Styling and visual design
- **game.js** - Game logic, physics, and AI

## Game Settings

You can adjust the following values in `game.js` for different gameplay:

- `paddleSpeed` - How fast paddles move
- `ballSpeed` - Initial ball speed
- `difficulty` - Computer AI difficulty (higher = smarter)

## Browser Support

Works on all modern browsers that support HTML5 Canvas and ES6 JavaScript.

Enjoy the game!