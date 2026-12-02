# Installation

## Install Odin

toolgun builds with the Odin compiler, dev-2026-12 or later, which links with
`clang`. On Linux, unpack the release into your home folder and link the
compiler onto the `PATH`:

```console
$ gh release download dev-2026-12 -R odin-lang/Odin -p 'odin-linux-amd64-*.tar.gz'
$ tar xzf odin-linux-amd64-dev-2026-12.tar.gz
$ mv odin-linux-amd64-nightly+2026-12-01 ~/.local/share/odin
$ ln -s ~/.local/share/odin/odin ~/.local/bin/odin
$ odin version
odin version dev-2026-12-nightly:709b1cf
```

Arch and CachyOS also package it (`pacman -S odin`), a release or two behind.

## Build toolgun

From a checkout of the repository:

```console
$ ./build.sh
```

`build.sh` writes `build/toolgun` with Odin's `-vet` and `-strict-style`
checks on. `./build.sh test` builds and runs the tests in `tests/`.

Put the binary on the `PATH` to run it from any project:

```console
$ ln -s "$PWD/build/toolgun" ~/.local/bin/toolgun
```

toolgun is tested on Linux and compiles for Windows and macOS. It needs nothing
at run time; s&box only for the commands that read the install (`engine`, `project templates`,
`project new`).

## Next

[Engine](Engine) shows how toolgun finds s&box.
