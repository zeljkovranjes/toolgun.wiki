# Godot importer

The Godot importer brings Godot content into an s&box project: a Godot 3 or 4
project (its folder or `project.godot`), or an exported game (its `.pck`, or
the executable with the pack inside). Scenes become s&box scenes and other
packed scenes prefabs, with their transforms, models, lights, cameras,
colliders, bodies, GridMaps and environment. Models come in with their
materials, skeletons and clips. A whole project takes under a second; the
largest tried, Godot's third-person shooter demo, takes about 6 seconds.

```console
$ toolgun import godot ~/Games/platformer --to ~/MyGame
```

Open it from **Tools** in the toolgun window, or **Godot importer** under Tools
in the sidebar. Below, Godot's 3D platformer demo is imported.

## 1. Open a source

![Opening a source](images/godot-open.gif)

**Open file...** for a `project.godot`, a `.pck` or a game's executable,
**Open folder...** for a project, or drop it on the window. A pack is unpacked
into toolgun's cache once; opening it again reads the cache.

The summary at the top says which Godot made it and counts what the source
holds: models, prefabs, scenes, materials, textures, animations, audio and the
rest.

## 2. Choose what to import

![Browsing and choosing](images/godot-browse.gif)

- **Folders** on the left are the `res://` folders: click one to list what is
  in it and under it.
- **Search** names and paths, tick the kinds to list, and sort by name, type,
  triangles, size or path.
- Tick what to import: Ctrl+click or Space chooses a row, Shift+click a range,
  **Select all shown** everything listed. Grey rows (scripts, audio, fonts) are
  listed but not imported.
- The row you click shows on the right: its model drawn from what the import
  reads, its type, triangles, size and `res://` path.

A scene brings what it needs: the scenes it instances, their models, meshes
and materials.

## 3. Import

![Importing](images/godot-import.gif)

**Import into** an s&box project, or a folder in its Assets (**Choose...**
picks one). Everything goes under `Assets/godot/<source>/`, mirroring the
`res://` folders. **Import** (Ctrl+Enter) writes it; the command line above
does the same.

When it is done, the banner says what was written and where. **Open report**
opens `godot_import_report.txt`: the scripts and nodes with no s&box
counterpart (particles, audio players, CSG shapes) and notes on what was left
out.

What becomes what:

| Godot | s&box |
|---|---|
| Scene (`.tscn`, `.scn`) | `.scene` for the main scene and any with a camera, sun, environment or GridMap; `.prefab` for the rest. 2D and UI scenes are left out |
| Model file (glTF, GLB, FBX, Blender, OBJ, DAE) | `.vmdl` with its DMX in s&box's axes and inches: the mesh Godot imported, or the file itself in a project never opened in Godot |
| Skeleton and AnimationPlayer | the model's bones and sequences, one per clip, the scene's autoplay clip playing |
| Mesh resource, primitive meshes | `.vmdl` |
| StandardMaterial3D, ORMMaterial3D, ShaderMaterial | `.vmat` by the [Material converter](Material-converter)'s rules; Godot's compressed textures (BC, ETC2, ASTC) decoded |
| MeshInstance3D | Model Renderer, or Skinned Model Renderer for a model with bones |
| DirectionalLight3D, OmniLight3D, SpotLight3D | the same lights, their energy and range matched |
| Camera3D | Camera, its field of view kept on the same axis |
| CollisionShape3D under a body | box, sphere, capsule, hull or mesh collider; a trigger under an Area3D |
| RigidBody3D | Rigidbody |
| GridMap | its cells as one model with collision |
| WorldEnvironment | sky, ambient light and fog |
| A humanoid skeleton | a [Retargeter](Retargeter) preset (`godot_<model>`) |

Godot 3 projects keep a character's skeleton and clips in its own scene, as
the Godot 3 platformer's robot does; the importer makes that one animated
model too.

## 4. Exported games

![An exported game](images/godot-game.gif)

An exported game opens like a project: its `.pck` (or the executable with the
pack inside) is read, Godot 3 and 4 packs alike. An encrypted pack needs the
export's key, 64 hex digits (**Encryption key** in the side panel, or `--key`).

## 5. In s&box

Each s&box image (top) beside Godot 4.7's own render of the same view
(bottom). The platformer's level, its enemies and coins where Godot puts them:

![The platformer in s&box and Godot](images/godot-sbox-platformer.png)

Truck Town, its terrain, houses, trees and track (Godot's fog is thicker):

![Truck Town in s&box and Godot](images/godot-sbox-truck.png)

Kenney's Starter Kit 3D Platformer:

![The Kenney kit in s&box and Godot](images/godot-sbox-kenney.png)

The platformer's robot and enemy, and Kenney's character (s&box left, Godot
right of each pair). The robot's material takes its colour from the mesh's
vertex colours, which s&box's shaders do not draw, so it is grey where Godot
shows it dark blue; the report says so.

![Models in s&box and Godot](images/godot-sbox-models.png)

The robot's run clip, every frame, in s&box (left) and Godot (right):

![The run clip in s&box and Godot](images/godot-sbox-run.gif)

The Godot 3 platformer's stage and robot in s&box:

![The Godot 3 platformer in s&box](images/godot-sbox-godot3.png)

## Command line

```console
$ toolgun import godot SOURCE                       # list what it holds
$ toolgun import godot SOURCE --kind model --search robot
$ toolgun import godot SOURCE --to PROJECT --only res://player/player.tscn
$ toolgun import godot game.pck --key HEX --to PROJECT
```

| | |
|---|---|
| `toolgun import godot SOURCE` | List the assets: type, name, size and path (`--json` for JSON) |
| `--to PROJECT\|DIR` | Import into a project or a folder in its Assets |
| `--kind KINDS` | model, prefab, scene, material, texture, animation, audio, other (comma separated) |
| `--search TEXT`, `--folder PATH` | Only names or paths with TEXT, only under PATH |
| `--sort name\|type\|tris\|size\|path` | List order |
| `--only ID,...` | Import these `res://` paths; without it, what the filter shows |
| `--key HEX` | An encrypted pack's key |
| `--size original\|4k\|2k\|1k\|512`, `--normal auto\|opengl\|directx\|keep\|flip` | Texture size and normal maps, as in the [Material converter](Material-converter) |
| `--no-presets` | No Retargeter presets from humanoid skeletons |
| `--threads N`, `--dry-run`, `--timing` | Models written at once (by default as many as the free memory holds); plan only; how long each stage took |

## Speed

Whole sources on 16 cores (a VM with other jobs running), the threads the
free memory allows. Cold: nothing cached; warm: run again.

| Source | Cold | Warm | Peak memory | Written |
|---|---|---|---|---|
| 3D platformer (Godot 4) | 0.26 s | 0.21 s | 76 MB | 26 models, 3 scenes, 4 prefabs, 12 clips |
| Truck Town (Godot 4) | 0.35 s | 0.31 s | 147 MB | 66 models, 4 scenes, 18 lights |
| Truck Town, exported `.pck` | 0.32 s | 0.27 s | 176 MB | 66 models, 4 scenes, 18 lights |
| Kenney Starter Kit 3D Platformer | 0.07 s | 0.03 s | 25 MB | 31 models, 9 prefabs, 4 clips |
| 3D platformer (Godot 3) | 0.09 s | 0.05 s | 38 MB | 24 models, 2 scenes, 4 prefabs, 12 clips |
| Third-person shooter demo (tps-demo) | 6.0 s | 5.9 s | 3.1 GB | 320 models, 221 materials, 81 clips, 2887 colliders |

s&box's content compiler took all 982 materials and models these wrote with no
failure.
