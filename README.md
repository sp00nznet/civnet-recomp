# Sid Meier's CivNet — Static Recompilation

Static recompilation of **Sid Meier's CivNet** (MicroProse, 1995), the
Windows 3.1 networked Civilization, from its shipping 16-bit (NE) executable
to native C that runs as a Windows program: no emulator and no Windows 3.1.
`CIVNET.EXE`, `SMEDSNET.DLL` (its network layer) and `TIMERDLL.DLL` are lifted
together by pcrecomp's NE front end and run on its Win16 host, which answers
KERNEL, USER, GDI, WinG and MMSYSTEM with Win32. The game's own code draws
every screen; nothing is reimplemented.

Built on the [pcrecomp](https://github.com/sp00nznet/pcrecomp) toolchain
(`main`), in the same
house style as the [Space Bucks](https://github.com/sp00nznet/spacebucks-recomp)
and [Catz](https://github.com/sp00nznet/catz-recomp) recomps.

![A new game: the intro, setup, founding Rome, the city screen, the Civilopedia](docs/screenshots/hero.gif)

## Getting Started

You need **your own copy of CivNet**: the CD, a copy of its files, or an
`.iso` of it. Nothing from the game is in this repository or downloaded for
you; everything is built on your machine from your copy. There is no
installer release yet.

### The setup scripts

1. Download this repository (the green **Code** button, then **Download ZIP**)
   and unzip it somewhere with 600 MB free.
2. Windows: double-click **`Setup.cmd`**. Linux and macOS aren't supported yet
   (`setup.sh` says so).
3. Play with **`CivNet.cmd`** in that folder.

The script asks before installing anything (Python 3.10+ with `capstone`,
CMake, Ninja, MSYS2's MinGW-w64 gcc), clones pcrecomp beside this folder
if it is missing, finds the CD or asks where the
game is (`-GameDir E:\` or `-GameDir civnet.iso`; `-Yes` answers yes to
everything), copies it into `game\`, lifts it and builds `build\civnet.exe`.
The lift downloads Wine's Win16 ordinal tables once (a few hundred KB) to
name the imports. A rerun skips finished steps; if it stops, it says why in
one sentence, and the details are in `setup.log`. Building by hand is in
**[docs/building.md](docs/building.md)**.

## Status

**v0.1.0-dev, alpha: it plays. Found cities, end turns, meet other
civilizations, save and load.** Three 7-minute runs of random input end
without a crash, one of them at 1500 BC.

| | State |
|---|---|
| Intro movies, main menu, new game, world setup, tribe, leader | run |
| The map, World and Status windows, units, End Turn | run |
| Founding a city, the city view and city screen | run |
| Advisor reports, Demographics, Top Five Cities, Civilopedia, Hall of Fame | open and draw |
| Text boxes (tribe, leader and city names) | show their text |
| Saving, loading, autosave | a saved game loads back as it was |
| Wars, wonders, the later ages, the space race | not yet tried |
| Sound effects | requested and found; not yet checked by ear |
| Music (the CD's tracks) | plays from a BIN/CUE ([below](#music)); tested with a made-up disc |
| Multiplayer | not yet |
| Headless mode, conformance harness | not yet; runs are checked by hand ([docs/testing.md](docs/testing.md)) |

[docs/bringup.md](docs/bringup.md) is the log of each wall and its fix, and
[ROADMAP.md](ROADMAP.md) what comes next.

## The window

The game still draws its 640x480 screen; pcrecomp's shared presenter
([docs/PRESENT.md](https://github.com/sp00nznet/pcrecomp/blob/main/docs/PRESENT.md))
scales it into a resizable window. Settings are kept in `civnet.ini` beside
the program.

| | |
|---|---|
| F12, `--scale` | sharp-bilinear (default), smooth, CRT, nearest, integer |
| F9, `--look vivid` | vivid color |
| F11 or Alt+Enter, `--fullscreen` | borderless fullscreen |
| F10, or right-click on the black bars | the settings menu, with smooth pixel art (Scale2x, `--smooth`) |
| `--classic` | the game's own fixed 640x480 window |

## Music

CivNet's music is the CD's audio tracks (2 to 18), which a copy of its files
or an `.iso` doesn't have. Rip the disc to BIN/CUE and put both files in
`game\`, or name the `.cue` with `--cue FILE` or in `civnet.ini`:

```
[sound]
cue=D:\discs\civnet.cue
```

Without one the game asks the CD drive, as it did in 1995: any audio CD in it
plays. F10 has **Mute** (a real CD drive isn't muted).

## Screenshots

Real output of `build\civnet.exe`, recompiled code throughout, captured with
`CIVNET_SHOT`:

| | |
|---|---|
| ![World setup](docs/screenshots/world-setup.png) | ![Choose your tribe](docs/screenshots/choose-tribe.png) |
| ![Rome is founded](docs/screenshots/city-founded.png) | ![The adviser reports: Military Status](docs/screenshots/military.png) |
| ![The city screen](docs/screenshots/city-screen.png) | ![The Civilopedia](docs/screenshots/civilopedia.png) |

## Documentation

- [docs/building.md](docs/building.md): building by hand, the trip-ups
- [docs/testing.md](docs/testing.md): scripted input and captures (`CIVNET_KEYS`, `CIVNET_SHOT`)
- [docs/bringup.md](docs/bringup.md): every wall so far and its fix
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md)

## Contributors

See **[CONTRIBUTORS.md](CONTRIBUTORS.md)** for who did what.

## License

MIT for this repository's own code ([LICENSE](LICENSE)). CivNet is © 1995
MicroProse; none of its files, and nothing generated from them, is in this
repository ([NOTICE.md](NOTICE.md)).
