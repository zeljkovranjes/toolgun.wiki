# GUI

`toolgun-gui` is the desktop app: the same use cases as the command line, in a
window drawn with [Clay] and SDL3. Each screen shows the `toolgun` command that
does the same thing, with a button to copy it.

[Clay]: https://github.com/nicbarker/clay

```console
$ ./build.sh gui
$ build/toolgun-gui
```

## Screens

| Screen | What it shows |
|---|---|
| Home | The first screen: one drop area that fills the window, with toolgun's name, **New project** and **Open project…** centred in it. At the top right: the install's version and whether it is up to date (Up to date, Update ready, Update available, Behind master, Not a public release), from the Doctor report the window reads at start, or how an update goes while one runs. Hovering it shows the latest release, how far behind, the Steam build waiting and what to do; a click opens the update window when there is an update, Doctor otherwise |
| Projects | A folder's projects with their check result, a filter over title, ident and path, the recent projects, and **Open project…** for a `.sbproj` anywhere |
| Project | One project's settings and findings, errors first, **Open in s&box**, **Open .sbproj** and **Check again** |
| New project | Template, title and folder, the path that will be made, and why **Create project** is not ready yet |
| Doctor | Problems first with what to do about each and a **Fix** for those toolgun can put right, then the report; **Copy report** and **Copy as JSON** copy what `toolgun doctor` and `toolgun doctor --json` print |
| Install | Every install found, the one in use, **Choose folder…** for one toolgun did not find, **Update…**, and the [hook](Hook) with **Turn on**/**Turn off** |
| Tools | The [Retargeter](Retargeter) and the [Rigger](Rigger), each ticked on or off and opened in a window of its own; the ones that are on also show in the sidebar |

With no s&box found, Home and Install show **s&box isn't set up** with the
choices for the system; picking one opens the setup window: its steps, a live
console, and Cancel. See [Setup](Setup).

Every screen but Home has the screens and the install in use on the left;
toolgun's name there goes back to Home.

## Update

The update window lists every install toolgun knows of, how each is updated
(see [Update](Update)), those with the same version, and ticks the one in use.
**Update** shows each install's state (Waiting for s&box to close, Waiting for
Steam, Queued in Steam, Downloading 45%, Installing 80%, Pulling from GitHub,
Building, Up to date, Failed) with a progress bar and the latest line of its
log. **Show console** shows every step with the local time, kept on the newest
line until you scroll up; **Copy log** copies it all. **Hide** leaves the
update running, its state on the front page; **Stop** stops following it
(Steam goes on by itself). The screen under the window takes no input.

## Open project

**Open project…** takes a `.sbproj` or a folder in a project, checks it and
shows it; it goes first in the recent projects. A `.sbproj` or project folder
dragged onto the window opens the same way, from any screen. **Open in s&box**
starts the editor on it, as `toolgun project open` does: the native
`sbox-dev`, or for the Windows build on Linux
`steam -applaunch 2129370 -project Z:\…`. The command that ran is shown under
the button. The back link returns to the screen the project was opened from.

## Keys

| Key | Does |
|---|---|
| Ctrl+O | Open project… |
| Ctrl+N | New project |
| F5 | Refresh the list, check the project again, run Doctor again, or look for installs again |
| Tab, Shift+Tab | Move between controls |
| Up, Down, Home, End | Move in a list |
| Enter | Open the selected project; create the project from any field of the form |
| Esc | Leave the New project form |
| Ctrl+A, Ctrl+C, Ctrl+V, Ctrl+X | In text fields |

## Settings

The app keeps the projects folder and the last folder for new projects in
`gui.json`, next to toolgun's `settings.json` (see [Engine](Engine)). The
install in use and the recent projects are shared with the command line.

## How it stays fast

Reading the disk, the lookup, Doctor and GitHub run on worker threads, each
with its own arena; the window draws only on input or while a job runs, so an
idle window takes no CPU. Long jobs show what they have done so far and can be
cancelled. Text is drawn from a glyph atlas built from the fonts in the binary
(Inter and Roboto Mono), at the display's scale, so it is sharp at 100% to 200%.
The theme follows the OS's dark or light setting.

## Screenshots without a display

`toolgun-gui --screenshot FILE.bmp` draws a screen, waits for its jobs, saves
the frame and exits, which checks a screen at any scale and theme from a
script:

```console
$ SDL_VIDEO_DRIVER=offscreen build/toolgun-gui --screenshot projects.bmp \
    --folder ~/games --scale 1.5 --theme light --size 1650x1080
```

| Option | Does |
|---|---|
| `--screen NAME` | `home` (the default), `projects`, `project`, `doctor`, `install` or `new_project` |
| `--folder DIR` | List the projects in DIR |
| `--project PATH` | Open the project |
| `--input STEPS` | Input before the screenshot: `click X,Y`, `type TEXT`, `key NAME`, `key ctrl+A` or `drop PATH`, separated by `;` |
| `--scale N`, `--theme dark\|light`, `--size WxH` | Display scale, theme and window size |

The run saves settings like any other, so point `XDG_CONFIG_HOME` at a scratch
folder to keep them out of yours.

## Platforms

Clay ships prebuilt for Linux x64, macOS (x64 and arm64) and Windows x64. On
Linux and macOS, `build.sh` builds Odin's `stb_truetype` once when the Odin
install lacks it. The app is tried on Linux; Windows and macOS build but are
untested.
