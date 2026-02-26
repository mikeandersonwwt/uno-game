# Uno Game

A modern, web-based implementation of the classic UNO card game, built with React. Play against three computer opponents in a fully functional browser game.

**[Play the Game Live](https://mikeandersonwwt.github.io/uno-game/)**

## Project Overview

This UNO game is a fully functional web application that demonstrates:

- **React Development**: Built with React and Create React App using hooks for state and side-effect management
- **Game AI**: Computer opponents that make intelligent card and color decisions
- **State Management**: Complex game state handling including turn order, special cards, and win detection
- **Dynamic UI**: Responsive card layouts that adapt spacing based on hand size to prevent overflow

## Features

### Gameplay
- **1 vs 3**: Play as the human player against three computer opponents
- **Full UNO Rules**: Number cards, Skip, Reverse, Draw Two, Wild, and Wild Draw Four
- **Play Direction**: Tracks and displays current play direction (Clockwise / Counter-clockwise)
- **Win Detection**: Game ends with a confetti celebration when any player empties their hand

### Interactive UI
- **UNO Countdown**: A 10-second timer appears when you're down to 1 card — press the button or draw a penalty card
- **Wild Card Color Picker**: Modal overlay to choose the next color when playing a wild card
- **Dynamic Card Spacing**: Player hands automatically squeeze cards to fit within bounds as hand size grows
- **In-Game Instructions**: Built-in "How to Play" modal with complete rules

### Technical Highlights

#### Computer AI
Each computer opponent:
- Scans their hand for all valid playable cards each turn
- Automatically draws if no valid card is available
- Counts colors in hand to choose the most strategic color when playing a wild card

#### Game State Management
- All game logic is managed in a single React state object
- Turn order, direction, deck, discard pile, and special card effects are handled via `useEffect` and `setGameState`
- UNO countdown uses `setInterval` with a ref to avoid stale closure issues

## Technology Stack

- **Frontend Framework**: React 18
- **Build Tool**: Create React App
- **Styling**: Plain CSS with Flexbox layout
- **Confetti**: react-confetti

## How to Run Locally

### Prerequisites

- Node.js (v16 or higher)
- npm (comes with Node.js)

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/mikeandersonwwt/uno-game.git
   cd uno-game
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**

   Navigate to [http://localhost:3000](http://localhost:3000) to play the game

5. **Stop the server**

   Press `Ctrl + C` in the terminal.


## Screenshots

<table>
  <tr>
    <td><img src="public/screenshots/uno1.png" width="360"/></td>
    <td><img src="public/screenshots/uno2.png" width="360"/></td>
  </tr>
  <tr>
    <td><img src="public/screenshots/uno3.png" width="360"/></td>
    <td><img src="public/screenshots/uno4.png" width="360"/></td>
  </tr>
  <tr>
    <td><img src="public/screenshots/uno5.png" width="360"/></td>
    <td><img src="public/screenshots/uno6.png" width="360"/></td>
  </tr>
</table>

## Acknowledgments

This repository was built by me with assistance from AI coding tools for planning, implementation support, and documentation refinement.

## Disclaimer

This is an independent educational and portfolio project. It is not affiliated with, endorsed by, or sponsored by Mattel Inc. or any other official UNO trademark holder.
