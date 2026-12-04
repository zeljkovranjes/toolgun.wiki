# Ragdoll and hitboxes

Ragdoll and hitboxes gives any rigged character what it needs to fall over and
take damage in s&box: physics bodies on its bones, joints between them with
limits, and hitboxes tagged the way the s&box Human's are. Everything is fitted to
the character's own skin, from its skin weights, in a few milliseconds.

```console
$ toolgun ragdoll Soldier.glb --to ~/MyGame/Assets/models/soldier/soldier.vmdl
```

Open it from **Tools** in the toolgun window, or **Ragdoll and hitboxes** under
Tools in the sidebar. Below, the Soldier from the three.js examples gets its
ragdoll.

## 1. Open a model

![Opening a model](images/ragdoll-open.gif)

**Open model...** (Ctrl+O), or drop a file on the window:

- an s&box model (`.vmdl`), the [Rigger](Rigger)'s included;
- an **FBX**, **glTF/GLB** or **DMX** with a skinned mesh.

The fit is made as soon as the model is read. The header sums it up: bodies,
joints, hitboxes, the total mass, how much of the skin lies inside a shape, and
whether the model was taken as a humanoid. Notes under the model say what the fit
did (props left out, the mass kept to a person's, overlaps).

## 2. Check the fit

![Checking the fit](images/ragdoll-check.gif)

- **Front**, **Side** and **Orbit** turn the view. Drag to orbit, scroll to zoom,
  **Reset view** puts it back.
- **Mesh**, **Shapes**, **Joints** and **Hitboxes** show or hide each. Shapes have
  a colour per body; a joint is a cone (blue) or a hinge (yellow).
- **Test pose** bends every joint towards its limits, one way or the other, so
  you see how far each body can turn. **Rest** puts it back. It changes nothing
  that is written.

### What it fits

A **humanoid** (found by the same mapping the [Retargeter](Retargeter) uses) gets
the s&box Human's 16 bodies by role: pelvis, spine, chest, head, upper arms,
forearms, hands, thighs, calves and feet. Each is a capsule on its bone, fitted
to the vertices that bone carries most: along the limb, wide enough to take in
70% of them. Its joints take the Human's limits, read from your install:

| Joint | Kind | Limits |
|---|---|---|
| Spine, chest, neck | Cone | 20 to 35 degrees, a little twist |
| Shoulders | Cone | 60 degrees, twist 19 |
| Elbows | Hinge | 140 degrees, folding to the front |
| Wrists | Cone | 60 degrees, twist 40 |
| Hips | Cone | 75 degrees, twist 30 |
| Knees | Hinge | 130 degrees, folding to the back |
| Ankles | Cone | 30 degrees, twist 18 |

Its hitboxes sit on every bone the Human has one (pelvis, each spine bone, neck,
head, clavicles, arms, hands, legs, feet) with the Human's tags: `head`, `chest`,
`stomach`, `arm left upper`, `leg right lower`, and so on. Damage code written for
the Human works on it unchanged.

A **weapon or shield** held by a hand (a mesh that hangs whole from a slot bone
below a hand or foot) is a prop: it is left out of the shapes, the masses and the
hitboxes.

Any other rig (a horse, a dog, a creature) gets **chains**: a body on each bone
that carries enough skin, joined parent to child with cones.

## 3. Fit options

| Option | What it does | Command line |
|---|---|---|
| Bodies | **Auto** takes a humanoid when the mapping finds an upright one, chains otherwise; **Humanoid** and **Chains** force one | `--mode auto\|humanoid\|chain` |
| Joint limits from | The Human's limits, or the Citizen's | `--reference human\|citizen` |
| Density | Kilograms per cubic metre: 900 is s&box's `flesh`, what the Human's bodies weigh by | `--density 900` |
| Total mass | Kilograms for the whole body, shared out by volume | `--mass 80` |
| Skin taken in | How much of each bone's skin its shape's radius takes in, in percent | `--percentile 0.7` |
| Capsules only | No boxes: hands and feet stay capsules too | `--capsules` |
| Hitboxes | Off: bodies and joints only | `--no-hitboxes` |

**Defaults** puts them back.

### Masses

Each body weighs the room its shape fills times the density; room two shapes
share is counted once. At the default density a humanoid then weighs what a
person of its height does: 70 kg at 1.75 m, scaled by the cube of the height,
from 0.75 to 1.2 times that (53 to 84 kg at 1.75 m). Armour, gear, hair and loose
clothes take room but weigh far less than flesh; without this the three.js Soldier
would weigh 159 kg. A model that is not a person's size keeps its proportions:
the UE5 Manny below is 2.61 m tall in its file and weighs 238 kg (71 kg at
1.75 m). Units come from the file; one that would be under 0.1 m or over 4 m
across is read in the power of ten that brings it within (the Horse below is
9.24 m long in its glTF metres, so it is read in decimetres: 0.92 m long, 0.69 m
tall), and a note says so.

### Changing the mass

| To | Window | Command line |
|---|---|---|
| Set the whole body's weight, shared out by volume | **Total mass** (kg) under Fit options | `--mass 80` |
| Make every body lighter or heavier for its size | **Density** (kg per cubic metre) under Fit options | `--density 600` |
| Set one body's weight | **Mass** (kg) under the selected body, in **Bodies** | `--edit BONE:mass=6` |

A total mass, or a density other than 900, replaces the person's weight above.
A body's own mass wins over both, and the total then counts it (with `--mass 80`
and one body set heavier, the whole weighs more than 80 kg). Leave **Total mass**
empty and **Density** at 900 for the default.

