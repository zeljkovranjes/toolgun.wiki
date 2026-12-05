# Material converter

The Material converter turns the materials of a pack you bought or downloaded into
s&box materials: glTF, FBX and OBJ models, Unity `.mat` files, Unreal material
exports and plain folders of textures named like sets (`rock_albedo`,
`rock_normal`). It works out which texture is which, splits packed maps into the
channels s&box reads, turns each normal map the way s&box expects, and writes
`.vmat` files with their textures, or terrain materials and decals. A whole pack
takes seconds.

```console
$ toolgun material convert ~/Downloads/polyhaven --to ~/MyGame
```

Open it from **Tools** in the toolgun window, or **Material converter** under
Tools in the sidebar. Below, the Khronos ToyCar and a folder of Poly Haven
texture sets are converted.

## 1. Add sources

![Adding sources](images/material-open.gif)

**Add folder...** (Ctrl+Shift+O), **Add files...** (Ctrl+O), or drop them on the
window. Any mix works:

- a pack's folder: every model, material file and texture set in it, subfolders
  included;
- models: **glTF/GLB**, **FBX**, **OBJ** (with its `.mtl`);
- material files: Unity `.mat`, Unreal material JSON and `.mat`;
- a folder of textures named like sets: each set becomes a material.

Every material lands in one list: what it becomes in s&box, the maps it has
(C colour, N normal, R roughness, M metalness, O occlusion, H height, E emission,
A opacity, S specular) and its normal map's convention. Notes say what was left
out (a glTF clearcoat has no s&box equivalent) and which links led nowhere.

### Dead links

Models often point at textures on their author's machine
(`C:/Users/me/Desktop/gun/Material.001_Base_color.png`). The converter looks
for the same file names next to the model and in the pack, then for a texture
set named like the material or the model, nearest first. Unity models take the
project's `.mat` of the same name, as Unity does.

## 2. Check a material

![Checking a material](images/material-check.gif)

Select a material to see it on a lit ball, the way s&box will light it. Drag on
the ball to move the light. Below it:

