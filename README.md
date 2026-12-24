# frmanager

**frmanager** is the Frottle package manager, written entirely in Frottle.
It installs the Frottle toolchain system-wide, downloads files, clones/updates
frackages, and builds/installs packages on device.

## One-line install (fresh system)

```sh
curl -fsSL https://raw.githubusercontent.com/frottle/frmanager/main/install | sh
```

This downloads the stage-0 bootstrap seed, the Frottle prelude, the
self-hosted interpreter, and `frmanager`, then installs:

- `frottle` -> `$PREFIX/bin/frottle`
- `frmanager` -> `$PREFIX/bin/frmanager`
- runtime -> `$PREFIX/share/frottle/`
- frackages -> `$PREFIX/share/frottle/frackages`
- the radical `frinter` linter package

Set `FRMANAGER_PREFIX` to install elsewhere (default `/usr/local`).

## Usage

```sh
frmanager install                  # install frottle + frmanager system-wide
frmanager update                   # clone or update frackages
frmanager list                     # list packages
frmanager search <term>            # search packages
frmanager info <package>           # show manifest
frmanager build <package>          # typecheck/build a package on device
frmanager install-package <package># build and install a package
frmanager download <url> <dest>    # download a file with curl
frmanager status                   # show diff-memory manager state
```

Environment variables: `FRMANAGER_PREFIX`, `FRACKAGES_DIR`, `FROTTLE_REPO`,
`FROTTLE_BIN`, `FRMANAGER_SRC`.

The manager state is stored in a diff-managed Frottle space (`spaceUpdate`),
so only changed fields are patched and compacted automatically.

## License

AGPL-3.0-or-later. See `LICENSE` and `NOTICE`.
