# Downfall

A top-down arena shooter made with [LÖVE](https://love2d.org) 0.9.2. Fly your ship around a round arena, shoot the enemies and avoid the traps. Watch your ammo: firing drains your life.

**This game is unfinished.** Some features are missing or only partly working.

<img src="docs/screenshot.png" alt="The ship at the centre of the wooden Castle arena, with the life bar below" width="480">

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | WASD or ZQSD | D-pad |
| Fire (dash when underwater) | Arrow keys | A / B / X / Y |
| Start, or continue after game over | Space | - |
| Pause | Escape | - |

Debug keys, active during a game:

| Key | Action |
|---|---|
| R | Restart |
| B | Pause |

## Development

### Install LÖVE 0.9.2

Download it from the [0.9.2 release page](https://github.com/love2d/love/releases/tag/0.9.2). The game is written for this version, and later ones have incompatible API changes.

If that page is unavailable, use this [fallback download](https://drive.google.com/file/d/1mcFMkQnGmD7-yYWyXRRW0JRqFWJ28AJm/view?usp=sharing).

On macOS, rename the app to `love-0.9.2.app` and move it to `/Applications`, so it can sit next to a newer version.

### Run the game

```
cd downfall
/Applications/love-0.9.2.app/Contents/MacOS/love src
```

## Release

On macOS, install GNU sed and put it first in your `PATH`:

```
brew install gnu-sed
export PATH="$(brew --prefix gnu-sed)/libexec/gnubin:$PATH"
```

Then install [love-release](https://github.com/MisterDA/love-release).

### Build the release

```
cd src && love-release --config ../install.ini
```
