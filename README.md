# Memory Card Game

A responsive memory matching game built with React and Vite. Flip cards to find every matching fruit pair while keeping track of your score and moves.

![Memory Card Game screenshot](public/Hero.png)

## Features

- 16 cards with 8 matching fruit pairs
- Random card shuffling for every new game
- Move and matched-pair score tracking
- Match and mismatch animations
- Completion message when all pairs are found
- Responsive layout for desktop and mobile screens
- New Game button to reset and reshuffle the board

## How to Play

1. Select a card to reveal its fruit.
2. Select a second card to find its match.
3. Matching cards remain face-up and increase the score.
4. Non-matching cards turn face-down after a short delay.
5. Match all 8 pairs to complete the game.
6. Use **New Game** to restart and reshuffle the cards.

## Tech Stack

- [React 19](https://react.dev/)
- [Vite](https://vite.dev/)
- JavaScript
- CSS

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm

### Installation

```bash
npm install
```

### Run Locally

```bash
npm run dev
```

Open the local address printed by Vite in your browser.

### Build for Production

```bash
npm run build
```

### Preview the Production Build

```bash
npm run preview
```

### Run Lint Checks

```bash
npm run lint
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project Structure

```text
memory-card/
├── public/
│   └── Hero.png
├── src/
│   ├── components/
│   │   ├── Card.jsx
│   │   ├── GameHeader.jsx
│   │   └── WinMessage.jsx
│   ├── hooks/
│   │   └── useGameLogic.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```
