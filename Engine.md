# Engine

`toolgun engine` shows the s&box install toolgun uses:

```console
$ toolgun engine
toolgun: passed over
  FACEPUNCH_ENGINE  /mnt/projects/sbox/engine/game  has no sbox or sbox.exe
/home/me/.local/share/Steam/steamapps/common/sbox
  found through  Steam
  version        26.11.24a
  executable     sbox.exe (the Windows build)
  sbox-cli       /home/me/.local/share/Steam/steamapps/common/sbox/bin/managed/sbox-cli.exe
  templates      5
```

An install is a folder holding the game executable, `sbox` or `sbox.exe`, and
a `bin` folder. Every command that needs one (`engine`, `doctor`,
`project templates`, `project new`) finds it the same way.

## Where toolgun looks

| Order | Place | What it is |
|---|---|---|
| 1 | `--engine DIR` | The folder given on the command line. When given, nothing else is tried and nothing is saved. |
| 2 | Saved choice | The install picked last time (see [Several installs](#several-installs)). When it is still an install, nothing else is tried. |
| 3 | `FACEPUNCH_ENGINE` | The variable the s&box launcher sets to the install it ran from |
| 4 | `FACEPUNCH_ENGINE (user)` | Windows only: the user's value in the registry (`HKCU\Environment`), which a terminal opened before the launcher set it does not see |
| 5 | Steam | `steamapps/common/sbox` in every Steam library that has s&box (app 590830) |
| 6 | Running | The folder of a running `sbox`, `sbox-dev`, `sbox-server`, `sbox-launcher` or `sbox-standalone` |
| 7 | Search | Only when 3 to 6 found nothing: folders searched for an install |

Places 3 to 6 are all tried, and an install found twice (Steam's, and the
running `sbox-dev` in it) counts once.

### Steam

Steam's folders are, on Windows, the one the registry records
(`HKCU\Software\Valve\Steam\SteamPath`, then
`HKLM\SOFTWARE\WOW6432Node\Valve\Steam\InstallPath`) and
`%ProgramFiles(x86)%\Steam`; on macOS `~/Library/Application Support/Steam`;
elsewhere `$XDG_DATA_HOME/Steam`, `~/.local/share/Steam`, `~/.steam/steam`
(also Steam under FreeBSD's Linux emulation), and the Flatpak and Snap folders.
Each Steam folder's `steamapps/libraryfolders.vdf` lists its other libraries,
on any drive. A library has s&box when it has `appmanifest_590830.acf`; the
install folder is the manifest's `installdir`.

### Running

toolgun reads the executable of every program the user runs. A program under
Wine or Proton runs as `wine64-preloader`; toolgun takes its Windows path, such
as `S:\steamapps\common\sbox\sbox-dev.exe`, and follows the prefix's drive
link (`<WINEPREFIX>/dosdevices/s:`) to the folder on disk. So an editor open
through Steam and Proton is found even when Steam's own folders are not.

### Search

The search starts from every drive and the home folder on Windows,
`/Applications`, `/Volumes` and the home folder on macOS, and the home folder,
`/opt`, `/mnt`, `/media` and `/run/media` elsewhere. It goes at most 5 folders
deep and lists at most 50,000 folders in all. It skips hidden folders, links
to folders, an install's own folders, and folders that never hold one
(`node_modules`, `compatdata`, `shadercache`, `Windows`, `$Recycle.Bin`). On
this machine a search through `/mnt` (an NTFS FUSE mount) took 0.47 s and
found a source build and an old copy.

## Several installs

When more than one install turns up, toolgun lists them and asks:

```console
toolgun: found 2 s&box installs
  1  /mnt/projects/sbox/sbox-public/game                    FACEPUNCH_ENGINE  source build
  2  /home/me/.local/share/Steam/steamapps/common/sbox      Steam             26.11.24a
Use which install? [1-2, Enter for 1]: 2
toolgun: saved /home/me/.local/share/Steam/steamapps/common/sbox; toolgun engine --choose picks another
```

The answer is saved in toolgun's settings (`settings.json` in
`~/.config/toolgun` on Linux, `~/Library/Application Support/toolgun` on macOS,
`%LOCALAPPDATA%\toolgun` on Windows), so later runs neither look nor ask. A search
that finds one install saves it too, so the disk is searched once.

| Situation | What happens |
|---|---|
| Not a terminal (a script, a pipe, `doctor --json`) | Nothing is asked: the first install is used, and the list says so on standard error |
| `toolgun engine --choose` | The saved choice is ignored: every place is tried again and toolgun asks |
| `toolgun engine --use DIR` | DIR is checked, saved as the install to use, and shown; nothing else is tried |
| The saved install is gone (moved, uninstalled) | It is listed under **passed over**, and toolgun looks and asks again |
| `--engine DIR` | Used for that run only; the saved choice stays |

Places that do not hold an install are listed under **passed over**, so a stale
`FACEPUNCH_ENGINE` shows up without failing the lookup. When nothing is found,
every place is listed with the reason.

| Field | What it shows |
|---|---|
| found through | Where the install was found, as in the first table |
| version | The first line of the install's `.version`, or `source build` |
| executable | `sbox`, or `sbox.exe` for the Windows build |
| sbox-cli | The engine's MCP bridge, `bin/managed/sbox-cli` |
| templates | How many project templates `templates/` holds (see [New projects](New-Projects)) |

## Next

[Projects](Projects) shows, lists and checks projects.
