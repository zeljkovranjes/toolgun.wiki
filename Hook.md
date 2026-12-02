# Hook

toolgun's hook goes into s&box's editor as it starts and changes it **in memory
only**. Nothing in the s&box folder is changed, and every change looks for what
it changes by name first: when an s&box update has moved or reshaped it, that
change logs why and steps aside, and the editor runs as shipped.

```console
$ toolgun hook on --restart-steam
$ toolgun hook
hook                                  on
file                                  /home/me/.config/toolgun/hook/toolgun-hook.dll
s&box (Steam user 1582697137)         env -u DOTNET_ROOT "/home/me/toolgun/build/toolgun" run -- %command%
s&box editor (Steam user 1582697137)  "/home/me/toolgun/build/toolgun" run -- %command%
```

## What it does

| | What you get |
|---|---|
| Loading window | A toolgun-blue frame with a **TOOLGUN** tab in its top left corner, and the progress bar in the `[cycl]` colours of Call of Duty: World at War (from [waw-color-tags]) |
| Status bar | A small **toolgun** mark at the right end of the editor's status bar |
| Startup | Project, editor and library code compiled once and loaded from a cache while it is unchanged; the engine's code files listed once instead of eight times; folder listings without a stat per entry (Linux); the Steam inventory wait capped |
| Compiling | Compiled assets and shaders kept in a cache keyed on everything the compile read, and restored when nothing changed; forced shader compiles use the engine's per-combo cache |
| Memory | Roslyn never runs for cached code, one shared reference per engine DLL, and one compacting collection while the loading window is still up |
| macOS | What s&box needs under Wine: Vulkan limits MoltenVK reports too low, gizmo lines without geometry shaders, no retry storm on a failed pipeline, no wait for a web sign-in offline Steam cannot give |

[waw-color-tags]: https://github.com/zeljkovranjes/waw-color-tags

## Performance

bullshido (6 project assemblies, 970 asset compiles, 7 shaders), Ryzen 7
7800X3D, the Windows build through Steam and Proton, process start to editor
window:

| | Stock | With the hook |
|---|---:|---:|
| Editor window, nothing changed since the last launch | 99.3 s | 79.4 s (−20%) |
| Memory 20 s after the window (RSS) | 6.0 GB | 4.3 GB (−28%) |
| Content build of a fresh clone (no compiled assets): first launch, as stock, vs cache filled | 36.7 s | 8.4 s |
| Editor window for that fresh clone: first launch vs cache filled | 106.4 s | 47.8 s (−55%) |

The native Linux build of `sbox-public`, same project:

| | Stock | With the hook |
|---|---:|---:|
| Editor window, warm | 72.6 s | 46.5 s (−36%) |
| Editor window, cold-ish | 82.8 s | 56.0 s (−32%) |
| Memory 20 s after the window (working set) | 4.5 GB | 2.7 GB (−40%) |
| Project code compile | 20.9 s | 0.3 s |
| Content build, compiled assets gone, cache filled | 48.9 s | 4.5 s |
| Shaders, `.shader_c` gone, cache filled | 27.0 s | 0.44 s |
| Seven shaders saved without a change | 96.5 s | 0.5 s |

The first launch after a code or asset change is as slow as before: it compiles
and fills the cache, and the gain comes from the next launch on. Most of what is
left is s&box's native asset system, which no managed patch reaches.

None of it makes the computer busier: no patch runs more compiles at once than
s&box does, the cache's clean-up runs at the lowest priority, and the one
collection that stops the program runs before the editor window shows.

## How it gets in

.NET loads the assembly `DOTNET_STARTUP_HOOKS` names before the program's `Main`.

- **Through Steam** (s&box and its editor, apps 590830 and 2129370): `toolgun hook on`
  puts `"<toolgun>" run -- %command%` in front of both apps' launch options, for
  every Steam user, keeping what was there. `toolgun run` sets the variable and
  then becomes the game, as `env` does, so Steam's launch chain stays as it was.
  Under Proton it gives the hook's path as `Z:\…` and clears `DOTNET_ROOT`,
  which otherwise stops `sbox-dev.exe` with "You must install .NET Desktop Runtime".
  Steam rewrites its settings when it exits, so the change needs Steam closed:
  `--restart-steam` closes and restarts it, and refuses while s&box runs.
- **A native install** opened with `toolgun project open` gets the variable
  directly.
- **macOS**: `toolgun project open` starts s&box under toolgun's Wine with it.

`toolgun hook off --restart-steam` takes toolgun out of the launch options
again and leaves the rest as it was. Without the hook file, `toolgun run` runs
the game as it would have, so a missing hook never stops s&box. If toolgun
itself is removed, turn the hook off first: Steam would not find `toolgun run`.

## Switches

| Variable | What it does |
|---|---|
| `TOOLGUN_SPEED_OFF=name,…` or `all` | Leaves those patches out: `timing`, `codecache`, `refcache`, `stamps`, `inventory`, `casing`, `trim`, `compile-cache`, `shader-cache`, `shader-combos`, `compile-timing` |
| `TOOLGUN_COMPILE_CACHE=DIR` | Where compiled assets and shaders are kept (20 GB at most) |
| `TOOLGUN_HOOK_LOG=FILE` | Where the hook logs; `hook.log` beside the hook otherwise |

## Log

`hook.log` beside the hook has one line per event: what was installed, what was
skipped and why, every startup phase with its time, compile and shader times,
and memory at the window. `toolgun hook` shows its last lines, and the Install
screen of the [GUI](GUI) shows them too.

```console
2026-12-02 06:03:41  sbox-dev  speed: TOTAL process start to editor window 81034 ms
2026-12-02 06:03:41  sbox-dev  editor badge shown
```
