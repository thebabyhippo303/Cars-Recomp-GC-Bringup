# Provenance

## Game input (not in this repository)

- Cars, GameCube `GKJE78`, SHA-256 of `main.dol`: `dc9180d89051973dc1bf4560e8c8d1b4d6b468d95b957cfbf765333e39021dea`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.5

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `cars-gkje78-linux-x86_64.run` | `a35e9b4251f907212b8df3a35a7a4f0795f14c482e23a2aba58d0429b990115a` |
| Windows x64 | `cars-gkje78-windows-x86_64.exe` | `c06dfebea7a713a91c712336505291a086df7cb46bf34d0ce8389cfac2ff9ea3` |
| Android arm64 | `cars-gkje78-android-arm64.apk` | `76ee32605a2a1c5fa680952da46c1f18fc7e46062ab1cb68d0f7b115646515a5` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `6d4b5437bf5b5f779dc0931b54af9e8170af176b` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.26` |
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
