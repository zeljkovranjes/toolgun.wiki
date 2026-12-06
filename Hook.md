# Hook

toolgun's hook makes s&box's editor open faster and use less memory. It changes
the editor **in memory only**: nothing in the s&box folder is touched, and when
an s&box update changes something the hook relies on, that part turns itself
off and the editor runs as shipped.

```console
$ toolgun hook on --restart-steam
$ toolgun hook off --restart-steam
```

`on` adds toolgun to the launch options of s&box and its editor in Steam;
`off` takes it out again and leaves your own options as they were. Steam must
restart for either, which `--restart-steam` does (it refuses while s&box runs).
Projects opened with `toolgun project open` get the hook directly. If you
uninstall toolgun, turn the hook off first.

## What it speeds up

| | |
|---|---|
| Opening a project | Project, editor and library code is compiled once and loaded from a cache while it is unchanged; game mounts (Half-Life 2 and the rest) load beside the project instead of before it; on Linux, the engine's checks for files that don't exist are answered from folder listings |
| Garbage collection | Server GC with as many threads as the load needs (.NET's DATAS): opening picasso and playing it spends 11 s in GC pauses instead of 55 s, and the editor reads far less back from swap when memory is short |
| MCP | The editor's MCP endpoint opens once the project has loaded, not after Steam's networking starts, so a slow Steam client no longer holds it back |
| Compiling | Compiled assets and shaders are kept in a cache and restored when nothing changed |
| Memory | Less of it: the compiler doesn't run for cached code, and memory left over from loading is given back before the editor window shows |
| Native Linux | Works with Steam's native Linux build of s&box as well as under Proton |
| macOS | What s&box needs to run under Wine; see [macOS](macOS) |

The first launch after you change code or assets compiles as before and fills
the cache; the gain comes from the next launch on. Nothing runs more work at
once than s&box does, so the computer stays as responsive as without the hook.

## Performance

bullshido (6 project assemblies, 970 asset compiles, 7 shaders) on a Ryzen 7
7800X3D, through Steam and Proton, from start to the editor window:

| | Stock | With the hook |
|---|---:|---:|
| Editor window, nothing changed since the last launch | 99.3 s | 79.4 s (−20%) |
| Memory 20 s after the window | 6.0 GB | 4.3 GB (−28%) |
| Content build of a fresh clone, cache filled | 36.7 s | 8.4 s |
| Editor window for that fresh clone | 106.4 s | 47.8 s (−55%) |

The native Linux build of `sbox-public`, same project:

| | Stock | With the hook |
|---|---:|---:|
| Editor window | 72.6 s | 46.5 s (−36%) |
| Memory 20 s after the window | 4.5 GB | 2.7 GB (−40%) |
| Project code compile | 20.9 s | 0.3 s |
| Content build, compiled assets gone, cache filled | 48.9 s | 4.5 s |
| Shaders, `.shader_c` gone, cache filled | 27.0 s | 0.44 s |
| Seven shaders saved without a change | 96.5 s | 0.5 s |

A project on a slow drive costs far more than any of this: on Linux, an NTFS
drive mounted with ntfs-3g added about 45 s to every launch under Proton.
`toolgun doctor` finds it and `toolgun doctor --fix` switches it to the kernel's
ntfs3 driver, or `toolgun project move` moves the project to a fast drive. Left
on ntfs-3g, the hook takes part of the cost back by answering the engine's
checks for missing files itself:

| | Without | With |
|---|---:|---:|
| Proton, project on NTFS through ntfs-3g | 120.8 s | 89.6 s (−26%) |
| Native build, s&box itself on NTFS through ntfs-3g | 43.2 s | 34.6 s (−20%) |

On a fast drive it makes no measurable difference. The Proton row comes from a
second machine whose NTFS drive is an image file, slower than a real disk.

picasso on the native Linux build, with the editor held to 8 GB of RAM and
compressed swap, from start through 30 s of play:

| Short of memory | Stock | With the hook |
|---|---:|---:|
| MCP answers | 338.7 s | 316.4 s |
| Play until the scene runs | 60.8 s | 56.9 s |
| Read back from swap | 12.6 GB | 8.6 GB |
| GC pauses | 61.8 s | 20.8 s |

## When something goes wrong

Turn single parts off with `TOOLGUN_SPEED_OFF=name,…` (or `all`), or for Steam
launches by writing the names into `speed-off` beside the hook. For the
collector, put `DOTNET_gcServer=0` in `environment` beside the hook. `toolgun
hook` shows the last lines of the hook's log, which says what each part did or
why it stepped aside.
