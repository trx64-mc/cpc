# Amstrad CPC

The Amstrad CPC 464, 664 and 6128 for TRX64U MultiCore on the C64 Ultimate and the Ultimate 64 Elite II (XC7A50T).

| Core | Folder | Version |
|---|---|---|
| Amstrad CPC 464 / 664 / 6128 | `cores/cpc/` | 0.4.0 |

Each core is a large core: its own bitstream, its own `.cor`, its own app. State in the registry: experimental.

The three CPC models with floppy images (`.dsk`).

## ROMs

Not in this repository and not in a `.cor`. Put the OS, BASIC and AMSDOS ROM files into the core's ROM folder; the menu names a missing one.

## Get it

Install from the host menu (F5 Download) once the core is in the [registry](https://github.com/trx64-mc/registry), or take the `.cor` of a
[release](https://github.com/trx64-mc/cpc/releases) and copy it to `cores/` on the USB stick or the SD card. `manifest.json` and `SHA256SUMS` beside it give its SHA-256.

## Build

[BUILD.md](BUILD.md). Everything the bitstream is built from is in this repository.

## Issues and changes

Report problems with this core in the [issues of TRX64U MultiCore](https://github.com/Jondalar/TRX64U-MultiCore/issues), not in this repository. [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

GPL-3.0 ([LICENSE](LICENSE)). Files copied from elsewhere keep their own notices ([LICENSING.md](LICENSING.md), [PROVENANCE.md](PROVENANCE.md)).
