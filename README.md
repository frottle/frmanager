# frmanager

**frmanager** is the Frottle package manager, written entirely in Frottle.
It installs the Frottle toolchain system-wide, downloads files, clones/updates
frackages, and builds/installs packages on device.

## One-line install (fresh system)

```sh
curl -fsSL https://raw.githubusercontent.com/frottle/frmanager/main/install | sh
```

Non-root installs default to `$HOME/.local` (no sudo needed); root installs to
`/usr/local`. The bootstrap shell only fetches and launches the Frottle seed;
every package-manager operation is implemented in Frottle using Frottle
builtins (`mkdir`, `copyFile`, `chmod`, `downloadFile`, `checkFile`,
`runFile`), with zero `runCommand`/shell-outs.

Installed layout:

- `frottle` -> `$PREFIX/bin/frottle`
- `frmanager` -> `$PREFIX/bin/frmanager`
- runtime -> `$PREFIX/share/frottle/`
- frackages -> `$PREFIX/share/frottle/frackages`
- the radical `frinter` linter package

Set `FRMANAGER_PREFIX` to install elsewhere.

## Usage

```sh
frmanager install                  # install frottle + frmanager
frmanager install <package>        # alias for install-package <package>
frmanager update                   # download/update frackages (Frottle HTTPS)
frmanager list                     # list packages
frmanager search <term>            # search packages
frmanager info <package>           # show manifest
frmanager build <package>          # typecheck/build a package on device
frmanager install-package <package># build and install a package + deps
frmanager remove <package>         # remove an installed package
frmanager uninstall                # remove frottle + frmanager from prefix
frmanager run <package> [args...]  # run an installed package
frmanager download <url> <dest>    # download a file over http/https
frmanager self-update              # update frottle + frmanager to latest commit
frmanager check-updates            # check GitHub for newer commit versions
frmanager version                  # show commit-hash versions
frmanager status                   # show diff-memory manager state
```

Environment variables: `FRMANAGER_PREFIX`, `FRACKAGES_DIR`, `FROTTLE_REPO`,
`FROTTLE_BIN`, `FRMANAGER_SRC`.

The manager state is stored in a diff-managed Frottle space (`spaceUpdate`),
so only changed fields are patched and compacted automatically.

## License

AGPL-3.0-or-later. See `LICENSE` and `NOTICE`.
