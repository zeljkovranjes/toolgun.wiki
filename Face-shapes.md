# Face shapes

Face shapes copies facial expressions, visemes and blend shapes from a head that
has them onto one that has not, and writes the result as a new s&box model: the
target's mesh with every shape as a morph that `SkinnedModelRenderer.Morphs`
drives, and viseme frames that s&box's lipsync plays. A head with ARKit blend
shapes, VRM expressions or the Citizen's morphs can give its face to a bought
character, a Mixamo body or a low-poly goblin.

```console
$ toolgun face transfer facecap.glb Michelle.glb --to Assets/characters/michelle_face.vmdl
```

Open it from **Tools** in the toolgun window, or **Face shapes** under Tools in
the sidebar. Below, three.js's facecap head (51 ARKit blend shapes) gives its
face to three.js's Michelle, a Mixamo character with sunglasses and none.

## 1. Open the heads

![Opening the heads](images/face-open.gif)

**Open source...** (Ctrl+O) the head with shapes, then **Open target...**
(Ctrl+Shift+O) the head to give them to, or drop both files on the window. The
source can be FBX, glTF/GLB, VRM, DMX, an s&box model, or `citizen` for the
install's Citizen (36 shapes); the target can be FBX, glTF/GLB, VRM, DMX or OBJ,
a head alone or a whole character. The two heads are matched and fitted as soon
as both are open, in about a second; the header says how many shapes and
visemes the model will have and how many of them need a look.

## 2. Check every shape

![Posing both heads](images/face-preview.gif)

Drag a slider and both heads take the shape: the source as it is, the target as
the model will be. Each row has the shape's largest move and its check: points
that shoot out, triangles turned over or stretched more than 6 times, lips
pushed into the teeth or lids into the eyes. Triangles squeezed where the lips
hide them (inside the mouth) are said apart, with an ok mark. **All to rest**
puts every slider back. **Front**, **Side** and **Orbit** turn both heads; the
mouse wheel zooms and **Reset view** frames them again.

**In the preview** lists what lies over the face (sunglasses, a visor, hair over
the eyes) with a box each: untick one to see under it. The model keeps every
part.

How the shapes are carried over:

- **Markers** are found on each head's geometry: the eye corners and lids from
  the eyeballs (or the eye holes), the mouth corners and lips from the mouth
  opening (or the lip crease), the nose tip, brow, chin and ears.
- **The fit:** the source is placed on the target by the markers, bent onto it
  with a thin-plate spline, then fitted to its surface by non-rigid ICP.
- **The transfer:** each source triangle's deformation in each shape is carried
  onto the target triangles under it by one sparse least-squares solve
  (Sumner and Popovic 2004, "Deformation Transfer for Triangle Meshes"). Its
  matrix is the same for every shape, so it is factored once.
