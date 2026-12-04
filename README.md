# Fox Defence

A tower defense game I programmed in Processing, loosely based on Ninja Kiwi's Bloons TD.

Click **[here](https://josephpri.github.io/Tower-Defense/)** to play it in the browser (via GitHub Pages).

<p align="center">
  <img src="docs/screenshots/gameplay.gif" alt="Gameplay" width="600">
</p>

<p align="center">
  <img src="docs/screenshots/intro.png" alt="Title screen" width="32%">
  <img src="docs/screenshots/map-select.png" alt="Map select" width="32%">
  <img src="docs/screenshots/build-mode.png" alt="Build mode" width="32%">
</p>

## Features

- **Node-based pathfinding:** nodes at each corner of the path tell mobs where to turn, so the same enemy code works across multiple maps.
- **Scalable classes:** mobs, towers, bullets and UI screens are each separate, so new features can be added without rewriting the game.

> ## Web version
> Processing runs on Java, so it can't run in a browser. I used Claude to port it to [p5.js](https://p5js.org/), which is the JavaScript version of Processing, allowing it to be playable in the browser. The `.pde` files are the original source.
