# 🎮 Memory Card Game

<p align="center">
  <img src="public/Hero.png" alt="Memory Card Game screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />

</div>

---

## 🌟 Overview

Memory Card Game is a responsive browser-based matching game built with React 19 and Vite 7. It challenges players to uncover and remember the positions of 16 fruit cards, find all 8 matching pairs, and complete the board in as few moves as possible.

At the start of each game, the cards are shuffled automatically and presented face-down. Selecting a card reveals it, and choosing a second card triggers a match check. Matching cards remain visible and receive a highlighted matched style, while different cards turn face-down again after a short delay. A move is counted after the second card of each pair is selected.

The interface tracks the player's matched-pair score and move count in a dedicated game header. When every pair is found, a congratulations panel appears with the total number of moves used. Players can start a fresh round at any time through the **New Game** button, which resets the counters and shuffles the cards again.

The game uses reusable React components and a custom game-logic hook. Its animated card transitions, 4-column grid, and mobile breakpoints provide a consistent experience across desktop, tablet, and phone screens.

Key features include:

- 16-card memory board
- 8 matching fruit pairs
- Random card shuffling
- Matched-pair score tracking
- Move tracking
- New game reset
- Completion celebration
- Responsive navigation-free interface

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Available Scripts](#-available-scripts)
- [Customization](#-customization)
- [Deployment](#-deployment)

---

## ✨ Features

- Responsive 4-column card grid
- Randomized card order on every new game
- Animated card flipping and matched-card styling
- Move counter and matched-pair score
- Completion message showing the number of moves
- New Game button to reset and reshuffle the board
- Fruit-based emoji cards
- Mobile-friendly layout and spacing

---

## 🛠️ Tech Stack

- **React 19** - Component-based user interface
- **JavaScript** - Application behavior
- **Vite 7** - Development server and production bundler
- **CSS** - Responsive layouts and card animations
- **ESLint** - JavaScript and React code quality checks

---

## 📁 Project Structure

```text
memory-card/
├── public/
│   ├── Hero.png
│   └── vite.svg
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
├── package-lock.json
└── vite.config.js
```

---

## ⚡ Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 🔧 Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd memory-card
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL shown by Vite, usually:

   [http://localhost:5173](http://localhost:5173)

No environment variables are required.

---

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

---

## 🎨 Customization

- Update the card values in `src/App.jsx`.
- Change game behavior in `src/hooks/useGameLogic.js`.
- Modify card appearance in `src/components/Card.jsx`.
- Update the header and reset button in `src/components/GameHeader.jsx`.
- Change the completion message in `src/components/WinMessage.jsx`.
- Adjust colors, layout, and responsive styles in `src/index.css`.
- Replace `public/Hero.png` to update the project preview image.

---

## 🚀 Deployment

1. Create the optimized build:

   ```bash
   npm run build
   ```

2. Deploy the generated `dist/` directory to Vercel, Netlify, GitHub Pages, or another static host.

---

**Memory Card Game** - Find every matching pair.
