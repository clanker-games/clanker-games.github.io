# Clanker games

The list of games made with the Clanker engine, and the page that plays them.

- **Play in a browser:** <https://clanker-games.github.io/>
- **The launcher**, one desktop app that installs, updates and starts the games:
  the newest release of this repository.

## What is here

- `catalog.json`: one line a game, its title and its repository on GitHub, and the
  repository the launcher's releases go to, which is this one. Adding a game is
  one more line.
- `.github/workflows/page.yml`: builds the page from the newest release of each
  game and publishes it on GitHub Pages, on each push, once a day, and by hand
  from the Actions tab right after a game's release.

This repository releases nothing but the launcher: a launcher reads its newest
release to say that a new one is out.
