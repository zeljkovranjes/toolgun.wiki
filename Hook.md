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
| Hot reloads | Code a hot reload replaced is let go, so the editor's memory stays flat over reloads instead of growing with each one (`reload`) |
| Native Linux | Works with Steam's native Linux build of s&box as well as under Proton |
| macOS | What s&box needs to run under Wine; see [macOS](macOS) |

The first launch after you change code or assets compiles as before and fills
the cache; the gain comes from the next launch on. Nothing runs more work at
once than s&box does, so the computer stays as responsive as without the hook.

## The toolgun button

With the hook on, the editor's title bar has a **TOOLGUN** button beside the
project's badge, in toolgun's blue with the loading screen's colours under it.
It sits in the row of title bar buttons, so it covers nothing and stays where
it is when you move or reset the docks.

![The TOOLGUN button in the editor's title bar, with its tooltip](images/hook-button.png)

- **Click** opens toolgun's window on the project this editor has open, with
  this editor's s&box install. Each editor gets its own toolgun window: a
  second click brings that window to the front instead of opening another.
- **Right-click** lists the tools, to open one straight away: Retargeter,
  Rigger, Arm Retargeter, Weapon Importer, Ragdoll and hitboxes, LODs and
  collision, Material converter, Face shapes, Asset check, Shader quality and
  the importers.

![The tools on right-click](images/hook-button-menu.png)

![toolgun's window on the editor's project after a click](images/hook-button-window.png)

The window can be opened the same way from a terminal:
`toolgun-gui --session NAME --project PATH --engine DIR [--tool KEY]` opens
toolgun on that project and install, or hands the request to the window
already open for that session.

## MCP tools

With the hook on, the editor's own MCP server (the one `sbox-cli` and coding
agents connect to) also has toolgun's tools, so an agent finds them with
`search_tools` and runs them with `call_tool` beside s&box's own. Nothing is
written to the s&box folder; they are gone when the hook is off.

| Tool | What it does |
|---|---|
| `toolgun_asset_check` | Checks the project's assets (missing references, wrong capitals, stale or uncompiled files, oversized textures, unused files and the rest) and lists each finding with its fix |
| `toolgun_retarget_map` | Shows which bone plays each humanoid role in a rig, and whether its motion fits a target |
| `toolgun_retarget` | Retargets clips from FBX, glTF, BVH, VMDL and other rigs onto an s&box model, as a new model or added to one |
| `toolgun_rig` | Rigs and skins an unrigged humanoid mesh, with a ragdoll and hitboxes |
| `toolgun_ragdoll` | Fits physics bodies, joints and hitboxes to a rigged model |
| `toolgun_lod` | Makes levels of detail and collision for a model |
| `toolgun_material_scan` | Lists the materials in folders, packs, models and Unity or Unreal exports, and what each becomes |
| `toolgun_material_convert` | Converts them into s&box materials with their textures |
| `toolgun_weapon` | Turns a weapon model into an s&box weapon held by the Citizen or the Human |
| `toolgun_face_shapes_list` | Lists a head's facial shapes |
| `toolgun_face_shapes` | Copies expressions and visemes from one head onto another |
| `toolgun_open_window` | Opens toolgun's window on the project for the user, optionally on one tool |
| `prefab_create` | Saves game objects as a new prefab and links them to it |
| `prefab_instances` | Lists a scene's prefab instances and whether each differs from its prefab |
| `prefab_apply` | Writes an instance's changes into its prefab |
| `prefab_revert` | Puts an instance back to its prefab |
| `prefab_unlink` | Unlinks an instance from its prefab |

The toolgun tools run the toolgun that started the editor on the open project
and install, and answer with the command and what it printed. Paths can be
absolute, relative to the project or its Assets, or an install asset path such
as `models/citizen/citizen.vmdl`; what a tool writes into Assets is registered
and compiled in the editor right away. A failed command comes back as a tool
error with toolgun's message. Scenes, game objects, components, assets,
compiling, play mode, the console and screenshots are s&box's own tools
(`scene_tree`, `find_game_objects`, `set_component`, `asset_search`,
`compile_status`, `play_start`, `read_console`, `editor_camera_screenshot`,
`camera_screenshot` and others); placing a prefab is `create_game_object` with
`prefab`.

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

picasso on the native Linux build, hot reloaded 20 times (each reload edits a
`.csx` script), per reload from the first to the twentieth:

| Hot reloads | Stock | With the hook |
|---|---:|---:|
| .NET heap after a full collection | +132 MB | +0 MB |
| Resident memory | +209 MB | +57 MB |
| Script code generations alive after 20 reloads | 21 | 2 |

![RSS, .NET heap and script generations alive over 20 hot reloads: stock, the hook before the reload patch, and with it](images/hook-reload-memory.png)

## When something goes wrong

Turn single parts off with `TOOLGUN_SPEED_OFF=name,…` (or `all`), or for Steam
launches by writing the names into `speed-off` beside the hook. For the
collector, put `DOTNET_gcServer=0` in `environment` beside the hook. `toolgun
hook` shows the last lines of the hook's log, which says what each part did or
why it stepped aside.