## 4. Change a body

![Changing a body](images/ragdoll-edit.gif)

**Bodies** lists every body with its shape and mass; select one there or click it
in the preview.

- **Radius** and **Length** scale its shape (0.5 to 1.5 times here; any scale with `--edit`);
- **Swing** and **Twist** set a cone's limits, **Bends to** a hinge's;
- **Mass** sets its weight in kilograms (empty: by its volume).

**Reset this body** undoes its changes. The command line gets an `--edit` for each
body you change.

## 5. Write

![Writing the ragdoll](images/ragdoll-write.gif)

**Write ragdoll** (Ctrl+Enter) writes it. Under **Output**:

- an s&box `.vmdl` is changed **Into the model**: its `PhysicsShapeList`,
  `PhysicsJointList`, `PhysicsBodyMarkupList` and `HitboxSetList` are replaced as
  ModelDoc writes them, the model is backed up first, and nothing else in it
  changes. **New model** instead writes a new `.vmdl` that pulls the model in as
  a prefab and adds the ragdoll;
- an FBX, glTF/GLB or DMX becomes a **new model**: a `.vmdl` with the mesh, its
  materials and textures, its clips, and the ragdoll and hitboxes.

The report lists every file written, with **Show in file manager** and **Copy
path**.

## 6. In s&box

The model compiles in the editor like any other. Put a **Model Physics**
component on it for the ragdoll and a **Hitboxes From Model** component for the
hitboxes.

![Four people dropped and kicked in s&box](images/ragdoll-sbox-people.gif)

![Animals and a giant dropped and kicked in s&box](images/ragdoll-sbox-animals.gif)

Above, models fitted by this tool and the Rigger, spawned in s&box with Model
Physics, dropped, then kicked twice. Below, four of them standing, with their
physics shapes and their hitboxes as s&box draws them.

![Textured, physics shapes and hitboxes in s&box](images/ragdoll-sbox-views.png)

Checked in s&box (sbox-public, December 2026) on 14 models beside the stock Human
and Citizen with their own ragdolls:

| Model | Bodies | Mass | Traces on their own bone | At rest |
|---|---|---|---|---|
| s&box Human, its own | 16 | 95.4 kg | 60 of 80 | yes |
| s&box Citizen, its own | 16 | 85.3 kg | 47 of 80 | yes |
| s&box Human, fitted | 16 | 84.2 kg | 53 of 80 | yes |
| s&box Citizen, fitted | 16 | 94.7 kg | 52 of 80 | yes |
| Michelle (Rigger) | 16 | 72.3 kg | 47 of 72 | yes |
| X Bot (Rigger) | 16 | 75.6 kg | 46 of 80 | yes |
| Cesium Man (Rigger) | 16 | 53.6 kg | 51 of 72 | yes |
| three.js Soldier | 16 | 96.4 kg | 48 of 76 | yes |
| Samba dancer | 16 | 90.7 kg | 48 of 80 | yes |
| KayKit Knight (2.47 m) | 16 | 235 kg | 41 of 64 | yes |
| Kenney character (3.76 m) | 16 | 836 kg | 52 of 76 | yes |
| UE5 Manny (2.61 m) | 16 | 238 kg | 51 of 76 | yes |
| Manny at 6.5 m | 16 | 3712 kg | 51 of 76 | yes |
| Horse (chains) | 24 | 22.1 kg | 53 of 96 | yes |
| Dog (chains) | 20 | 13.9 kg | 46 of 80 | yes |

