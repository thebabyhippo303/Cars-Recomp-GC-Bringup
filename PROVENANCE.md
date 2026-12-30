# Provenance

## Game input (not in this repository)

- Cars, GameCube `GKJE78`, SHA-256 of `main.dol`: `dc9180d89051973dc1bf4560e8c8d1b4d6b468d95b957cfbf765333e39021dea`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.4

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `cars-gkje78-linux-x86_64.run` | `310374a72119b126125bcfe3a698427f3479fca0b3c9b1c82dfd53a24078064f` |
| Windows x64 | `cars-gkje78-windows-x86_64.exe` | `ed2efae1b7bb2d707bf154e2a40ae25fad79f9c3ee97b666a9092c35bcfd3d80` |
| Android arm64 | `cars-gkje78-android-arm64.apk` | `98cb5ca891c7e45559ff51146bba014d6089b8e23ed382e6aea10a546822726d` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.24` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
