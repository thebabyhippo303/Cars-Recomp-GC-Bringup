# Status

## Timeline (2026-12-19, CST)

- 00:39:29 start: `Disney_Pixar Cars.zip` and an empty repository
  (GPL-3.0 `LICENSE`). Queued behind Finding Nemo.
- 00:53 the archive is a 7-Zip file named `.zip` (its first bytes `37 7A BC
  AF 27 1C`; 857,879,142 bytes, SHA-256 `ed40e5c8…eddb`); one member,
  `Disney-Pixar Cars (USA).nkit.iso`, 1,418,084,352 bytes, unpacked into
  `../work/disc`. The reading of the three textbooks and the earlier port
  READMEs was finished first.
- 00:54 intake (`new_port.sh GKJE78`, into `../work/intake`): `GKJE78`
  "Cars", USA, header version byte 0, 24,012 files; `main.dol` 4,031,520
  bytes, SHA-256 `dc9180d89051973dc1bf4560e8c8d1b4d6b468d95b957cfbf765333e39021dea`,
  entry `0x80003154`; no REL modules. SDK builds: GX and OS Nov 10 2004; DVD
  Feb 12 2004; AX Dec 2 2003; AR and ARQ Nov 26 2003; PAD Aug 6 2003; VI, AI,
  DSP, EXI, SI and CARD Apr 17 2003. Data: 5 Bink movies (`.bik`, 71.7 MB),
  134 DSP-ADPCM `.adp` sounds, 212 `.str` files, 2 TPL textures. Disc
  SHA-256 `afe05d8c…7fdd`.
- 00:54 `/CarsGCN.elf` (5,049,264 bytes): ELF32 PowerPC big-endian
  executable, not stripped, entry `0x80003154`, 13,396 functions in its
  symbol table, written to `../work/intake/extra`.
- 00:54 `dtk elf2dol CarsGCN.elf` gives a DOL whose SHA-256 equals
  `main.dol`'s (the whole file, header included, 4,031,520 bytes): the ELF is
  this build, and its names are valid for `main.dol` by address.
- 00:55 `dtk elf config` writes the ELF's `symbols.txt` (13,396 functions)
  and `splits.txt` into `../work/intake/extra/elfcfg`.
- 00:55 the repository cloned. First commit: the Finding Nemo host,
  scripts, launcher and tests, renamed for this game; the README, STATUS and
  PROVENANCE true at that moment. The Direct GX descriptor and lift profile
  are not in it yet. Nothing was lifted, built or run.
