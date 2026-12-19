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

[Quick start](#quick-start) · [Controls](#controls) · [Save states](#save-states) ·
[Status](#status) · [Performance](#performance) · [Timed development](#timed-development)

## Gameplay

| | |
|---|---|
| ![The Pixar lamp logo, a Bink movie the game decodes on its CPU into the frame buffer](docs/screenshots/pixar-movie.png) | ![The title: the Radiator Springs billboard, Press START](docs/screenshots/title.png) |
| ![The main menu, Story Mode](docs/screenshots/main-menu.png) | ![The game's own driving-controls screen while Story Mode loads](docs/screenshots/driving-controls.png) |
| ![The opening scene: the Radiator Springs Grand Prix banner over Main Street](docs/screenshots/grand-prix-scene.png) | ![Mater: "Ladies and gentlecars..."](docs/screenshots/mater.png) |
| ![Lightning McQueen under the banner: "So let's get this show on the road!"](docs/screenshots/mcqueen.png) | ![The award screen before the first race](docs/screenshots/award-info.png) |
| ![The first race: McQueen at 101 mph on the desert road](docs/screenshots/race-desert.png) | ![Off the track: the game's own OFF TRACK reset](docs/screenshots/off-track.png) |

Captured directly from the Linux port in the EoP window at 1× (640 × 480),
performance overlay on, played live with the keyboard on the Eye of
Providence 0.1.5 release (the race frames are from the live feed).

**Verified so far** - the disc intake and the game's own symbols, the lift
(one native core of 13,674 functions) and a boot with no stop: the Pixar,
Buena Vista Games, THQ and Rainbow Studios logo movies (Bink) and the legal
screen; the title, the main menu, Story Mode (Full Size), its opening scene
in Radiator Springs, and the first race driven live: gas, steering, McQueen
up to 101 mph through town and the desert, and the game's own off-track
reset, at about 30 FPS. F5 save states written at the start line and
mid-race, and a start from the mid-race state. Not yet done: finishing a
race, the game's save after it, the other events, a game started with the launcher's PLAY button,
a controller, speaker output, Windows and Android.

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
# 1. Once: download Eye of Providence 0.1.6 (checksum pinned), build the host,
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

### Launcher

![The launcher: disc GKJE78 verified, Eye of Providence 0.1.5 (release), host built, one core lifted (main.dol); internal resolution, full screen, vertical sync, performance overlay and volume](docs/screenshots/launcher.png)

**Choose disc…** takes an ISO, NKit ISO or an archive (unpacked once into
`../work/disc`); the cover is your disc's own banner. **Set up…** runs
`scripts/setup.sh` with a live log. **PLAY** starts the game with the
settings on the right: internal resolution 1× to 6×, full screen, vertical
sync, the performance overlay (on by default) and volume, written to the
renderer's files in `../work/eop/user` before each start (the in-game **F1**
menu changes the same files). **Controls** lists the keys, **Saves folder**
opens `../work/saves`. The picture is this launcher on this checkout; a game
started with its PLAY button has not been played yet.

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

In Cars (from the game's own driving-controls screen; gas, steering and
Start checked in play): the stick steers, A is gas, B brake, X e-brake,
Y tilt, L powerslide, the C-stick rotates the camera, the D-pad picks camera
presets, Start pauses; in menus the stick scrolls and A picks.

## Save states

**F5** saves a state and **F7** loads the newest one; the F1 menu's Save and
Load do the same. States are `*.carsstate` files in `../work/states`
(`--state-dir DIR` puts them elsewhere), and `--load-state FILE` starts the
game from one. A state holds the whole machine (CPU, RAM, ARAM, every device
the host models, the Direct GX gather state and the GX register file); the
memory card is never part of a state. Two states were written in the first
race (field 9806 at the start line, 12785 mid-race). Checked: a start with
`--load-state` from the mid-race state went straight back into the race
(5th of 5, the lap clock running), the car drove on with gas and steering,
and the game's off-track countdown worked.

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

**In play** (on the Eye of Providence 0.1.5 release): the title, the main
menu, Story Mode (Full Size), its opening scene in Radiator Springs, and the
first race driven live with the keyboard, McQueen up to 101 mph, the game's
off-track reset working; about 30 FPS, the CPU thread at 80-94%. Save states
written at the start line and mid-race; the mid-race state loads and play
goes on.

Not yet done: finishing a race and the game's save after it, the other
events.

## Bring-up notes

- **The game's own symbols.** The disc carries `/CarsGCN.elf`, the game's
  unstripped executable; converted to a DOL it is byte-identical to
  `main.dol`, so its 13,396 function names are used as they are (they stay
  in `../work`). `GXBegin` (`80365948`) was proven word for word against
  Dino Thunder's (`dgx_game.py`, `lift/dgx.json`).
- **No known stop**: the lift needed none (`lift/lift-profile.json`).
- **The idle loop** is the SDK's `SelectThread` self-loop at `0x8030D268`,
  named by the game's symbols; `scripts/run.sh` passes it with `--idle`, and
  the host checks its words against the DOL before using it.
- **The AX microcode** is the one Dino Thunder and Finding Nemo use (0x1EC0
  bytes, fnv `df45d3dc67675988`), accepted by its fingerprint.
- **Movies from the CPU.** The Bink logo movies are decoded by the game into
  the XFB with no GX draws; they need Eye of Providence 0.1.5 (below). The
  first version of that renderer change flashed green frames in these
  movies, because the game uses the 32 rows past its 448-row display copies
  for other data; fixed before the release.

## Performance

**Not a clean measurement.** The readings below are from the overlay
during live play while the same laptop encoded the live stream and showed
two web pages, with the game's CPU core held near 1 GHz at times; they are
not a measurement. A clean run comes first: an idle machine, the CPU clocks
checked, the conditions written beside the numbers.

Not measured on a recorded route yet. What the overlay showed while playing
on the laptop (Intel Core Ultra 7 155H, Arc graphics, Linux, renderer at 1×,
Eye of Providence 0.1.5, while the laptop also streamed): the game's 30 FPS
in the menus, scenes and the first race, the CPU thread at 80-94%, Speed
93-103% and Max (headroom) 107-127% in the menus and the race, with single
frames down to 22 FPS. This is the heaviest GameCube port so far on this
laptop; a route with uncapped and real-speed numbers is next.

## Replay and diagnostics

Run options: `--frames N`, `--seconds N`, `--uncapped`, `--status-every N`,
`--trace-{mmio,spr,di,si,dsp,exi} N`, `--save-dir DIR`, `--card-a FILE`,
`--eop-dir DIR`, `--state-dir DIR`, `--load-state FILE`, `--idle ADDR:OFF`;
see `build/cars-gc --help`. `--frames` (video fields) and `--seconds` only
stop a run; only `--uncapped` lifts the real-speed pacing.

The pad of channel 1 can be recorded and replayed by video field:
`CARS_PAD_RECORD=FILE` writes `FIELD BUTTONS X Y` lines, `CARS_PAD_REPLAY=FILE`
plays them back and then hands the pad back to live input; give each replay
its own empty `--save-dir`. `CARS_FRAME_LOG=FILE` writes one line per game
picture (field, time in ns, REL image, draws). Other switches:
`CARS_TRACE_PAD`, `CARS_TRACE_MC`, `CARS_TRACE_PERF`, `CARS_TRACE_FIN=LO:HI`,
`CARS_TRACE_DL`, `CARS_TRACE_IRQ`, `CARS_TRACE_VI`, `CARS_THREADS`,
`CARS_WATCH_PC`, `CARS_DUMP_RAM=FILE`, `CARS_AUDIO_DUMP`. `CARS_DET_SYNC=0`
raises GPU interrupts when the renderer reports instead of at the emulated
point (faster, not exact). For the renderer, `AURORA_TRACE_XFB=1` logs its
XFB decisions (the GPU copy or the CPU's picture).

## Smoke test

```sh
tests/smoke.sh ../work/ppc/native/*.so /path/to/disc.iso /path/to/libsagas_live_graphics.so 120
ctest --test-dir build --output-on-failure   # Hashi gc-dev contract test
scripts/gate.sh                               # source rules (EoP required, no FIFO path)
```

## Source layout

| Path | What |
|---|---|
| `host/gc_host.cpp` | The host: DOL/disc loader, Flipper device model (CP/PE/VI/PI/MI/DSP+ARAM+AI/DI/SI/EXI/GP), timing and interrupts, the EoP session (Direct GX records, audio, pads, overlay numbers), memory card, IPL RTC/SRAM/font, save states |
| `host/gc_ax.cpp` | The AX DSP microcode's frame work: command lists, voice decode (ADPCM/PCM), resampling, mixing, AI-DMA output |
| `host/gc_disc.cpp` | The disc image (or a bare `main.dol`): the DOL, the apploader's hand-off, the file table (FST) |
| `lift/` | The lift profile and the Direct GX descriptor |
| `launcher/launcher.py` | The GTK launcher (`--check` prints what is ready without a window) |
| `scripts/` | Setup, play, launcher, desktop entry, renderer, host and core builds, disc check (`carsdisc.py`), source gate |
| `tests/smoke.sh` | The headless smoke run |
| `third_party/hashi/` | Vendored Hashi components (GPL-3.0): `gc-dev` (DTK, memory card, SRAM) and `gc-cheats` |
| `docs/STATUS.md` | What is verified, the stops met and how each was closed |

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
- **T+114-117 min** - On the 0.1.5 release: the title, the main menu, Story
  Mode, its opening scene (Mater, McQueen under the Grand Prix banner).
- **T+117 min** - The first race, driven live: McQueen up to 101 mph through
  Radiator Springs and the desert, the game's off-track reset; save states
  at the start line and mid-race.

## License and provenance

The host, scripts, launcher and documents are **GPL-3.0-only** (`LICENSE`).
The vendored Hashi components are GPL-3.0, as upstream Hashi now is
(`third_party/hashi/LICENSE`). Nimbus Lifter (pinned commit `70c9e2c`),
Eye of Providence (0.1.6 release) and the game disc are not bundled and stay
under their own terms. The host started from the Finding Nemo port, whose
lineage goes back through BIONICLE Heroes, Power Rangers: Dino Thunder,
Yu-Gi-Oh! The Falsebound Kingdom, Harvest Moon: A Wonderful Life and Super
Mario Sunshine to Beyblade VForce; no emulator code is used and no
decompilation of this game. Exact revisions and borrowed components are in
`PROVENANCE.md`.
