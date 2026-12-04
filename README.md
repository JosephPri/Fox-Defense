# Fox Defence

A tower defense game programmed in Processing, loosely based on Ninja Kiwi's Bloons TD.

Click **[here](https://josephpri.github.io/Fox-Tower-Defense/)** to play it in the browser (via GitHub Pages).

<p align="center">
  <img src="docs/screenshots/gameplay.gif" alt="Gameplay" width="600">
</p>

<p align="center">
  <img src="docs/screenshots/intro.png" alt="Title screen" width="32%">
  <img src="docs/screenshots/map-select.png" alt="Map select" width="32%">
  <img src="docs/screenshots/build-mode.png" alt="Build mode" width="32%">
</p>

## Features

- **Three tower types:** a gun that fires in four directions, an AoE that sends out a damage ring, and a laser that locks onto the lead mob.
- **Scaling waves:** each wave adds another mob, with faster and tankier types showing up later.
- **In-game economy:** earn money for kills and spend it on towers.
- **2x speed:** one multiplier speeds up movement, cooldowns and damage together.

## Technical details

- **Node-based pathfinding:** nodes at each corner of the path tell mobs where to turn, so the same enemy code works across multiple maps.
- **Collision detection:** bullets and AoE rings hit mobs using circle-to-circle distance checks.
- **Dynamic object management:** mobs, towers and bullets live in ArrayLists that are added to and cleaned up every frame as things spawn and die.
- **Scalable classes:** mobs, towers, bullets and buttons are each their own class, so adding a new tower or mob type means adding a type to its class, not changing the game loop.
- **Screen state machine:** the intro, play, build and game over screens are separate modes, and the main loop just runs whichever one is active.

> ## Web version
> Processing runs on Java, so it can't run in a browser. I used Claude to port it to [p5.js](https://p5js.org/), which is the JavaScript version of Processing, allowing it to be playable in a browser. The `.pde` files are the original source.
