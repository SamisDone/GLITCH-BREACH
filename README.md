<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="GLITCH BREACH. Fix the corrupted command before the timer runs out." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  A typing game in a green-on-black terminal. A command appears with its letters scrambled; type the correct version before the timer runs out. Fast answers and streaks score more, and three mistakes end the run.
</p>

<p align="center">
  <a href="https://glitch-breach-sam.netlify.app/"><strong>Play GLITCH BREACH</strong></a> ·
  <a href="#run-it-locally">Run it locally</a>
</p>

<p align="center">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-15181c?style=flat-square">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-7-15181c?style=flat-square">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-3-15181c?style=flat-square">
  <img alt="105 commands" src="https://img.shields.io/badge/commands-105-16a34a?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-15181c?style=flat-square"></a>
</p>

<p align="center">
  <img alt="A round in progress. A score of 0 and three hearts at the top, a timer bar with 5 seconds left, the corrupted command procss in red, and an empty green input for the correct command." src="docs/media/glitch-play.webp" width="720">
</p>

## How to play

1. Pick a difficulty and type an alias.
2. Press **Initiate**. A corrupted command appears, for example `accses` or `byapss_scurity`.
3. Type the correct command (`access`, `bypass_security`) and press <kbd>Enter</kbd>.
4. A wrong answer or an empty timer costs one of your three lives. The run ends when they are gone.

Commands are not repeated within a run.

## Difficulty and scoring

| Level | Time per command | Base points | Multiplier | Example |
|---|---|---|---|---|
| Easy | 6 s | 100 | × 1 | `pasword` → `password` |
| Medium | 8 s | 200 | × 1.5 | `laod_datbase` → `load_database` |
| Hard | 10 s | 300 | × 2 | `overide_secruity_protocl` → `override_security_protocol` |

Harder levels give more time because the commands are longer. Each level has 35 commands.

Points for a correct answer are

```
(base points + 10 × seconds left) × level multiplier × (1 + 0.1 × current streak)
```

so answering quickly and keeping a streak going both pay. A mistake resets the streak.

<p align="center">
  <img alt="The start screen: the GLITCH BREACH title, a difficulty picker showing Easy 6 s 100 points, Medium 8 s 200 points and Hard 10 s 300 points, an alias field and the Initiate button." src="docs/media/glitch-menu.webp" width="720">
</p>

## Leaderboard

When a run ends, and you entered an alias, your alias, score and difficulty are saved in your browser's `localStorage`. The start screen shows the top 10 scores saved in that browser. There is no server, so the leaderboard is local to your device.

## Run it locally

You need Node.js 20 or newer (see [`.nvmrc`](.nvmrc)).

```sh
git clone https://github.com/SamisDone/GLITCH-BREACH.git
cd GLITCH-BREACH
npm install
npm run dev        # development server
npm run build      # production build in dist/
```

The whole game lives in [`src/App.jsx`](src/App.jsx): the command lists, the difficulty settings, the timer, scoring and the leaderboard.

## License

[MIT](LICENSE)
