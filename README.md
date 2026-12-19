# Pacman
A recreation of the arcade game Pac-Man written in Go.

You can play it online [here](https://geckoblu-games.github.io/pacman/).

Or you can build it yourself for a desktop version (see [Build from source](#build-from-source)).

## Controls

| Key                           | Action                                                                |
| ----------------------------- | --------------------------------------------------------------------- |
| Arrow keys or `W` `A` `S` `D` | Steer Pac-Man (held direction is buffered until the turn is possible) |
| `P`                           | Pause / resume                                                        |
| `M`                           | Mute / unmute                                                         |
| `Enter`                       | Start a match from the attract screen or after `GAME OVER`            |

On touch screens (for example the browser version on a tablet):

| Gesture                | Action                                                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Swipe anywhere         | Steer Pac-Man (the swiped direction is buffered until the turn is possible; keep dragging to steer again without lifting) |
| Tap                    | Start a match from the attract screen or after `GAME OVER`                                                                |
| Tap the top score area | Pause / resume during a match                                                                                             |
| Two-finger tap         | Mute / unmute                                                                                                             |

## Powered By

- [Go](https://go.dev/)
- [Ebiten](https://ebitengine.org/)

## Main resources
- the great pacman dossier: (a copy in  ```./doc```)
  - [The Pac-Man Dossier](https://pacman.holenet.info)
  - [Pac-Man Ghost AI Explained](https://www.youtube.com/watch?v=ataGotQ7ir8)
- Videos of the game
  - [the game in action](https://www.youtube.com/watch?v=-CbyAk3Sn9I)
  - [longplay until the game glitches out](https://www.youtube.com/watch?v=AuoH0vz3Mqk)
- [Making Games in Go for Absolute Beginners](https://threedots.tech/post/making-games-in-go/)

### Font
- [Press Start 2P Font](https://fonts.google.com/specimen/Press+Start+2P),
  copyright 2012 The Press Start 2P Project Authors, is licensed under the
  [SIL Open Font License 1.1](assets/OFL-1.1.txt).

### Sounds
- Sound effects and music are taken from [Warhorst/pacman](https://github.com/Warhorst/pacman) (see its README for the original sources).

## License

The project's source code is licensed under the
[GNU General Public License, version 3 only](LICENSE) (GPL-3.0-only).
Third-party assets and reference materials may have different rights and
licenses; verify those rights before redistribution.

## Build from source

Install [Go](https://go.dev/doc/install) 1.27 or later.

The game is built with [Ebitengine](https://ebitengine.org/); make sure its system dependencies are installed, see the [installation guide](https://ebitengine.org/en/documents/install.html).

Clone the repository:
```
git clone https://github.com/geckoblu-games/pacman.git

cd pacman
```

Compile the game:

```
go build .
```

The `pacman-arcade` executable (or `pacman-arcade.exe` on Windows) will be
created in the project directory.

### Run

On Linux and macOS:

```
./pacman-arcade
```

On Windows:

```
.\pacman-arcade.exe
```

### Install on Linux

With Go and Ebitengine's Linux system dependencies installed, run:

```
./install-linux.sh
```

The script builds the game and adds Pac-Man to the current user's application
menu without requiring administrator privileges. It installs the executable as
`~/.local/bin/pacman-arcade`. Older local installations are not removed
automatically; remove their previous launcher and executable manually if needed.

## Building a Debian Package

Install Go 1.27 or later and Ebitengine's Linux dependencies as described
above, then install the Debian build tools:

```sh
sudo apt install build-essential devscripts debhelper
```

Build the package from the repository root:

```sh
debuild -us -uc -b
```

The package is created in the parent directory. Install it with:

```sh
sudo apt install ../pacman-arcade_0+local4_$(dpkg --print-architecture).deb
```