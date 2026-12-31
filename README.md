<div align="center">

# Disney-Pixar Cars

**Native static recompilation of *Disney-Pixar Cars* (GameCube, USA · `GKJE78`) for Linux x86-64, Windows x64, and Android arm64**

The disney games need better optimization in general for lowered power devices. This is being worked on. 


[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Release: v0.1.5](https://img.shields.io/badge/Release-v0.1.5%20(Linux%20%2B%20Windows%20%2B%20Android)-brightgreen)](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup/releases/tag/v0.1.5)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Windows%20x64%20%7C%20Android%20arm64-2f81f7.svg)](#quick-start)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%206d4b543-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%2066c75eb-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.26-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)
[![Visit nimbusrecomp.org](https://img.shields.io/badge/web-nimbusrecomp.org-ff69b4.svg)](https://nimbusrecomp.org)

<br>

<img src="docs/screenshots/race-desert.png" alt="Lightning McQueen racing at 101 mph on the desert road in Disney-Pixar Cars running natively through Eye of Providence" width="760">

*Lightning McQueen at 101 mph in the opening race, running natively through **Eye of Providence** (Direct GX Vulkan renderer, zero emulation, zero interpreter fallback).*

</div>

---

> **Playability Status:** Mostly playable according to DecompBuddy standards. A finished playthrough has not been completed yet.

> **Android Touch Controls:** On-screen touch controls are available in every game on Android — and always have been — alongside Bluetooth/USB controllers and handheld rumble (`F1` / on-screen Eye button → **Controls**). Any source reporting on a week-old `v0.1.x` build as an official release or claiming touch controls are missing is fake news; nothing has been publicly announced outside our personal subreddit (~12 weekly visitors).

## Standalone Single-File Releases

This standalone release was built as a streamlined single-file port packaging system for **Linux x86-64 (`.run`)**, **Windows x64 (`.exe`)**, and **Android arm64 (`.apk`)**.

- **More efficient & lightweight:** each game ships as one self-contained standalone launcher instead of a full multi-console hub, with direct intake for `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` discs.
- **Pre-built Aurora shader warmup:** ships with a verified initial Aurora shader pipeline table (`initial_pipeline_cache.db`, **68 pipelines**) precompiled at startup so shaders warm up before gameplay begins, while any unseen shaders still compile seamlessly on demand.
- **Same-day upgrades across every port:** because every title shares the same open packaging pipeline, once shader tooling or any new host, renderer, or launcher feature is integrated, **all ports can be updated together quickly** so every game receives the update together.

**Related standalone GameCube ports:**
[Beyblade VForce: Super Tournament Battle](https://github.com/thebabyhippo303/BeyBlade-VForce-GameCube-Recomp) (`GBTE70`) · [Darkened Skye](https://github.com/thebabyhippo303/Darkened-Sky-Recomp) (`GDQE7L`) · [Finding Nemo](https://github.com/thebabyhippo303/Finding-Nemo-Recomp) (`GNEE78`) · [Disney-Pixar Cars](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup) (`GKJE78`) · [Hello Kitty Roller Rescue](https://github.com/thebabyhippo303/Hello-Kitty-Roller-Rescue-GC-Recomp) (`GH6EAF`) · [TMNT 3: Mutant Nightmare](https://github.com/thebabyhippo303/TMNT3-GC-RECOMP) (`G3QEA4`) · [Samurai Jack: The Shadow of Aku](https://github.com/thebabyhippo303/Samurai-Jack-The-Shadow-of-Aku-GC-Recomp) (`GJCE8P`) · [BIONICLE Heroes](https://github.com/thebabyhippo303/Bionicle-heros-recomp) (`GVHE4F`) · [Power Rangers: Dino Thunder](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp) (`GRUE78`) · [BIONICLE](https://github.com/thebabyhippo303/Bionicle-GC-Recomp) (`GVOE69`) · [Teenage Mutant Ninja Turtles (2003)](https://github.com/thebabyhippo303/TMNT-GC-RECOMP) (`GTFEA4`) · [Battalion Wars](https://github.com/thebabyhippo303/Batallion-Wars-recomp) (`G8WE01`) · [Army Men: RTS](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-) (`GARE5H`) · [Godzilla: Destroy All Monsters Melee](https://github.com/thebabyhippo303/Godzilla-KOAM-GC-Recomp) (`GZDE70`) · [Harvest Moon: A Wonderful Life](https://github.com/thebabyhippo303/Harvest-Moon-AWL-GC-RECOMP) (`GYWEE9`) · [TMNT 2: Battle Nexus](https://github.com/thebabyhippo303/TMNT2-GC-RECOMP) (`GNIEA4`) · [Dragon Ball Z: Sagas, Budokai & Budokai 2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) (`GZEE70`/`GD7E70`/`GZ3E70`) · **[TNRP GameCube Vault](https://github.com/thebabyhippo303/TNRP-GameCube-Vault)** (all 19 games in one package)

---

A native static-recompilation port of **Disney-Pixar Cars** (GameCube, USA, `GKJE78`) built with the TNRP method and part of **[nimbusrecomp.org](https://nimbusrecomp.org)**: the game's PowerPC code is translated ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**) and compiled natively for your system. A clean GPL-3.0 host (**[Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden)**) supplies guest RAM, Flipper device registers, timing and interrupts, controllers, memory card, disc I/O, and AX audio DSP mixing, while **[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) (EoP)** renders graphics directly over Vulkan. There is no emulator and no interpreter anywhere in this project, and no fallback path.

> **No game code or assets are in this repository or in any release.** You must supply your own legally dumped disc of the USA release (`GKJE78`). The launcher checks the game ID and `main.dol` SHA-256 (`dc9180d8…1dea`) before launching.

[Quick Start](#quick-start) · [What's in v0.1.5](#whats-in-v015) · [Gameplay](#gameplay) · [Controls](#controls) · [Save States](#save-states) · [Bring-Up Notes](#bring-up-notes) · [License & Provenance](#license-and-provenance)

---

## Quick Start

### Prebuilt Launchers ([`v0.1.5` on Releases](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup/releases/tag/v0.1.5))

Download the standalone launcher for your platform, open it, pick your legally dumped USA `GKJE78` disc, and press **Play** — no coding or build toolchain required.

| Platform | Download (`v0.1.5`) | Size | How to run |
| :--- | :--- | ---: | :--- |
| **Linux x86-64** | [`cars-gkje78-linux-x86_64.run`](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup/releases/download/v0.1.5/cars-gkje78-linux-x86_64.run) | 98.0 MiB | `chmod +x cars-gkje78-linux-x86_64.run && ./cars-gkje78-linux-x86_64.run` |
| **Windows x64** | [`cars-gkje78-windows-x86_64.exe`](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup/releases/download/v0.1.5/cars-gkje78-windows-x86_64.exe) | 82.0 MiB | Double-click to launch |
| **Android arm64** | [`cars-gkje78-android-arm64.apk`](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup/releases/download/v0.1.5/cars-gkje78-android-arm64.apk) | 141.7 MiB | Install APK, choose your disc, and tap **Play** |
| **Checksums** | [`SHA256SUMS`](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup/releases/download/v0.1.5/SHA256SUMS) | — | Verify download integrity |

**Supported disc formats:** `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` (including multi-part `.rar` archives on desktop).

---

## Rumble

Game vibration reaches controllers and Android handhelds, at 33% strength by default; `F1` → Controls → Rumble switches it off or changes the strength.

## Real-Time AI (A.P.I.S)

Eye of Providence `v0.1.26` integrates **[A.P.I.S — Asynchronous Pyramid Inference Shaders](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders)** for zero-stall real-time 4× texture upscaling directly on the GPU:

- **APIS Scout V2.1 (4×):** lightweight embedded real-time upscaler (~380K folded FP16 parameters) tailored for handhelds, iGPUs, and everyday GPUs.
- **APIS Worker V2 (4×):** higher-quality embedded real-time upscaler (~4.09M folded FP16 parameters) tailored for discrete GPUs.
- **Async off-thread compute & HD-pack lock:** runs on a dedicated worker thread and secondary GPU device so gameplay holds target frame rate without stalls. Press **`F9`** (or open **`F1` → AI**) to cycle **Off → Scout V2.1 → Worker V2 → Off**. When an HD texture pack is loaded, live AI locks off automatically (`Off (HD pack loaded)`).
- **Alpha & format accuracy:** preserves specular/matte alpha masks, dual-IA8 alpha pairing, tiled Wrap/Mirror borders, and skips streaming FMV frames cleanly. See the [A.P.I.S repository](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders) for architecture details, visual comparisons, the technical write-up, and Pack Forge releases.

## What's in `v0.1.5`

Updated `v0.1.2` release across **Linux x86-64**, **Windows x64**, and **Android arm64**:

- **Measured performance:** **50–60 FPS at 4K** on an Intel Core Ultra 7 155H with Arc integrated graphics.
- **Vulkan rendering (1×–6×):** Powered by [Eye of Providence `v0.1.26`](https://github.com/thebabyhippo303/eye-of-providence) with configurable internal resolution scaling, VSync, fullscreen, performance overlay (`F3`), and in-game menu (`F1`).
- **Controller upgrades (Eye of Providence `v0.1.26`):** Full-range smooth radial sticks, per-axis stick inversion and stick swap, 1–10 C-stick sensitivity, fixed controller rebinding, and a live dual-stick monitor in `F1 -> Controls`.
- **Story Mode, saves & save states:** Verified through Story Mode profile creation, opening scenes, completing and winning the first race (1st of 5), saving and reloading from the memory card, free driving in Radiator Springs, and save states (`F5`/`F7` and `F1` menu) across Linux, Windows, and Android.
- **Bink movies & AX audio:** CPU-decoded Bink logo movies play cleanly through Eye of Providence's XFB path, and AX DSP audio mixing is handled natively.
- **HD texture packs:** Load custom texture packs directly through the launcher.
- **Broad disc intake:** Reads uncompressed, compressed, and archived GameCube disc images directly without manual unpacking.

### Release Stack (`v0.1.5`)

| Component | Source | Revision |
| :--- | :--- | :--- |
| Host | [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) | `main @ 6d4b543` |
| Renderer | [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) | `v0.1.26` |
| Translator | [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter) | `main @ 66c75eb` |

---

## Gameplay

| | |
| :---: | :---: |
| ![The Pixar lamp logo, a Bink movie the game decodes on its CPU into the frame buffer](docs/screenshots/pixar-movie.png) <br> *Pixar logo — Bink movie decoded on CPU* | ![The title: the Radiator Springs billboard, Press START](docs/screenshots/title.png) <br> *Title screen — Radiator Springs billboard* |
| ![The main menu, Story Mode](docs/screenshots/main-menu.png) <br> *Main menu — Story Mode* | ![The game's own driving-controls screen while Story Mode loads](docs/screenshots/driving-controls.png) <br> *Driving controls screen* |
| ![The opening scene: the Radiator Springs Grand Prix banner over Main Street](docs/screenshots/grand-prix-scene.png) <br> *Opening scene — Radiator Springs Grand Prix* | ![Mater: "Ladies and gentlecars..."](docs/screenshots/mater.png) <br> *Mater on Main Street* |
| ![Lightning McQueen under the banner: "So let's get this show on the road!"](docs/screenshots/mcqueen.png) <br> *Lightning McQueen under the banner* | ![The award screen before the first race](docs/screenshots/award-info.png) <br> *Pre-race award screen* |
| ![The first race: McQueen at 101 mph on the desert road](docs/screenshots/race-desert.png) <br> *First race — 101 mph on the desert road* | ![Off the track: the game's own OFF TRACK reset](docs/screenshots/off-track.png) <br> *Off-track reset* |

*Initial bring-up captures in the Eye of Providence window at 1× (640 × 480) with the performance overlay enabled.*

---

## Controls

GameCube controllers and standard gamepads work out of the box. Default keyboard bindings and in-game driving actions (from the game's *Driving Controls* screen — note that in menus, the D-pad scrolls and `A` selects):

| Keyboard | GameCube | In-game action |
| :--- | :--- | :--- |
| Arrow keys | Control stick | Steer |
| `X` | A | Gas / confirm |
| `Z` | B | Brake / back |
| `C` | X | E-brake |
| `S` | Y | Tilt |
| `Q` | L | Powerslide |
| `W` | R | Boost / R |
| `D` | Z | Z |
| `I` `J` `K` `L` | C-stick | Rotate camera |
| `T` `F` `G` `H` | D-pad | Camera presets / menu navigation |
| `Return` | Start | Pause |
| `F5` / `F7` | — | Save state / load newest state |
| `F1` / `F3` / `F11` | — | Renderer menu / performance overlay / fullscreen |

---

## Save States

Press **`F5`** to save a state and **`F7`** to load the newest one (the **`F1`** menu's Save and Load do the same). A state captures the entire machine state (CPU, RAM, ARAM, modelled devices, Direct GX gather state, and GX registers); memory card saves are stored separately.

---

## Building from Source (Linux Bring-Up Tree)

This repository contains the Linux bring-up scripts, host setup, lift profile (`lift/lift-profile.json`), and Direct GX descriptor (`lift/dgx.json`). Everything generated from your disc is written to `../work` outside this checkout and is never committed (see `.gitignore`).

### Requirements

- Linux x86-64 with a Vulkan driver (`libvulkan.so.1`, `libpng16`, `libfreetype`)
- Clang 20 (or `clang`), CMake 3.25+, Ninja, Python 3.12+, `git`, `curl`, `patch`, `binutils` (`nm`)
- For the bring-up GTK launcher: `python3-gi` with GTK 3; for archives: `7z`
- Memory: Cars has 13,674 functions (plan for 32 GB RAM or adequate swap when building from source)

### Commands

```sh
# 1. Once: fetch renderer, build host, verify your disc, and run the lift into ../work
scripts/setup.sh "/path/to/your/Cars disc or archive"

# 2. Play via the graphical launcher...
scripts/launcher.sh
#    ...or straight from the command line
scripts/run.sh
```

---

## Bring-Up Notes

Detailed step-by-step bring-up history lives in [`docs/STATUS.md`](docs/STATUS.md). Key technical findings from the initial bring-up:

- **Disc & executable (`GKJE78`, USA):** `main.dol` is 4,031,520 bytes (`SHA-256 dc9180d8…1dea`), entry `0x80003154`, no REL modules, 24,012 files including 5 Bink movies (`.bik`, 71.7 MB) and 134 DSP-ADPCM sounds (`.adp`).
- **On-disc symbols:** The retail disc includes `/CarsGCN.elf` (5,049,264 bytes, unstripped, 13,396 named functions); converting it with `dtk elf2dol` produces a file byte-identical to `main.dol`.
- **Direct GX descriptor (`lift/dgx.json`):** `GXBegin` (`80365948`, header store `803659F4`, count in `r30`, `__GXData` at `r2-18368`, GX library `80362890..80369A48`) matched the reference word for word with zero known-stop patches required.
- **Idle loop & audio:** SDK `SelectThread` idle self-loop is at `0x8030D268`; AX DSP microcode (`0x1EC0` bytes, fnv `df45d3dc67675988`) matched the existing AX handler cleanly.
- **CPU-written XFB movies:** Bink logo movies decode directly into the XFB with no GX draws; fixed during bring-up in Eye of Providence (`0.1.5+`) so rows past the 448-row display copy are not displayed.

### Timed Bring-Up Log (2026-12-19, CST)

- **T+0** — Bring-up started (00:39:29 CST) from the disc archive and an empty GPL-3.0 repository.
- **T+14–16 min** — Disc unpacked and verified (`GKJE78`); `/CarsGCN.elf` verified byte-identical to `main.dol`; `GXBegin` (`80365948`) proven word for word.
- **T+19–24 min** — Initial host, scripts, lift profile, Direct GX descriptor, and idle-loop address (`0x8030D268`) committed.
- **T+24–40 min** — Full 13,674-function lift succeeded in 958.7 s with zero known stops (266 Direct GX sites).
- **T+57–117 min** — First boot through Bink logos (XFB green-frame fix landed in Eye of Providence `v0.1.26`), title screen, Story Mode, Radiator Springs opening scene, and live first race up to 101 mph with save states working.
- **2026-12-22** — First race driven to 1st place and memory card save verified across restart.

---

## License and Provenance

This repository is licensed under **GPL-3.0-only** ([`LICENSE`](LICENSE)). Third-party components and their licenses are documented in [`PROVENANCE.md`](PROVENANCE.md) (including vendored Hashi components under GPL-3.0 in `third_party/hashi/LICENSE`).

No game code, assets, or copyrighted materials from *Disney-Pixar Cars* are included. *Disney-Pixar Cars* belongs to its respective rights holders, who are not affiliated with this project.
