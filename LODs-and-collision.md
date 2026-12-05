# LODs and collision

LODs and collision gives any model what it needs to be cheap far away and solid
up close: levels of detail that s&box switches between by distance, and convex
collision shapes it can stand on, push and shoot. A prop from an asset pack, a
car, a building piece or a million-triangle scan gets both in well under a
second.

```console
$ toolgun lod WoodenChair_01_1k.gltf --to ~/MyGame/Assets/models/chair/chair.vmdl
```

Open it from **Tools** in the toolgun window, or **LODs and collision** under
Tools in the sidebar. Below, the Wooden Chair from Poly Haven gets its levels and
collision.

## 1. Open a model

![Opening a model](images/lod-open.gif)

**Open model...** (Ctrl+O), or drop a file on the window:

- an s&box model (`.vmdl`), a stock prop or one of your own;
- an **FBX**, **glTF/GLB**, **OBJ** or **DMX** mesh, static or skinned.

The levels and the collision are made as soon as the model is read, and made
again whenever a setting changes. The header sums them up: how many levels, from
how many triangles to how many, the collision shapes, and how long it took.

## 2. Look at the levels

![Looking at the levels](images/lod-levels.gif)

The table under **Levels of detail** lists each level: its triangles, how far its
surface moved from the model's at most (**Error**), and how far away s&box
switches to it (**Switches at**).

- Click a level under the preview, or its row in the table, to see it. The
  caption over the preview says what it is.
- **Distance** moves the camera away: the level s&box draws from that far shows,
  for a screen 1920 pixels wide at s&box's 60 degree field of view.
- **Front**, **Side** and **Orbit** turn the view; it opens at three quarters
  from above. Drag to orbit, scroll to zoom, **Reset view** puts it back.

Each level is a coarser copy of the one before it. Its vertices are the model's
own, with their UVs, normals, colours and skin weights, so textures stay where
they were. UV seams, hard edges, material borders and open borders are kept:
no hole opens and no texture tears.

A skinned model keeps its bones and weights at every level, so it animates as
before. A level that would save less than a tenth of the triangles of the one
before it is left out, and a note says so (a low-poly model such as the Kenney
gate below gets no levels at all).

## 3. Look at the collision

![Looking at the collision](images/lod-collision.gif)

**Collision** draws the shapes over the textured model: each one outlined in its
own colour, with a light tint, and its edges behind the model dimmed. The list
at the bottom of the panel has each shape with its vertex count (or size) and its
surface. Click a shape there to show it alone.

The collision is one of:

| Mode | What it makes |
|---|---|
| **Hulls** | Convex hulls hugging the model's concave parts: an arch keeps its opening, a chair the room under its seat, a car its wheel arches |
| **One hull** | One convex hull around the whole model |
| **Box**, **Sphere**, **Capsule** | One shape fitted around the model |
| **None** | Nothing is written: the model keeps its own collision |

In **Hulls** mode, a model that fills its convex hull to within 10% (a barrel, a
crate, a cardboard box) gets that one hull, or a box when a box fits as tightly:
more shapes would cost the physics engine without making it any more solid. A
skinned model gets **None** by default: its collision is its ragdoll, which
[Ragdoll and hitboxes](Ragdoll-and-hitboxes) makes.

Each shape gets a **surface** (the sounds and impacts s&box plays on it) guessed
from the names of the materials it covers: `wood`, `metal`, `concrete`, `glass`,
`plastic`, `rubber`, `fabric`, `grass`, `dirt` and the rest of the surfaces s&box
ships, `default` when no name suggests one.

## 4. Adjust

![Adjusting the levels and the collision](images/lod-adjust.gif)

