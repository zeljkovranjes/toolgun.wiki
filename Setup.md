# Setup

When toolgun finds no s&box, it offers to set it up: `toolgun setup`, or the
**s&box isn't set up** card on the [GUI](GUI)'s home and Install screens. With
an install that does not run, `toolgun doctor --fix` (or **Fix** in Doctor's
Problems) puts right what it can.

```console
$ toolgun setup --dry-run
$ toolgun setup
$ toolgun doctor --fix
```

Every step is checked before and after it runs, so running setup again does
only what is still missing. A step that needs root prints its command for you
to run instead; on macOS it asks through the system's password dialog.

| System | Route |
|---|---|
| Linux with Steam | Installs s&box and its editor through Steam, sets Proton for them when Steam has none, checks Vulkan, and puts the [hook](Hook) (or `env -u DOTNET_ROOT`) in their launch options |
| Linux without Steam | Installs Steam from Flathub for your user when `flatpak` is there, starts it and waits for you to sign in; otherwise prints your distribution's command |
| Linux from source (`--source`) | Clones `sbox-public` (into `--folder`, `~/sbox-public` by default), installs the .NET SDK it asks for into `~/.dotnet`, runs `Setup.sh` and checks the native build starts |
| macOS | See [macOS](macOS): Wine, Windows Steam and s&box in toolgun's own prefix |
| Windows | Installs s&box and its editor through Steam |

## What `doctor --fix` puts right

| Problem | Fix |
|---|---|
| `DOTNET_ROOT` or `DOTNET_ROOT_X64` set to a Linux path reaches s&box under Proton: "You must install .NET Desktop Runtime" | toolgun's `run` in the launch options clears them; `--no-hook` uses `env -u` instead. Doctor names the file that sets the variable |
| Steam started from a terminal passes that terminal's variables to games | Steam is restarted with the desktop session's environment |
| Steam restarted from a terminal cannot open the display ("Authorization required") | Restarts get the desktop's `XAUTHORITY` |
| The native build's .NET SDK is missing or not the version `global.json` asks for | Installed into `~/.dotnet` |
| A Proton version that does not run s&box | Set to one that does, with Steam closed |

Steam's own settings are only edited while Steam is closed: setup restarts it,
and refuses while s&box runs.
