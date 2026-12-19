# Status

## Timeline (2026-12-19, CST)

- 00:39:29 the Owner's go: `Disney_Pixar Cars.zip` and an empty repository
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
