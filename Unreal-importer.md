# Unreal importer

The Unreal importer brings Unreal Engine content into an s&box project: an
Unreal project (its `.uproject` or folder, or a folder of its Content), or a
cooked game (its folder, a `.pak` or a `.utoc`). Static and skeletal meshes
become s&box models with their LODs, collision and materials; physics assets
become ragdolls; animations play on the meshes they belong to; levels become
s&box scenes with their meshes, lights, cameras, decals and landscapes as
terrain. It reads Unreal's files with
[CUE4Parse](https://github.com/FabianFG/CUE4Parse), so Unreal itself is not
needed.

```console
$ toolgun import unreal ~/Unreal/MyProject --to ~/MyGame
```

Open it from **Tools** in the toolgun window, or **Unreal importer** under
Tools in the sidebar. Below, a UE 5.7 project with the Starter Content, the
third-person template and the SimSandbox level is imported, then the cooked
Lyra Starter Game.

## 1. Open a source

![Opening a source](images/unreal-open.gif)

**Open file...** for a `.uproject`, `.pak` or `.utoc`, **Open folder...** for
a project, its Content or a cooked game, or drop it on the window. The summary
at the top counts what the source holds: models, levels, materials, textures,
animations, audio and the rest.

A project's `/Engine/` content (the sky sphere, basic shapes, engine materials)
is read from the engine's `Engine` folder: found beside the project, or chosen
under **Engine folder**.

## 2. Choose what to import

![Browsing and choosing](images/unreal-browse.gif)

- **Folders** on the left: click one to list what is in it and under it.
- **Search** names and paths, tick the kinds to list, and sort by name, type,
  triangles, size or path.
- Tick what to import: Ctrl+click or Space chooses a row, Shift+click a range,
  **Select all shown** everything listed. Grey rows (audio, blueprints,
  other) are listed but not imported.
- The row you click shows on the right: its thumbnail, type, triangles, size
  and package. A value too long for the panel is shortened; hover it for all
  of it.

An asset brings what it needs: a mesh its materials and textures, a level its
meshes, materials and terrain, an animation the mesh it plays on.

## 3. Import

![Importing](images/unreal-import.gif)

**Import into** an s&box project, or a folder in its Assets (**Choose...**
picks one). Everything goes under `Assets/unreal/<source>/`, mirroring the
source's package folders. **Import** (Ctrl+Enter) writes it; the command line
above does the same.

When it is done, the banner says what was written and where. **Open report**
opens `unreal_import_report.txt`: what was left out or approximated, such as
the meshes a construction script places, which is not run, and the sky dome
(the scene's own sky replaces it).

What becomes what:

| Unreal | s&box |
|---|---|
| Static mesh | `.vmdl` with its DMX in s&box's axes and inches, its LODs (Unreal's, or made by [LODs and collision](LODs-and-collision) for Nanite and dense meshes), its simple collision (else a convex hull) |
| Skeletal mesh | `.vmdl` with its skeleton and skinning, turned to face +X, its LODs, and its physics asset as a ragdoll |
| Animation sequence | a sequence of the mesh it plays on (the skeleton's preview mesh, else a mesh imported with it) |
| Material, material instance | `.vmat`: an editor material's node graph is baked into textures, then the [Material converter](Material-converter)'s rules apply; a cooked game's material is read from its parameters |
| Deferred decal material | `.decal` |
| Texture | PNG, at the size chosen |
| Level | `.scene`: meshes and instanced foliage, point, spot, rect (as spot) and directional lights, cameras, decals, the sky, landscapes as `.terrain` with their layers |

## 4. Cooked games

![A cooked game](images/unreal-cooked.gif)

A cooked game opens like a project. Its engine version is read from the game;
**Mappings...** picks the `.usmap` a game with unversioned properties needs
(one beside the game, as UE4SS writes it, is found), and AES keys open an
encrypted one. A cooked material has no node graph: its colour, normal,
roughness and metal textures and its parameters are read by their names, and
a glow whose mask cannot be known is left out (the report says so).

## 5. In s&box

The Starter Content's chair and ceiling lamp, and the UE5 mannequins Manny
and Quinn:

![Props and mannequins in s&box](images/unreal-sbox-props.png)

Manny falling as a ragdoll from his physics asset:

![Manny's ragdoll](images/unreal-sbox-ragdoll.gif)

The Starter Content's demo map with its floor tiles, material spheres and
house, lit by its sun, lamp and spot light:

![StarterMap in s&box](images/unreal-sbox-starter.png)

SimSandbox with its landscape as terrain, lit by its sun. Its grid material
(`MI_ProcGrid_Red`) places its checks by world position, with matte squares
and glossy grid lines; it is baked over one 2 m tile that the terrain repeats.
Far and close:

![SimSandbox in s&box](images/unreal-sbox-terrain.png)

The template's intro room with its decals: the corner dots and dashes along
the path on the floor, and the Unreal logo on a wall. The dashes take the
material's own spacing; the spacing the path's construction script sets for
each segment is not carried over (the report says so):

![Lvl_IntroRoom in s&box](images/unreal-sbox-decals.png)

The room's translucent orange wall ("Blocking Volume") and ramp marker are left
out, with a note in the report: their material shows only within a few metres
of the camera, so from where a player stands they draw nothing.

Lyra's mannequin, rifle, health pack and spawn pad, from the cooked game,
and the mannequin jogging:

![Lyra in s&box](images/unreal-sbox-lyra.png)

## Command line

```console
$ toolgun import unreal SOURCE                       # list what it holds
$ toolgun import unreal SOURCE --kind model --search Chair
$ toolgun import unreal SOURCE --to PROJECT --only /Game/Props/SM_Chair,/Game/Maps/Level
$ toolgun import unreal GAME --mappings GAME.usmap --to PROJECT --only ...
```

| | |
|---|---|
| `toolgun import unreal SOURCE` | List the assets: type, name, size and package path (`--json` for JSON) |
| `--to PROJECT\|DIR` | Import into a project or a folder in its Assets |
| `--kind KINDS` | model, scene, material, texture, animation, audio, other (comma separated) |
| `--search TEXT`, `--folder PATH` | Only names or paths with TEXT, only under PATH |
| `--sort name\|type\|tris\|size\|path` | List order |
| `--only PATH,...` | Import these package paths (in any case); without it, what the filter shows |
| `--engine-dir DIR` | The engine's `Engine` folder, for the `/Engine/` content a project uses |
| `--engine X.Y`, `--mappings FILE.usmap`, `--aes KEY,...` | A cooked game's engine version, mappings and AES keys (`[GUID:]0xKEY`) |
| `--size original\|4k\|2k\|1k\|512`, `--normal auto\|opengl\|directx\|keep\|flip` | Texture size and normal maps, as in the [Material converter](Material-converter) |
| `--threads N`, `--dry-run`, `--timing` | Models written at once; plan only; how long each stage took |

Reading a source needs .NET 10 (`./build.sh unreal` builds the reader).

## Speed

Imports with `--only` on 16 cores (a VM with other jobs running), the threads
the free memory allows. Cold: the first run; warm: run again. The reader
exports what is chosen each time, so the two match.

| Import | Cold | Warm | Peak memory | Written |
|---|---|---|---|---|
| StarterMap (UE 5.7 project) | 38.0 s | 38.1 s | 3.3 GB | 20 models, 50 materials, 129 textures, 1 scene |
| Chair, ceiling lamp, Manny, Quinn | 9.6 s | 10.4 s | 1.1 GB | 4 models, 6 materials, 30 textures |
| SimSandbox, with its landscape | 5.6 s | 5.5 s | 0.46 GB | 10 models, 19 materials, 39 textures, 1 scene |
| Lvl_IntroRoom, with 54 decals | 4.0 s | 3.5 s | 0.38 GB | 16 models, 22 materials, 27 textures, 1 scene |
| Lyra, cooked (UE 5.0): mannequin, rifle, health pack, spawn pad, jog | 5.1 s | 5.2 s | 2.2 GB | 4 models, 9 materials, 17 textures, 1 animation |

Most of StarterMap's time is its 50 materials (24 s): each editor material's
node graph is evaluated for every pixel of its textures, eight at once.
