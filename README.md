# Game Hub — Starter Website

This is a small starter project for a website that hosts browser games.

Quick start (static only)
1. Open `index.html` in your browser (double-click or serve the folder).
   - Some browsers restrict loading local files into iframes; if a game doesn't load, run a local server (below).

Quick start (Node server)
1. Install Node.js (v16+ recommended).
2. Install:
   npm install
3. Run:
   npm start
4. Open: http://localhost:3000

Project structure
- index.html — main page / game launcher
- styles.css — shared styles
- games/
  - tictactoe.html — tic-tac-toe game (two players, same keyboard)
  - snake.html — simple single-player snake game
- server.js — small express server to serve static files
- package.json — start script and minimal info

How to add a game
- Create a new `games/yourgame.html` file. The launcher loads the file into the game frame when selected.

Deployment
- Static-only (no server required): GitHub Pages, Netlify, or Vercel (as a static site).
- If you use server features later (multiplayer, user accounts), deploy to a Node-capable host (Render, Heroku, Vercel with serverless functions, etc.).

Next improvements
- Add user accounts and persistent scores (requires backend + DB).
- Add multiplayer using WebSockets (Socket.IO).
- Add UX polish and mobile responsive controls.