- **Elbows and knees** fold the right way on every humanoid: hung face down and
  face up, each flexes 65 to 135 degrees (the Knight's: see below) and holds
  within 5 degrees of straight against extension.
- **At rest**: every one comes to rest after the kicks, and none flies apart.
  When they spawn, a part moves at most 252 units a second apart from the rest of
  the body (the X Bot's hand as its T pose falls), against 138 and 162 for the
  stock Human and Citizen.
- **Traces**: rays shot at each hitbox from four sides hit it or a hitbox in
  front of it, as on the stock models.

Known limits:

- A short, chunky character (the KayKit Knight) bends its elbows and knees only a
  little: its shapes are as wide as its limbs are long and meet first.
- The Gears of the Ice Age Mammoth fits (30 bodies), but its ragdoll throws
  itself apart in s&box as soon as it moves, whatever its shapes, masses and
  joints; without joints its bodies fall as they should. Check a creature in
  s&box before you ship it.

## From the Rigger

![The Rigger's Save step](images/rigger-ragdoll.png)

The [Rigger](Rigger)'s Save step has **Ragdoll and hitboxes**, on by default: the
`.vmdl` it saves gets its ragdoll and hitboxes as this tool fits them, and the
Save report says what was added. On the command line it is `toolgun rig ...
--to michelle.vmdl` (`--no-ragdoll` leaves it out).

## Command line

**Copy** copies the command the window shows.

```console
$ toolgun ragdoll Soldier.glb --to ~/MyGame/Assets/models/soldier/soldier.vmdl
model      Soldier.glb
mapped as  humanoid (mixamo preset)
limits     /home/me/.local/share/Steam/steamapps/common/sbox/addons/citizen/Assets/models/citizen_human/human.vmdl
bodies     16, 15 joints, 19 hitboxes, 96.4 kg, 70% of the skin inside a shape (sizes in model units, metres)

  bone                    part             shape    size                  mass     skin held
  mixamorig:Hips          pelvis           capsule  r 0.143, 0.591 long   14.2 kg  71%
  mixamorig:Spine         spine            capsule  r 0.147, 0.524 long   13.3 kg  73%
  mixamorig:Spine2        chest            capsule  r 0.152, 0.581 long   15.9 kg  68%
  mixamorig:Head          head             capsule  r 0.1, 0.397 long     4.5 kg   71%
  ...

  parent                  child                   limits                  friction
  mixamorig:Hips          mixamorig:Spine         cone 20, twist -20..20  4.0
  mixamorig:LeftArm       mixamorig:LeftForeArm   hinge 0..140            2.0
  mixamorig:LeftUpLeg     mixamorig:LeftLeg       hinge 0..130            1.8
  ...

  hitbox                      bone                     tags                radius
  HB_mixamorig:Hips           mixamorig:Hips           stomach pelvis      0.143
  HB_mixamorig:Head           mixamorig:Head           head                0.1
  ...
note: its shapes weigh 159 kg as flesh, more than a person 1.83 m tall (60 to 96 kg): it weighs 96 kg

Wrote:
  /home/me/MyGame/Assets/models/soldier/soldier/animations/idle.dmx
  ...
  /home/me/MyGame/Assets/models/soldier/soldier/soldier.dmx
  /home/me/MyGame/Assets/models/soldier/soldier.vmdl
```

Bone names are the file's, and `--edit` takes them as shown. In the `.vmdl` they
are written as s&box names the bones when it compiles the mesh
(`mixamorig:Hips` becomes `mixamorig_Hips`, `upperarm.l` becomes `upperarm_l`),
so no body or hitbox is dropped.

| | |
|---|---|
| `--to NEW.vmdl` | Write a new model (needed for a mesh file) |
| `--edit BONE:KEY=VALUE,...` | Change a body: `radius`, `length` (scales), `mass` (kg), `swing`, `twist`, `flex` (degrees); repeat it |
| `--compare` | Set the fit beside the model's own ragdoll, without writing |
| `--lists LIST` | Which lists to write: `shapes,joints,masses,hitboxes` |
| `--dry-run` | Fit and print, write nothing |
| `--no-backup` | No backup of a `.vmdl` changed in place |
| `--json` | The fit as JSON |
| `--timing` | How long each step took |
