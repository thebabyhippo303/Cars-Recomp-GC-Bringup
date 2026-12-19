# Cars · GameCube to Linux - Windows & Android coming soon

A native static-recompilation port of **Disney-Pixar Cars** (GameCube, USA,
`GKJE78`) built with the TNRP method: the game's PowerPC code is lifted ahead
of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)
commit `70c9e2c`**) and compiled to a native module, and a GPL-3.0 host supplies guest
RAM, the Flipper device registers, timing and interrupts, pads, memory card,
disc and the audio DSP's work. Graphics go only through
**[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)
(EoP)**, the TNRP Vulkan renderer, opened as a GX window session. There is no
emulator and no interpreter anywhere in this tree, and no fallback path: an
unlifted guest address, an unknown device register or an unrecognised DSP
command is a loud stop that names itself. You supply your own disc.

A timed bring-up, built live on stream. This README is updated with every
step; `docs/STATUS.md` has the exact state.

[Quick start](#quick-start) · [Controls](#controls) · [Status](#status) ·
[Timed development](#timed-development)

## Gameplay

| | |
|---|---|
| ![The Pixar lamp logo, a Bink movie the game decodes on its CPU into the frame buffer](docs/screenshots/pixar-movie.png) | ![The legal screen with the Cars logo](docs/screenshots/legal-screen.png) |

Captured from the Linux port's first boot in the EoP window at 1× (640 ×
480), performance overlay on. The movies are drawn by the game's CPU into
the frame buffer and need Eye of Providence 0.1.5 or later.

**Verified so far** - the disc intake and the game's own symbols, the lift
(one native core of 13,674 functions) and a first boot with no stop: the
Pixar, Buena Vista Games, THQ and developer logo movies (Bink) and the legal
screen, at the game's 30 FPS; the AX audio microcode accepted. Not yet done:
the title and menus, play, saves, save states, a game started with the
launcher's PLAY button, a controller, speaker output, Windows and Android.

## No game code or assets are in this repository

You need your own disc of the USA release (`GKJE78`): a plain ISO, an NKit
ISO, or the 7z/zip archive it came in (the common download is a 7-Zip
archive named `.zip`; the type is read from its first bytes). Setup checks
the game ID and the SHA-256 of its `main.dol`. Everything made from the disc
(the lifted C, the compiled core, saves, save states, renderer caches) is
written to `../work` next to this checkout and is never committed (see
`.gitignore`).

## Requirements

- Linux x86-64 with a Vulkan driver (the renderer needs `libvulkan.so.1`,
  `libpng16` and `libfreetype`; see EoP's `REQUIREMENTS.txt`).
- Clang 20 (or clang), CMake 3.25+, Ninja, Python 3.12+, git, curl, patch,
  binutils (`nm`).
- For the launcher window: `python3-gi` with GTK 3. For archives: `7z`.
- Memory for the lift: this game has 13,396 named functions, more than any
  earlier port in this lineage. The Bionicle Heroes lift (8,008 functions)
  was done on a machine with 32 GB because a 15 GB laptop ran out on a
  larger game of the same family; plan for at least 32 GB, or a large swap.
  Not yet measured for this game.

## Quick start

```sh
# 1. Once: download Eye of Providence 0.1.5 (checksum pinned), build the host,
#    unpack and check your disc, lift and compile the game (all into ../work).
scripts/setup.sh "/path/to/your/Cars disc or archive"

# 2. Play: the graphical launcher ...
scripts/launcher.sh
#    ... or straight from the command line
scripts/run.sh
```

The scripts and the host are the Finding Nemo port's, renamed for this game
(see `PROVENANCE.md`); only `make_core.sh` has been run for Cars so far. The lift
profile (no known stops needed by the first lift) and the Direct GX
descriptor are in `lift/`. The first lift compiled (below); setup and the
scripts have not been run end to end for Cars.

## Controls

The port's key table (the launcher's **Controls**):

| Keyboard | GameCube |
|---|---|
| Arrow keys | Control stick |
| `X` | A |
| `Z` | B |
| `C` / `S` | X / Y |
| `D` | Z |
| `Q` / `W` | L / R |
| `I` `J` `K` `L` | C-stick |
| `T` `F` `G` `H` | D-pad |
| `Return` | Start |
| `F5` / `F7` | Save state / load the newest state |
| `F1` / `F3` / `F11` | Renderer menu / performance overlay / full screen |

What each button does in the game is filled in as it is played.

## Status

**Disc intake done.** What the disc holds, read by the lifter's intake tool
(`new_port.sh`):

- `GKJE78`, "Cars", USA, header version byte 0; an NKit ISO of
  1,418,084,352 bytes in a 7-Zip archive of 857,879,142 bytes; 24,012 files.
- `main.dol`: 4,031,520 bytes, SHA-256 `dc9180d8…1dea`, entry `0x80003154`.
  No REL modules (no `.rel` file in the disc's file table).
- SDK builds in the executable: GX and OS Nov 10 2004, DVD Feb 12 2004, AX
  Dec 2 2003, AR and ARQ Nov 26 2003, PAD Aug 6 2003, VI, AI, DSP, EXI, SI
  and CARD Apr 17 2003. The GX build is newer than the ones in the earlier
  ports of this lineage (Finding Nemo Apr 2003, Dino Thunder Nov 2003,
  Battalion Wars and Bionicle Heroes Apr 2004).
- Data: 5 Bink movies (`.bik`, 71.7 MB, decoded by the game's own code, as in
  Dino Thunder), 134 DSP-ADPCM sounds (`.adp`), 212 `.str` files, 2 TPL
  textures, and many files of the game's own formats. The intake tool's file
  table and per-extension summary stay in `../work`, outside this repository.
- `/CarsGCN.elf` on the disc (5,049,264 bytes): the game's own executable,
  not stripped: ELF32 PowerPC big-endian, entry `0x80003154`, a symbol table
  with 13,396 functions (C++ mangled names, `__sinit_*` initialisers, a
  Metrowerks `.mwcats.text` section). Converted to a DOL with `dtk elf2dol`
  it is byte-identical to `main.dol`: the SHA-256 of the whole file is the
  same, header included. So the ELF's function boundaries and names apply to
  `main.dol` as they are. They stay in `../work`, outside this repository.

**Direct GX descriptor made** (`lift/dgx.json`, from `dgx_game.py` with the
ELF's names, run against Dino Thunder's `GXBegin`): `GXBegin` at `80365948`
(its header store `803659F4`, the vertex count in r30), `__GXData` at
`r2-18368`, GX library `80362890..80369A48`. The tool compared `GXBegin` word
for word with Dino Thunder's (call targets and small-data accesses masked),
found exactly one header store and one `__GXData` slot, and exited 0.
Not checked by this tool in this mode: the layout of `__GXData`'s vertex
descriptor and attribute tables (it names `layout_checked: []`); the first
lift and boot will show it.

**First lift compiled** on a desktop with 25 GB of memory, 12 jobs: 13,674
guest functions and one native core of 226,849,520 bytes in 958.7 seconds
(616.8 of them emitting source), with no stop and no known-stop patch
needed; 266 Direct GX sites, one `GXBegin` lift.

**First boot, no stop** (laptop): the four logo movies (Bink, decoded by the
game into the frame buffer from the CPU) and the legal screen at 30 FPS. The
DSP microcode is the AX that Dino Thunder and Finding Nemo use (0x1EC0 bytes,
fnv `df45d3dc67675988`), accepted by its fingerprint. The first boot ran on
a renderer with the first version of the CPU-written XFB change, which
flashed single green frames in these movies; that was fixed in Eye of
Providence before its 0.1.5 release, and the boot on the published 0.1.5
was checked off screen: 2,266 frames, no flashed frame, the movies play.

Not yet done: the title and menus, play, saves.

## Timed development

Clock started with the Owner's go, 2026-12-19 00:39:29 CST. Times are from
then.

- **T+0** - Bring-up given: the disc archive and an empty repository
  (GPL-3.0 `LICENSE`). Queued behind Finding Nemo.
- **T+14 min** - Reference reading done (the three textbooks, the PSP and
  GameCube port READMEs).
- **T+14 min** - The archive identified (a 7-Zip archive named `.zip`; its
  first bytes `37 7A BC AF 27 1C`) and unpacked: one member, `Disney-Pixar
  Cars (USA).nkit.iso`.
- **T+15 min** - Intake: `GKJE78`, SDK builds above, no REL modules, Bink
  movies; the unstripped `/CarsGCN.elf` found.
- **T+15 min** - `CarsGCN.elf` converted with `dtk elf2dol`: byte-identical
  to `main.dol`. Its 13,396 function names apply directly.
- **T+16 min** - The Direct GX descriptor: `GXBegin` (`80365948`) proven
  word for word against Dino Thunder's.
- **T+19 min** - This repository's first commit: the host, scripts, launcher
  and tests from the Finding Nemo port, renamed for this game
  (`cars-gc`, `CARS_*`, `scripts/carsdisc.py`, disc ID and `main.dol`
  digest). The Finding Nemo lift profile, descriptor and idle-loop address
  were not carried over: they are that game's.
- **T+21 min** - The Direct GX descriptor and the lift profile committed
  (no known stops: the first lift decides whether one is needed).
- **T+24 min** - The SDK idle loop read from the game's own `SelectThread`
  (`8030D268`) and put in `scripts/run.sh`.
- **T+24-40 min** - First lift (`make_core.sh`, Kit 07, `-O2`): 13,674
  functions, no stop, one core of 226,849,520 bytes, 958.7 s.
- **T+57 min** - First boot on the laptop, no stop: the Pixar, Buena Vista
  Games, THQ and developer logo movies and the legal screen, 30 FPS.
- **T+68 min** - The game window was left open on the live stream, where
  its movies flashed green frames: closed. Cause found off screen in Eye of
  Providence's new XFB code (memory past the display copy, and rows not yet
  drawn, were shown); fixed as `1824c61` and `2da1430`.
- **T+113 min** - Eye of Providence 0.1.5 released with the fix and pinned
  here; the boot checked on it off screen: 2,266 frames, no flashed frame.

## License and provenance

The host, scripts, launcher and documents are **GPL-3.0-only** (`LICENSE`).
The vendored Hashi components keep their MIT notice
(`third_party/hashi/LICENSE-MIT.txt`). Nimbus Lifter (pinned commit `70c9e2c`),
Eye of Providence (0.1.5 release) and the game disc are not bundled and stay
under their own terms. The host started from the Finding Nemo port, whose
lineage goes back through BIONICLE Heroes, Power Rangers: Dino Thunder,
Yu-Gi-Oh! The Falsebound Kingdom, Harvest Moon: A Wonderful Life and Super
Mario Sunshine to Beyblade VForce; no emulator code is used and no
decompilation of this game. Exact revisions and borrowed components are in
`PROVENANCE.md`.
