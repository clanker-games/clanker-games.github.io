# Clanker games

The list of games made with the Clanker engine, and the page that plays them.

- **Play in a browser:** <https://clanker-games.github.io/>
- **The launcher**, one desktop app that installs, updates and starts the games:
  the newest release of this repository.

## What is here

- `catalog.json`: one line a game, its title and its repository on GitHub, and the
  repository the launcher's releases go to, which is this one. Adding a game is
  one more line.
- `sections.json`: the headings the page and the launcher show the games under,
  Beta, Alpha and Pre-alpha, each naming its games by their repositories' names. A
  game no heading names is under the last, Pre-alpha. It is not in `catalog.json`,
  which every launcher reads and refuses a field it does not know.
- `about.json`: a sentence on each game, how many play it, and the color its picture
  stands on, by its repository's name. The desktop launcher shows them. A game with
  no line here is listed without them.
- `shots/NAME.png`: a picture of each game for its card on the page, NAME its
  repository's name, 16:9 and 640x360 or larger. A game in testing that is not in
  `catalog.json` may have one too: the launcher shows it to the game's testers.
- `.github/workflows/page.yml`: builds the page from the newest release of each
  game and publishes it on GitHub Pages, on each push, once a day, and when
  `watch.yml` starts it.
- `.github/workflows/watch.yml`: looks every ten minutes for a release the page
  does not have yet, a game's or the launcher's, and starts `page.yml` when there
  is one.
- `.github/workflows/launcher.yml`: builds the launcher for Windows, Linux and
  macOS and releases it here, run by hand with the release's tag.

A game's releases are tagged `v0.N`, or `v0.N.M` for a fix of `v0.N` (A187).

This repository releases nothing but the launcher: a launcher reads its newest
release to say that a new one is out.
