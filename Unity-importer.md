# Unity importer

The Unity importer brings Unity content into an s&box project: a
`.unitypackage`, a Unity project (or a folder in its Assets), or a built game
(its `_Data` folder, asset bundles or an Android APK). Models become s&box
models with their materials, textures, skinning, LODs and collision; prefabs
and scenes become s&box prefabs and scenes with their transforms, renderers,
lights, cameras, colliders and rigidbodies; terrains become s&box terrains with
their painted layers; a scene's sky, ambient light and fog come along; humanoid
clips are retargeted onto the humanoid models they play on. A whole pack takes
seconds.

```console
$ toolgun import unity ~/Downloads/StandardAssets.unitypackage --to ~/MyGame
```

Open it from **Tools** in the toolgun window, or **Unity importer** under Tools
in the sidebar. Below, Unity's Standard Assets and an emote mod's bundles are
imported.

## 1. Open a source

![Opening a source](images/unity-open.gif)

**Open package...** for a `.unitypackage` (split parts `.001`, `.002` are
joined), **Open folder...** for a Unity project, a folder in its Assets or a
built game, or drop it on the window. A built game is unpacked with
[AssetRipper](https://github.com/AssetRipper/AssetRipper) first, downloaded on
first use.

The summary at the top counts what the source holds: models, prefabs, scenes,
materials, textures, animations, audio and the rest.

## 2. Choose what to import

![Browsing and choosing](images/unity-browse.gif)

- **Folders** on the left: click one to list what is in it and under it.
- **Search** names and paths, tick the kinds to list, and sort by name, type,
  triangles, size or path.
- Tick what to import: Ctrl+click or Space chooses a row, Shift+click a range,
  **Select all shown** everything listed. Grey rows (audio, scripts) are listed
  but not imported.
- The row you click shows on the right: a model turning, a material as a lit
  ball with its textures, tiling and glow, its type, size, path and id. A value
  too long for the panel is shortened; hover it for all of it.

![Survival Shooter's materials in the window](images/unity-materials.png)

A prefab brings what it needs: its models, their materials and the clips its
Animator plays. A scene brings its prefabs and models.

## 3. Import

![Importing](images/unity-import.gif)

**Import into** an s&box project, or a folder in its Assets (**Choose...**
picks one). Everything goes under `Assets/unity/<source>/`, mirroring the
source's folders. **Import** (Ctrl+Enter) writes it; the command line above
does the same.

When it is done, the banner says what was written and where. **Open report**
opens `unity_import_report.txt`: the components with no s&box counterpart
(scripts, audio sources, wheel colliders, particle systems) and notes on what
was left out.

What becomes what:

| Unity | s&box |
|---|---|
| Model (FBX, a mesh asset) | `.vmdl` with its DMX, in s&box's axes and inches, materials converted by the [Material converter](Material-converter)'s rules, skinning, LOD groups, collision |
| Prefab | `.prefab` with transforms, Model and Skinned Model Renderers, lights, cameras, box, sphere, capsule and mesh colliders, rigidbodies |
| Scene | `.scene`, the same components |
| Material | `.vmat` (Standard, URP Lit and HDRP Lit) with its colour, normal, metal, roughness, occlusion and emission maps, tiling and offset; emission as bright as Unity draws it in the project's colour space |
| Terrain | `.terrain` (heights and painted layers) and a `.tmat` per Terrain Layer, on a Terrain in the scene |
| Scene's sky, ambient light and fog | an Environment object: s&box's sky tinted as the skybox, an Ambient Light and fog |
| Clip on a model | a sequence of the model, cut as the model's import settings cut it |
| Humanoid clip | retargeted through both avatars onto each humanoid model that plays it |
| Humanoid avatar | a [Retargeter](Retargeter) preset (`unity_<model>`) |

## 4. Built games and humanoid clips

![A built game](images/unity-game.gif)

A built game opens like a project. Humanoid clips (Mecanim muscle clips) go
onto the humanoid prefabs chosen with them: Unity plays any humanoid clip on
any humanoid, so the importer does too, retargeting each one through both
avatars' T-poses. A whole source (`--all`) leaves each clip to the Animators
that play it. Choosing more than 256 clip and prefab pairs does the same, and
the window says so before you import.

## 5. In s&box

The Survival Shooter sample (Unity 2021, URP) imported whole: every model
keeps its colour, normal, metal and occlusion maps, and the glow-in-the-dark
stars on the wallpaper keep their emission. The room is as dark and blue as in
Unity, lit by the scene's own lights:

![The Survival Shooter scene in s&box](images/unity-sbox-survivalshooter.png)

![Close up: the floor's wood grain and the toys](images/unity-sbox-survivalshooter-close.png)

A Unity terrain ([CustomTerrainShader](https://github.com/Gnarly-Games/CustomTerrainShader),
80 m square with five Terrain Layers): Unity on the left (its README's
screenshot; the red is that project's own "danger zone" shader effect, which
is not part of the terrain), s&box on the right from the same side. The
heights, the painted layers and their orientation match:

![The terrain in Unity and s&box](images/unity-sbox-terrain.png)

The third-person sample scene, Unity on the left, s&box on the right, seen
through its own main camera and lit by its own two directional lights. The
floor's glowing grid comes over, and the sky is s&box's, tinted as Unity's
procedural skybox:

![The CharacterThirdPerson scene in Unity and s&box](images/unity-sbox-scene.png)

Ethan and the Car are white and grey in Unity too: the Standard Assets pack
ships only their normal and occlusion maps, not their colour maps, so there is
no colour to bring over.

The Car prefab, its body, wheels, suspension and mudguards placed as in Unity:

![The Car prefab in s&box](images/unity-sbox-car.png)

Ethan playing his Walk, MidAir and CrouchIdle clips in s&box (left of each
pair) beside the same clip in Blender (right), every frame checked:

![Ethan's clips in s&box and Blender](images/unity-sbox-ethan.png)

The emote mod's Floss and Dab on its scavenger, in s&box and Blender:

![Emotes in s&box and Blender](images/unity-sbox-emotes.png)

### What is approximated

- **Sky:** every skybox becomes s&box's own sky, tinted. For Unity's
  procedural skybox the tint comes from its sky tint, exposure and atmosphere
  thickness, as that skybox scatters them; a cubemap or six-sided skybox gives
  its tint and exposure.
- **Terrain:** s&box blends the two strongest layers at each point, Unity all
  of them; trees, grass and details are left out.
- **Custom shaders** (Shader Graph and hand-written) become s&box's standard
  material with the textures they name.

## Command line

```console
$ toolgun import unity SOURCE                       # list what it holds
$ toolgun import unity SOURCE --kind prefab --search Car
$ toolgun import unity SOURCE --to PROJECT --only ID,ID
$ toolgun import unity SOURCE --to PROJECT --all
```

| | |
|---|---|
| `toolgun import unity SOURCE` | List the assets: type, name, size and path (`--tris` for triangles, `--json` for JSON) |
| `--to PROJECT\|DIR` | Import into a project or a folder in its Assets |
| `--kind KINDS` | model, prefab, scene, material, texture, animation, audio, other (comma separated) |
| `--search TEXT`, `--folder PATH` | Only names or paths with TEXT, only under PATH |
| `--sort name\|type\|tris\|size\|path` | List order |
| `--only ID,...` | Import these asset ids; without it, what the filter shows |
| `--all` | Import every model, prefab, scene and material |
| `--size original\|4k\|2k\|1k\|512`, `--normal auto\|opengl\|directx\|keep\|flip` | Texture size and normal maps, as in the [Material converter](Material-converter) |
| `--no-presets` | No Retargeter presets from humanoid avatars |
| `--threads N`, `--dry-run`, `--timing` | Models written at once; plan only; how long each stage took |

## Speed

Whole sources with `--all` on 8 cores (a VM with other jobs running).
Cold: nothing cached; warm: run again.

| Source | Cold | Warm | Peak memory |
|---|---|---|---|
| Unity Standard Assets, `.unitypackage` | 4.8 s | 4.8 s | 2.4 GB |
| Unity Standard Assets, project | 4.0 s | 4.0 s | 2.0 GB |
| unity-chan! Candy Rock Star | 6.2 s | 6.1 s | 2.1 GB |
| Ballance2, built game | 5.3 s | 5.3 s | 0.8 GB |
| Daggerfall Unity (6 models) | 1.7 s | 1.6 s | 0.4 GB |
| DoggyMan3D, built game | 41.4 s | 37.3 s | 4.7 GB |
| Ballance, Android APK | 6.5 s | 6.6 s | 0.5 GB |
| Lethal Company emote bundles | 16.9 s | 3.2 s | 3.0 GB |

Built games spend most of their time in AssetRipper (DoggyMan3D: 31 s of
its 41 s).
