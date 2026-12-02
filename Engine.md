# Engine

`toolgun engine` shows the s&box install toolgun uses:

```console
$ toolgun engine
toolgun: passed over
  FACEPUNCH_ENGINE  /mnt/projects/sbox/engine/game  has no sbox or sbox.exe
/home/me/.local/share/Steam/steamapps/common/sbox
  found through  Steam
  executable     sbox.exe (the Windows build)
  sbox-cli       /home/me/.local/share/Steam/steamapps/common/sbox/bin/managed/sbox-cli.exe
  templates      5
```

An install is a folder holding the game executable, `sbox` or `sbox.exe`.
toolgun looks where `sbox-cli`'s own instructions look, in this order:

| Place | What it is |
|---|---|
| `--engine DIR` | The folder given on the command line. When given, nothing else is tried. |
| `FACEPUNCH_ENGINE` | The variable the s&box launcher sets to the install it ran from |
| Steam | `steamapps/common/sbox` in every Steam library that has s&box (app 590830) |

Steam libraries come from `steamapps/libraryfolders.vdf` in each Steam folder:
`~/.local/share/Steam`, `~/.steam/steam`, the Flatpak and the Snap folders on
Linux, `~/Library/Application Support/Steam` on macOS, and
`%ProgramFiles(x86)%\Steam` on Windows. A library counts as having s&box when
it has `appmanifest_590830.acf`; the install folder is the manifest's
`installdir`.

Places that do not hold an install are listed under **passed over**, so a stale
`FACEPUNCH_ENGINE` shows up without failing the lookup. When nothing is found,
every place is listed with the reason.

On Linux, Steam installs the Windows build and runs it under Proton. toolgun
reads it the same way; only the executable's name differs.

| Field | What it shows |
|---|---|
| found through | `--engine`, `FACEPUNCH_ENGINE` or `Steam` |
| executable | `sbox`, or `sbox.exe` for the Windows build |
| sbox-cli | The engine's MCP bridge, `bin/managed/sbox-cli` |
| templates | How many project templates `templates/` holds (see [New projects](New-Projects)) |

## Next

[Projects](Projects) shows, lists and checks projects.
