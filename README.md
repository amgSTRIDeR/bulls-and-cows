# Bulls and Cows

A browser-based number-guessing game built with TypeScript. Try to uncover a hidden sequence of unique digits: a **bull** is a correct digit in the correct position, while a **cow** is a correct digit in the wrong position.

## Features

- Configure the number system and secret length, then play successive rounds.
- Get per-digit bull-and-cow feedback for each guess.
- Track guesses and elapsed time, and review the round history.
- Save records locally in the browser, ranked by performance for each game configuration.
- Unit tests for core game logic, including secret generation, guess validation, and result evaluation.

## Tech stack

- TypeScript and SCSS
- Webpack
- Vitest
- Browser `localStorage` for records

## Run locally

Requirements: Node.js and npm.

```bash
npm install
npm start
```

To create a production build or run the tests:

```bash
npm run build
npm test
```