| To | Window | Command line |
|---|---|---|
| Change how many levels, and how many triangles each keeps | **Levels**: percents of the model's triangles, largest first (`50, 25, 12`) | `--levels 0.5,0.25,0.12` |
| Let levels simplify further, or less | **Error limit**: how far a level's surface may move, in percent of the model's size (`2`); a level stops short of its share rather than go further. `0` for no limit | `--max-error 2` |
| Switch levels in sooner or later | **Pixel error**: how many pixels a level's error may cover where it switches in (`1`); `2` switches each level in at half the distance | `--pixel-error 1` |
| Set the switch points by hand | | `--thresholds T,...` (ModelDoc's `switch_threshold`, one per level) |
| Make collision only | Untick **Make levels of detail** | `--no-lods` |
| Choose the collision | **Collision**: Hulls, One hull, Box, Sphere, Capsule or None | `--collision hulls` |
| Use fewer or more hulls | **Hulls**: at most this many (`16`) | `--hulls 16` |
| Make hulls simpler or rounder | **Vertices per hull** (`32`) | `--hull-vertices 32` |
| Set one surface for every shape | **Surface** (`metal`, `wood`, ...); empty to guess | `--surface metal` |

**Defaults** puts the levels back. Every change makes the levels and the
collision again at once, and the command line under the title follows it.

## 5. Write

![Writing the levels and collision](images/lod-write.gif)

**Write LODs and collision** (Ctrl+Enter) writes them. Under **Output**:

- an s&box `.vmdl` is changed **Into the model**: its levels are written as DMX
  files in a folder beside it, and its `RenderMeshList`, `LODGroupList` and
  `PhysicsShapeList` are replaced as ModelDoc writes them. The model is backed up
  first and nothing else in it changes. **New model** instead writes a new
  `.vmdl` that pulls the model in as a prefab and adds the levels and collision;
- an FBX, glTF/GLB, OBJ or DMX becomes a **new model**: a `.vmdl` with the mesh,
  its materials and textures (as `.vmat` files), its clips, its levels and its
  collision.

The report lists every file written, with **Show in file manager** and **Copy
path**.

## 6. In s&box

Here are models written by the tool, opened in the s&box editor and played.

![Each level in s&box](images/lod-sbox-levels.png)

Each level looks in s&box as it does in the preview: the Wooden Chair, the
Kenney police car and ambulance, and the X Bot, every level drawn from the same
camera with its triangle count. s&box picks the level by the size the model
takes on screen. Moved away from the camera, each of 14 models switched levels
at the distances its thresholds give.

![The collision in s&box](images/lod-sbox-collision.png)

The collision as s&box compiles it, each hull outlined: it follows the chair's
legs and back, the car's body and wheels, the truck's bin and cab and the siege
tower's frame. Models from FBX, glTF/GLB and OBJ files alike come out at the
right size and the right way up, textured as in the preview.

![Boxes and balls dropped on the models](images/lod-sbox-drop.gif)

Boxes and balls dropped on the models rest on top of them or roll off onto the
floor; none sinks in.

![A character walking into a gate and a siege tower](images/lod-sbox-walk.gif)

A character walking into the Kenney gate stops at its shut door, and one walking
into the siege tower stops at its frame.

![The X Bot running at each level](images/lod-sbox-xbot.gif)

A skinned model keeps its bones and weights at every level, so the X Bot runs
the same at each one.

## How it works

- **Levels**: quadric edge collapse (Garland and Heckbert), on the quadrics the
  [Rigger](Rigger) simplifies with. Each collapse moves a vertex onto a neighbour
  that exists, as meshoptimizer does, so a level never invents a vertex. The
  cheapest collapses go first, in passes; one that would turn a face over is
  skipped.
- **Switch distances**: each level is written with its `switch_threshold`, picked
  so that its error covers one pixel where it switches in. s&box then switches by
  the size the model takes on the screen it draws, at any resolution and field of
  view.
- **Hulls**: a port of V-HACD 4 (Khaled Mamou and John Ratcliff). The model is
  voxelized, split across its longest side until each piece's hull holds it within
  1% of its volume, and the hulls merged back, cheapest first, down to the count
  asked for. Each hull is then drawn onto the mesh and kept to the vertex count.

## Command line

**Copy** copies the command the window shows.

```console
$ toolgun lod WoodenChair_01_1k.gltf --to ~/MyGame/Assets/models/chair/chair.vmdl
model      WoodenChair_01_1k.gltf
mesh       19992 triangles, 13327 vertices, 2.46 m

  level  share  triangles  vertices  error    threshold  switches at
  LOD0   100%   19992      13327              0          0 m
  LOD1   50%    9995       7315      0.94 mm  1.9        1.6 m
  LOD2   25%    4998       4214      2.45 mm  4.8        4.1 m
  LOD3   12%    2398       2587      5.98 mm  11.8       10.0 m

  shape    size         surface  from material
  hull 1   18 vertices  wood     WoodenChair_01
  hull 2   19 vertices  wood     WoodenChair_01
  ...
  hull 16  21 vertices  wood     WoodenChair_01

Wrote:
  /home/me/MyGame/Assets/models/chair/chair/materials/woodenchair_01_diff_1k.jpg
  /home/me/MyGame/Assets/models/chair/chair/materials/woodenchair_01.vmat
  /home/me/MyGame/Assets/models/chair/chair/chair.dmx
  /home/me/MyGame/Assets/models/chair/chair.vmdl
  /home/me/MyGame/Assets/models/chair/chair/chair_lod1.dmx
  /home/me/MyGame/Assets/models/chair/chair/chair_lod2.dmx
  /home/me/MyGame/Assets/models/chair/chair/chair_lod3.dmx
```

| | |
|---|---|
| `--to NEW.vmdl` | Write a new model (needed for a mesh file) |
| `--levels R,...` | Each level's share of the triangles, largest first (`0.5,0.25,0.12`; at most 7) |
| `--max-error PERCENT` | How far a level's surface may move, in percent of the model's size (`2`; `0` for no limit) |
| `--pixel-error PX` | How many pixels a level's error covers where it switches in (`1`) |
| `--thresholds T,...` | Each level's `switch_threshold` by hand |
| `--no-lods` | Collision only |
| `--collision MODE` | `hulls`, `hull`, `box`, `sphere`, `capsule` or `none` |
| `--hulls N` | At most this many hulls (`16`) |
| `--hull-vertices N` | At most this many vertices per hull (`32`) |
| `--resolution VOXELS` | Voxels in the model's bounds for the hulls (`400000`) |
| `--surface NAME` | One surface for every shape |
| `--dry-run` | Make and print, write nothing |
| `--no-backup` | No backup of a `.vmdl` changed in place |
| `--json` | The result as JSON |
| `--timing` | How long each step took |
| `--engine DIR` | The s&box install to read stock models and materials from |