- **Eyes** take what the source's shapes do to its eyes. facecap's eyeLook
  shapes move only its lids, not its eyeballs, so on Michelle eyeLookUp opens
  the lids wider and eyeLookDown lowers them, but the irises stay where they are.
  Gaze (the iris and pupil following a target) is not a shape: it needs eye
  bones turning round eyeballs, or, on painted eyes such as the Quaternius
  characters', a texture offset.

  ![facecap's eyeLook shapes on Michelle: the lids move, the irises do not](images/face-look.png)

- **Lids** close the way lids do, not the way the source's skin bends: they turn
  about the line through the eyeball's centre from corner to corner, the upper
  lid down about two thirds of the opening and the lower lid up to meet it, and
  shut they lap over each other so no slit shows. Every lid point keeps clear of
  the eyeball at full weight and at half (a morph moves each point in a straight
  line, so the closed lid stands out just enough for the half-way lid to clear
  the eye). A painted eye with no lids is squashed shut instead.
- **The jaw:** the lower teeth and the tongue follow the jaw the chin describes;
  skin the source does not reach (under the chin, down the neck) stretches with
  it.
- **Lashes, brows and hair** ride the skin under them; lash cards ride their
  lid.

![Blinking at 0, 50 and 100%](images/face-blink.png)

## 3. Move a marker

![Markers](images/face-markers.gif)

When a marker is off (a mouth corner on the cheek, a lid on the brow), select it
and drag it where it belongs on either head: the heads are fitted again at once.
Esc deselects. From the command line, `--save-markers FILE` writes the markers
used and `--markers FILE` reads them back after an edit.

## 4. Write the model

![Writing the model](images/face-write.gif)

**Write model** (Ctrl+Enter) writes the new model beside the target, or where
**Choose...** under Output says: a `.vmdl`, a DMX with the mesh and every shape
as a morph, the materials and their textures. It never overwrites a file.

The model has viseme frames (`viseme_sil`, `viseme_PP` ... `viseme_U`) for
`SkinnedModelRenderer` lipsync (s&box does not play them yet; see the limits). They come from the source's
own visemes when it has them (the Citizen), or are made from its mouth shapes
(ARKit's jawOpen, mouthFunnel, mouthPucker, mouthSmile and the rest; VRM's aa,
ih, ou, ee and oh).

Every source shape becomes a morph of the same name, so code and animations
that drive the source drive the target. A shape that moves only what the target
does not have (the Citizen's eyelid bulges, which move its separate lid meshes,
on a goblin with painted eyes) is written as a morph that moves nothing, so the
model still has every control.

## In s&box

Each target below was written by `toolgun face transfer`, compiled by s&box and
played in the editor, each shape set with `SkinnedModelRenderer.Morphs` at 1,
from the front and three-quarters.

![facecap's shapes on Michelle in s&box: noseSneer, jawOpen, jawForward, jawLeft](images/face-sbox-michelle.png)

![The Citizen's shapes on the Quaternius goblin in s&box](images/face-sbox-goblin.png)

![A VRM's expressions on three.js's facecap head in s&box: rest, aa, angry, blink](images/face-sbox-realistic.png)

## Sources

| Source | Shapes | Visemes |
|---|---|---|
| ARKit heads (facecap, Live Link Face, iPhone captures) | the 52 ARKit blend shapes, by name | made from the mouth shapes |
| VRM 0 and 1 | the expressions (aa, ih, ou, ee, oh, blink, happy ...) through their morph binds | made from aa, ih, ou, ee and oh |
| The Citizen (`citizen`) | its 36 morphs | its own 15 viseme frames |
| Any FBX, glTF or DMX with blend shapes | each blend shape, by its name | from shapes named like ARKit's or VRM's |

## Limits

- **Faces made of overlays** cannot be a source. Some anime heads (Unity-chan,
  many MMD models) change expression by moving small eye, brow and mouth meshes
  laid over the face, not the face's skin. Face shapes copies how a face's skin
  moves, so it refuses them and says which parts the shapes move.

  ![Unity-chan refused](images/face-overlay.png)

- **Closed mouths** open only the chin. A low-poly head whose mouth is painted on
  closed skin (the Quaternius goblin) has no mouth hole to open: openjaw drops
  its chin, and its tusks follow the jaw, but the lips stay together.

  ![The goblin's jaw](images/face-goblin.png)

- **Painted eyes** have no lids to close: a blink squashes them shut, which
  reads well on flat cartoon eyes.
- **Very different proportions** carry the source's motion, not its size: a
  short cartoon jaw opens less far than a long human one, as it should, but a
  head much wider or flatter than the source may need a marker moved.
- The checks look from the front: triangles squeezed behind the lips are taken
  as out of sight.
- **Lipsync does not play yet.** The model's viseme frames are written, but
  s&box reads no viseme table from them: `Model.Morphs.GetVisemeMorph` gives 0
  for every viseme on a written model, where the Citizen's give its weights.
  Drive the mouth shapes with `Morphs` until this is fixed.
- On a low-poly head (Michelle) the closed lid keeps a shallow crease where the
  lids meet, and its thin edge triangles stretch, which the shape's check says.

## Command line

```console
$ toolgun face shapes HEAD
$ toolgun face transfer SOURCE TARGET --to NEW.vmdl [--markers FILE] [--save-markers FILE]
      [--source-front AXIS] [--target-front AXIS] [--only NAME,...] [--part NAME=KIND,...]
      [--dry-run] [--timing] [--engine DIR]
```

`face shapes` lists a head's shapes and what they are named as. `face transfer`
prints the markers on both heads, every shape with its largest move and its
check, and the viseme frames, then the files it wrote.

| Option | What it does |
|---|---|
| `--to NEW.vmdl` | The new model (a DMX, materials and textures go beside it) |
| `--markers FILE` | Markers placed by hand, as `--save-markers` writes them |
| `--save-markers FILE` | Write the markers used, to check or edit |
| `--source-front`, `--target-front` | Which way a face looks when the guess is wrong: `+z`, `-z`, `+x`, `-x`, `+y`, `-y` |
| `--only NAME,...` | Only these shapes |
| `--part NAME=KIND,...` | What a mesh or material is: `skin`, `eye-l`, `eye-r`, `teeth-upper`, `teeth-lower`, `tongue`, `attached`, `other` |
| `--dry-run` | Fit and check, write nothing |
| `--timing` | How long each step took |

A pair takes 3 to 6 seconds: reading both heads, the fit (most of it), one
factorization and a back-substitution per shape.
