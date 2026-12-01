# Tic Tac Toe

A clean, responsive, dark-themed **Tic Tac Toe** web game built with **HTML**, **CSS**, and **JavaScript**. Two players can take turns (`X` and `O`), highlight winning combinations, detect draws, and reset the board anytime.

## Features

- **Two-Player Gameplay:** Turn-based play for Player 1 (`X`) and Player 2 (`O`).
- **Win & Draw Detection:** Automatically checks all 8 winning combinations (rows, columns, and diagonals) or declares a draw when the board is full.
- **Winning Highlight:** Highlights the winning three cells in green.
- **Instant Reset:** Reset button to start a fresh match at any point.
- **Responsive Layout:** Adapts smoothly to mobile and desktop screens using CSS Grid and `aspect-ratio`.

## Project Structure

```text
tic-tac-toe/
├── index.html   # Game markup and board structure
├── style.css    # Dark theme styling, grid layout, and win highlights
├── script.js    # Game state, win/draw logic, and event listeners
└── README.md    # Project documentation