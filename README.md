# Super Mario Web Game

A playable platform game inspired by Super Mario, written in plain JavaScript, HTML and CSS, with no game engine or framework.

It started as a school assignment to practise JavaScript and CSS. I worked out the game logic myself, including gravity, collisions, sprite animation and level loading.

## Features

- Rendering on an HTML5 canvas with animated sprites
- Gravity, jumping and collision detection
- Coins, enemies, health and an end-of-level flag
- Three selectable levels, built from JSON-like data
- Music, sound effects and pause
- Simple registration and login pages

## Screenshots

![Login page](https://github.com/FullMonkeyy/Super-Mario-Web-Game/assets/144152021/ece54514-d33d-4dd2-bb73-3ae1d2757c25)

![Level selection](https://github.com/FullMonkeyy/Super-Mario-Web-Game/assets/144152021/3cdf728c-97e8-4b96-9e20-8ca1f99d1b55)

![Gameplay](https://github.com/FullMonkeyy/Super-Mario-Web-Game/assets/144152021/01a0936c-f6d9-4141-bd88-89a148b3a1d9)

## How to play

1. Clone or download the repository.
2. Open `Super Mario/LOGIN/login.html` in your browser.
3. Register, log in and choose a level.

| Key | Action |
| --- | --- |
| Left arrow | Move left |
| Right arrow | Move right |
| Up arrow | Jump |

**Start with level 2.** I designed it myself and it is included in the repository. Levels 0 and 1 are loaded from an API run by my teacher, so they only work while that service is online.

## Project structure

| File | Content |
| --- | --- |
| `Super Mario/LOGIN/` | Registration and login pages |
| `Super Mario/Gioco/Classes.js` | Game objects |
| `Super Mario/Gioco/GameManagment.js` | Game loop, physics and collisions |
| `Super Mario/Gioco/LoadLevel.js` | Level loading, input and audio |
| `Super Mario/Gioco/Level2.js` | Level 2 data |

## Notes

- Accounts and scores are kept in the browser's session storage, so they disappear when the tab is closed. Do not use a real password.
- Super Mario and its characters belong to Nintendo. This is a non-commercial study project, and the graphics and sounds are not mine.
