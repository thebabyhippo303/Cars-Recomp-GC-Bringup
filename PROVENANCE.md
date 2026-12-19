# Provenance

Everything in this repository is GPL-3.0-only unless a file says otherwise.

## Started from

- **Finding Nemo GameCube port** (same owner, GPL-3.0-only,
  https://github.com/thebabyhippo303/Finding-Nemo-Recomp-Bringup) at
  `a231f1f`: the host (`host/`), scripts, launcher, tests and build files,
  renamed (`cars-gc`,
  `CARS_*` switches, `scripts/carsdisc.py`) and adapted to this game (disc ID,
  `main.dol` digest). It carries the save states and the draw-done ordering
  written in the BIONICLE Heroes and Battalion Wars ports. Its own provenance
  carries over with the files: it started from the BIONICLE Heroes port
  (https://github.com/thebabyhippo303/Bionicle-heros-recomp) at `719c4c0`,
  which started from the Power Rangers: Dino Thunder port at `69f0acf`, which
  started from the Yu-Gi-Oh! The Falsebound Kingdom port
  (https://github.com/thebabyhippo303/Yu-Gi-Oh-The-Falsebound-Kingdom-Timed-Bring-Up
  at `c73687c`), which started from the Harvest Moon: A Wonderful Life port,
  which started from the Super Mario Sunshine port, which started from the
  Beyblade VForce port (Hashi components in `third_party/hashi`,
  the DejaVu font for the IPL ROM font).
- **What was not carried over from the Finding Nemo tree:** its lift profile,
  its Direct GX descriptor and its idle-loop address, which are that game's
  addresses; this game's own are in `lift/` and `scripts/run.sh`, derived
  from its executable (`docs/STATUS.md`).
- Function names and boundaries: the game's own `/CarsGCN.elf` on its disc,
  byte-identical to `main.dol` once converted with `dtk elf2dol` (the
  SHA-256 of the two files is the same); the names stay in `../work`, outside
  this repository.
- Not used: any decompilation of this game, any emulator code.
- **Lifter:** the public Nimbus Lifter at commit `70c9e2c`, which has the
  `known_stops` profile option and the Direct GX tool's named-difference
  options inside it; the per-port patch to a private copy of Kit 07
  (`c88fc71`) that the earlier ports carry is not used here.

## Hashi

`third_party/hashi` holds Hashi components (`gc-dev`: memory card, DTK, SRAM;
`gc-cheats`). Upstream, https://github.com/thebabyhippo303/hashi-lib, is now
licensed GPL-3.0 (its `LICENSE` at `5759a7031c9cbeef36b8af0333ca1bca4ca06981`,
copied to `third_party/hashi/LICENSE`); its source files still carry the MIT SPDX
header they had, as the copies here do.