- which file feeds each map, with the channel when a map is packed (glTF's
  metal-rough texture gives roughness from green and metalness from blue; ORM,
  mask maps and Unity's metallic-smoothness are split the same way);
- the normal map: what the source says, what the map measures, and whether its
  green channel is flipped for s&box.

### Normal maps

s&box reads normal maps green-up (OpenGL). Many packs ship DirectX maps
(green-down), and some say one thing and hold the other. **Auto** measures each
map from its pixels (which way its bumps light up) and overrules the source only
when the measurement is sure; otherwise it follows what the source says (a glTF is
OpenGL, a `_DirectX` or `_dx` file name is DirectX). The Khronos ToyCar is such a
case: glTF says its maps are green-up, but its normal map measures green-down, so
it is flipped (see [In s&box](#5-in-sbox)).

## 3. Options

![Options](images/material-options.gif)

**Every material** sets the batch; **This material** overrides it for the
selected one (**Use the batch's** undoes that).

| Option | What it does | Command line |
|---|---|---|
| Becomes | **Auto** writes decals, glass and unlit where the source asks for them, complex otherwise; **Complex**, **Simple**, **Glass** and **Unlit** pick the shader; **Terrain** writes a Terrain Material (`.tmat`); **Decal** a decal (`.decal`) | `--target auto\|complex\|simple\|glass\|unlit\|terrain\|decal` |
| Texture size | The longest side of each texture; smaller ones are never enlarged | `--size original\|4k\|2k\|1k\|512` |
| Normal maps | **Auto** measures; **OpenGL** and **DirectX** say what the maps are; **Keep** writes them as they are; **Flip** flips every one | `--normal auto\|opengl\|directx\|keep\|flip` |
| Image files | PNG or TGA | `--format png\|tga` |
| Ignore alpha | Nothing cut out or see-through | `--no-alpha` |
| Write every texture again | Also textures that have not changed since the last run | `--reencode` |
| Also a .vmdl per model | Each model gets an s&box model with its materials remapped to the converted ones | `--models` |
| This material | Target, size, normal map and alpha (**Source**, **Opaque**, **Mask**, **Translucent**, **Additive**) for one material | `--set NAME:target=glass,size=1k,normal=keep,blend=mask` |

The shaders: **Complex** (`shaders/complex.shader`) takes every map; **Simple**
(`shaders/simple.shader`) colour, normal, roughness, metalness, occlusion and
alpha; **Glass** and **Unlit** their own. Terrain materials and decals
take the maps their s&box shaders have, height included; a decal keeps its
opacity in the colour texture's alpha.

## 4. Convert

![Converting](images/material-convert.gif)

**Write to**: an s&box project (the materials go to `Assets/materials/<pack>`),
or a folder inside its Assets (written as it is). Each material keeps its pack's
subfolders. **Convert** (Ctrl+Enter) writes them; the banner says what was
written and where. s&box compiles the files the next time it sees the folder.

Textures that did not change since the last run are not written again, so
converting a pack a second time is quick. Textures s&box can take as they are
(a plain colour or normal map at its size) are copied.

With **Also a .vmdl per model**, each model gets a `.vmdl` beside a copy of its
mesh, its materials remapped to the converted ones. s&box imports FBX, OBJ and
DMX but not glTF, so a glTF or GLB model is written as a DMX (in inches, as
s&box expects).

## 5. In s&box

Converted models beside Blender's renders of the same files, compiled and drawn
in the s&box editor:

![Blender beside s&box](images/material-sbox-models.png)

Metal shows its colour only in what it reflects, so in a scene with no sky and
no envmap probe it is black, s&box's own metal materials as much as converted
ones. Give the scene a **Sky Box 2D** or an **Envmap Probe** and the WaterBottle
turns green and the helmet's chrome shines, as in Blender:

![Metal with and without a sky](images/material-sbox-metal.png)

The ToyCar's normal map, flipped by **Auto** and kept as glTF says it is:

![The ToyCar's normal map flipped and kept](images/material-sbox-toycar.png)

Terrain materials and decals made from Poly Haven texture sets:

![Terrain and decals](images/material-sbox-terrain.png)

A terrain material repeats its textures every 2 m (divided by the source's own
tiling) and has **No Tiling** on, as s&box's own terrain materials do: s&box
turns and moves each 2 m repeat at random. With it off, the same 2 m of ground
repeats exactly and reads as a lattice from afar (top row, middle and right).

Two things in a scan show the turned repeats as a grid of squares (top row,
left), and the converter evens both out:

- **The normal map leans.** Poly Haven's rock_04 normal map leans about 16
  degrees one way on average and forrest_sand_01 about 8; gravel_floor and
  s&box's own dirt hardly lean. s&box turns each repeat's normals with it, so
  the lean faces a different way in every 2 m square and each one is lit
  differently. With a flat normal map the squares were gone. The converter
  takes the lean out, with any slope wider than about an eighth of the
  texture; the bumps stay.
- **Broad light and dark patches and slopes** meet at the repeats' edges as
  visible seams. The colour map's patches and the normal map's slopes wider
  than about an eighth of the texture are evened out; the detail inside them
  stays.

The height map drives s&box's height blend between materials.

## Command line

**Copy** copies the command the window shows.

```console
$ cd /tmp/demo/Downloads
$ toolgun material convert ToyCar.glb polyhaven --to /tmp/demo/MyGame/Assets/converted --models --timing
Material       Becomes  Textures  File
ToyCar         complex  6         converted/downloads/toycar.vmat
Fabric         complex  3         converted/downloads/fabric.vmat
Glass          glass    0         converted/downloads/glass.vmat
brick_wall_07  complex  5         converted/downloads/polyhaven/brick_wall_07.vmat
rock_04        complex  5         converted/downloads/polyhaven/rock_04.vmat

Normal map                   Source says  Measured        Written
ToyCar.glb#gltf_image_0.png  OpenGL       DirectX (0.90)  green flipped
ToyCar.glb#gltf_image_4.png  OpenGL       DirectX (0.06)  kept
brick_wall_07_nor_gl_2k.png  OpenGL       -               copied
rock_04_nor_gl_2k.png        OpenGL       -               copied
note: ToyCar: clearcoat has no s&box equivalent and is left out
note: Glass: KHR_materials_transmission: glass

Wrote 5 materials and 19 textures (4 copied as they were, 15 converted) to /tmp/demo/MyGame/Assets/converted.
Wrote 1 models with their materials remapped:
  /tmp/demo/MyGame/Assets/converted/models/toycar.vmdl
scan 0.004 s, convert 0.408 s (49.8 megapixels written), 5 materials, 1 models
```

| | |
|---|---|
| `toolgun material scan SOURCE...` | List every material, its maps and its target, without writing (`--json` for JSON) |
| `toolgun material convert SOURCE... --to DIR` | Convert, with the options above |
| `toolgun material normals IMAGE...` | Measure which way each normal map's green points |
| `--threads N` | Textures converted at once (1 to 64) |
| `--dry-run` | Read and plan, write nothing |
| `--timing` | How long the scan and the conversion took |

How long it takes, on 8 cores:

| Pack | Materials | Textures written | Time |
|---|---|---|---|
| Khronos glTF samples (30 models) | 183 | 357 (943 megapixels) | 6.3 s |
| Poly Haven textures | 43 | 203 (841 megapixels) | 3.7 s |
| Kenney (2,025 models) | 3,699 | 23 | 1.5 s |
| Unity Standard Assets | 159 | 95 (223 megapixels) | 3.4 s |