- 00:55 Direct GX profile (`lift/dgx.json`, `dgx_game.py` with the ELF's
  names, `--ref-dol` Dino Thunder's `main.dol`, `--ref-gxbegin 8013EB10`):
  this game's `GXBegin` at `80365948` (0xD0 bytes), its header store
  `803659F4` (`sth r30,-32768(r3)`, the vertex count in r30), `__GXData` at
  `r2-18368`, GX library `80362890..80369A48`. The tool compared `GXBegin` word for word with
  Dino Thunder's (call targets and small-data accesses masked), found
  exactly one header store and one `__GXData` slot, and exited 0. In this
  mode the tool does not check the layout of `__GXData`'s vertex descriptor
  and attribute tables (`layout_checked` is empty): the first lift and boot
  will show it. `SelectThread` is named at `8030D11C` in the ELF's symbols;
  its idle loop is not derived yet.
- 00:58 first commit `904ff6b` pushed (above).
- 01:00 second commit: the Direct GX descriptor and the lift profile
  (`lift/lift-profile.json`: id `GKJE78`, `gx_profile` `dgx.json`, no known
  stops: the first lift decides whether one is needed). Not lifted, built or
  run.
- 01:01 the SDK idle loop, read from the game's own `SelectThread`
  (`8030D11C`, 0x228 bytes): `lwz r0,-28592(r13); cmplwi r0,0; beq` to itself
  at `8030D268` (the three words `800D9050 28000000 4182FFF8`; a second
  `lwz`/`cmplwi`/`beq` at `8030D278` branches back to an earlier call, not to
  itself, so it is not the idle loop). `scripts/run.sh` passes
  `--idle 0x8030D268:-28592`; the host checks those words against the DOL
  before using them. Not yet exercised: nothing has been run.
- 01:03-01:19 first lift (Kit 07 `c88fc71` with the known-stops patch
  available but no known stop given, `-O2`, 12 jobs, address space capped at
  22 GB, 958.7 s of which 616.8 s emit): no stop. 13,674 guest functions
  (the ELF names 13,396; the lifter's discovery finds the rest), 51,558 `bl`
  sites direct, 266 Direct GX sites in 120 files (120 scopes, 123 gather-pipe
  batches, 22 continuations, exactly one GXBegin lift), 106 static-record
  sites in 43 files, 21 functions with `mtmsr` (26 sites); 365 compilation
  units; one core `GKJE78.so`, 226,849,520 bytes, SHA-256
  `8a6645e15155cdd2e06cfa565175532d4a7e7a734fa1716d9c5eeeef1fbbd06b`. Not
  booted: the core has not been run, so the AX microcode, the `__GXData`
  layout and the first stop are still open.
- 2026-12-19 02:35 Eye of Providence 0.1.5 (tag commit `2da1430`, the CPU-written XFB) pinned in `scripts/build_eop.sh`. This game's boot checked on the published 0.1.5 library off screen: no flashed frame.
- 2026-12-19 01:36 first boot (laptop, renderer from EoP `main` at `49ef132`): no stop. Logo movies (Bink: Pixar, Buena Vista Games, THQ, the developer's) and the legal screen, 30 FPS; DSP microcode AX 0x1EC0 fnv `df45d3dc67675988`, accepted. Memory card A created.
- 01:47 the game window was left open on the live stream and its movies flashed green single frames: closed. Found off screen (private headless compositor, `AURORA_TRACE_XFB`): the XFB check hashed 480 rows while the game's display copies are 448 rows and it writes the 32 rows after them; fixed in EoP `1824c61` (only the copy's own bytes count). Dino Thunder showed the same flash for half-drawn frames; `2da1430` shows still-zero memory black. Released as EoP 0.1.5.
- 02:33-02:35 on the published EoP 0.1.5 library, on the live stream (24 live frames sampled first: none green): the logo movies (Start skips each), the title (Radiator Springs billboard, Press START), the main menu (Story Mode), Select Mode (Full Size), the driving-controls loading screen, the opening scene (Grand Prix banner, Mater "Ladies and gentlecars...", Doc, Sally, McQueen "So let's get this show on the road!"), the award screen. 30 FPS; CPU thread 80-94%, Speed 96-103%, Max 107-127%.
- 02:35-02:37 the first race, driven live (A gas, stick steers): 5th of 5 at the start, 20 -> 101 mph through Radiator Springs and into the desert, one OFF TRACK and the game's reset, back on the road at 101 mph. F5 states at field 9806 (start line) and 12785 (mid-race). Single frames down to 22 FPS.
- Host: the state files were named `*.fnstate` (Finding Nemo's name, left from the copy); now `*.carsstate` (the two states renamed). Loading a state not checked yet.
- 02:39 `--load-state` of the mid-race state (field 12785) on the rebuilt host: straight back into the race (5/5, lead -00:29.68), gas and steering work, the game's OFF TRACK 3-2-1 countdown with its arrow back to the road. Launcher picture taken (0.1.5 release, lift record `ppc/result.json` copied from the desktop lift so the launcher reads O2: its core SHA-256 matches).
- 2026-12-19 02:52 Performance numbers marked not clean (taken while the laptop also encoded the live stream); no measurement unless the run is clean. To be redone on an idle machine.
- 03:35-03:38 from the mid-race state: lap 1 finished (the lap counter at 2), McQueen back through Radiator Springs at 94 mph; several off-track resets. The laptop (CPU package 95 C, the stream running) throttled the game to 34-73% speed, 9-21 FPS, so play stopped there; a state saved on lap 2. The race is not finished yet.
- 2026-12-19 08:35 Eye of Providence 0.1.6 (tag commit `d5b8fdf`: a texture copy sampled through a larger texture descriptor sits at its top-left, which puts Budokai's projected shadows back under the fighters) pinned in `scripts/build_eop.sh`. This game was not re-run on 0.1.6.

## 2026-12-22

Played on the shared host [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) (`0f7f9a8`) with
Eye of Providence 0.1.14 and the core of 2026-12-19, from an empty memory card, at a quarter to half of the game's speed.

- A profile made and saved, and loaded after a restart.
- Story Mode, Full Size: the Radiator Springs Grand Prix driven to the end, 1st of 5 in 2:30.12, best lap 47.04.
- The game saved the win. After a restart the save loaded with 5 of 250 trophies. Two new events were open.
- Free driving in Radiator Springs, the map, the statistics, the pause menu and its Save Game.
- Controls checked one by one: stick steers, A gas, B brake and reverse, X emergency brake, Y with the stick tilts the car,
  L powerslide, Z opens the map in town, C-stick turns the camera, D-pad Up changes the view, Start pauses. R is boost, and
  the game had not offered it yet. The menus listen to the D-pad and the buttons, not to the stick.
- The session was recorded (45,509 fields, 12 min 39 s), and its replay ended in the same place.
- Found: about one save state in ten froze the game when it was loaded, because a report from the graphics chip was still on
  its way. Fixed in the shared host.
- The pinned Nimbus Lifter's successor (`6243a59`) translates the game without a stop: 13,674 functions.
