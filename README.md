# BIT.TRIP SAGA Recompiled

**Version 1.0.0**

A dedicated Nintendo 3DS desktop build for **BIT.TRIP SAGA**, based on Zakuro and 3dsrecomp.

Other games are filtered out of the library and rejected when launched directly. Supply your own legally obtained, decrypted game dump; this project does not distribute ROMs or game assets. Title-specific native code is built locally.

## Supported title IDs

| Region | Title ID |
|---|---|
| USA | `0x0004000000045F00` |
| Europe | `0x0004000000075F00` |

## Verified RecompLauncher dump fingerprints

| Region | Size | CRC32 |
|---|---:|---|
| USA | 536,870,912 bytes | `1FABA10E` |

Other listed region(s) are recognized by title ID and the runtime parser but are not fingerprint-verified in the launcher manifest yet.

## Build

```sh
cargo build --release --workspace
cargo test --release --workspace
```

GitHub Actions builds on Windows, Linux and macOS. macOS packaging creates a DMG containing the complete `.app` and smoke-tests it.

## Releases

Windows x86-64 ZIP, Linux x86-64 AppImage and tarball, macOS Apple-silicon DMG, and macOS Intel DMG. Release publication is manual and happens only after package checks succeed.

Game recognition does not imply full playability. Boot, graphics, audio, input, saves and progression still need validation with real game dumps.
