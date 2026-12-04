# Arm Retargeter

The Arm Retargeter moves first-person hand and arm animations onto your FPS arms:
a weapon's reload, an FBX of a hand wave, a whole weapon with its animation
graph. It writes s&box models and, for each weapon, a prefab set up like s&box's
own MP5, ready to put under your camera.

```console
$ toolgun arm convert …/weapons/mp5/v_mp5.vmdl --target human --project ~/MyGame --to models/arms/mp5_arms.vmdl
```

Open it from **Tools** in the toolgun window, or **Arm Retargeter** under Tools
in the sidebar. Below, the s&box MP5 goes onto the s&box Human FPS arms.

## 1. Add the animations

![Opening the Arm Retargeter and adding a weapon](images/arm-open.gif)

**Add files…** (Ctrl+O), or drop them on the window:

- **FBX** files: each take is a clip.
- **Weapon models**: an s&box model (`.vmdl`), or only its compiled file
  (`.vmdl_c`). Each sequence is a clip, and the weapon's graph comes with it.

Every clip is a row; ticked rows are converted (**All**, **None**). **Mapped**
means both hands were found; **Needs review** means look at its
[mapping](#3-check-the-mapping). **Remove** drops a row; a file that could not be read
shows why, with **Read again**.

## 2. Choose the target and the output

![Choosing the target and output](images/arm-target.gif)

| Target | |
|---|---|
| Human FPS arms | The install's `v_first_person_arms_human.vmdl` |
| Citizen FPS arms | The install's `v_first_person_arms_citizen.fbx`, imported into your project |
| Custom model | Your own `.vmdl` with arms and hands (**Choose model…**) |
| Custom hands | An FBX of arms and hands, imported into your project at its FPS scale (**Choose FBX…**) |

Under **Output**:

- **New animation VMDL**: a model of your arms with the clips, at the path you
  give in the project's Assets. An existing model at that path keeps its
  sequences and gains these.
- **Add to existing VMDL**: the clips go beside the model's own sequences; a
  name that is taken by another source's clip gets `_retargeted`.

## 3. Check the mapping

![The mapping of both hands](images/arm-mapping.gif)

**Mapping…** on a row shows the source's hands; **Mapping…** under Target shows
your arms'. Per side:

- the hand on or off (an unmapped hand is left as it is);
- the wrist, clavicle, upper arm and forearm;
- each digit: its metacarpal, its joints and its tip. **Add joint**, **Remove
  digit**, **Add extra digit**;
- **Manual palm directions**, for a hand the shape cannot place: forward points
  from the wrist to the knuckles, dorsal out of the back of the hand, both in the
  model's axes.

**Use this mapping** uses it for this conversion. **Save mapping for this rig**
keeps it for every rig with the same bones, in the window and on the command
line.

## 4. Preview

![The first- and third-person preview](images/arm-preview.gif)

**Preview…** on a row bakes that clip as Convert would.

- **First person**: from your arms' eye, with its field of view (**FOV**) and
  the source's own camera (**Authored camera**).
- **Third person**: drag to orbit around the arms.
- **Weapon** draws the weapon model (**Weapon model…** picks another), **Show
  source** draws the source's hands over yours, **Skeleton only** hides the meshes.

**Play** (Space) and the timeline play the clip. **Convert** converts that
clip alone.

## 5. Options

![The options](images/arm-options.png)

| Option | What it does | Command line |
|---|---|---|
| Auto-configure AnimGraph | Gives each weapon a model that plays your arms, with a graph and a prefab ([below](#weapons)) | off: `--no-graph` |
| Back up the target | Copies a model that is already there to a `.bak` file before changing it | off: `--no-backup` |
| Weapon-compatible arms | Leaves your arms model without a graph of its own, so a weapon's graph drives it through bonemerge | on: `--weapon-compatible` |
| Preserve source tracks | Keeps the source's other bones (weapon, magazine, camera) where your arms have a bone of the same name, parent and rest | off: `--no-source-tracks` |
| Arm IK | Bends the elbows so each hand reaches where the source's hand is, not only copying joint rotations | off: `--no-ik` |
| Wrist travel | Moves the wrists through space as the source's do, not only turning them | off: `--no-travel` |
| Scale wrist travel | Scales that travel by how much longer or shorter your arms are | off: `--no-travel-scale` |
| Preserve grip | Keeps both hands on the weapon's grip, so a two-handed hold stays closed | off: `--no-grip` |
| Sample fps | Frames per second the clips are sampled at, 1 to 240 | `--fps N` |

**Defaults** puts them all back.

## 6. Convert

![Converting and the report](images/arm-convert.gif)

**Convert all** (Ctrl+Enter) converts every ticked clip. The report lists:

- what was written, and every change to the model (**Show all changes**);
- the backup, when one was made;
- **Weapon prefabs**: each weapon's prefab, owner model and graph;
- notes, and **What cannot be baked**.

**Show in file manager** opens the folder; **Copy report** copies it.

## Weapons

For each weapon among the sources (a weapon model, or an FBX that holds a gun
beside the arms it was animated on), Convert writes, in a folder beside your
arms model (`<model>_weapons/`):

- **A weapon with its own graph**: an owner model whose clips carry the weapon
  and your retargeted arms, and the weapon's graph copied onto it. IK holds each
  hand on its grip as the graph blends between clips.
- **A weapon without a graph**: a graph is made, with Idle, Fire, Reload,
  ReloadEmpty, Deploy (a clip named Deploy or Draw) and Holster. It is
  AnimGraph2 when the weapon or your arms use AnimGraph2, AnimGraph1 otherwise
  (`--graph-system ag1|ag2` picks one). An FBX's gun is written as the
  weapon's mesh; the FBX's own arms are left out.
- **A prefab** set up like s&box's own MP5: the weapon model playing the graph,
  and your arms bonemerged onto it.

To use it, parent the prefab under your camera and set the graph's parameters
from your game code: `b_attack`, `b_reload`, `b_empty`, `b_deploy` and
`b_holster`.

## 7. See it in s&box

Each GIF is the converted prefab playing in s&box: idle, fire, then reload.

**A custom gun on the s&box arms.** The pistol and all its animations are from
bitkiln's free [PSX Horror FPS Kit
sampler](https://bitkiln.itch.io/psx-horror-fps-kit-free-sampler), made on that
kit's own arms (an FBX without a graph). Converted onto the stock Human FPS
arms, with a generated graph that also plays ReloadEmpty and Holster:

![bitkiln's pistol animations on the s&box Human FPS arms](images/arm-sbox-custom-gun.gif)

**The s&box MP5 on custom arms.** The weapon and its graph are stock; the arms
are Drillimpact's free [PSX First Person
Arms](https://drillimpact.itch.io/psx-first-person-arms-free), with their own
skeleton and proportions, given as an FBX target:

![The s&box MP5 on Drillimpact's PSX arms](images/arm-sbox-custom-arms.gif)

**Both custom.** bitkiln's pistol animations on Drillimpact's arms, in first
person and from outside, behind the right shoulder:

![bitkiln's pistol on Drillimpact's PSX arms, first person](images/arm-sbox-custom-both.gif)
![The same, third person](images/arm-sbox-custom-both-third.gif)

## Limits

- **Gameplay is not included**: ammo, fire rate, hits, damage, field of view, the
  camera and the third-person hold type are your game's code.
- **AnimGraph2 triggers are not cleared for you**: an AnimGraph2 graph does not
  reset `b_attack`, `b_reload` and the others, so your game code must clear them.
- **A kneeling or crouching source holds the gun low in first person**: the hands
  keep their place relative to the body, and the body is lower.

## Command line

![The command line in the window](images/arm-command.png)

The window shows the command that does the same; **Copy** copies it. A mapping
reviewed in the window but not saved can't be named by flags: **Copy request**
copies a JSON API request that carries it instead.

| Command | What it does |
|---|---|
| `toolgun arm inspect FILE [--target]` | A source's clips, its graph system and the hands found, with what needs review; `--target` reads it as a target |
| `toolgun arm map FILE [--mapping FILE.json] [--palm SIDE=FX,FY,FZ:DX,DY,DZ] [--save]` | One rig's mapping, corrected by a mapping file and palm directions; `--save` keeps it for the rig |
| `toolgun arm convert SOURCE[:CLIP,…]… --target human\|citizen\|FILE --project DIR` | Converts, as the window does |
| `toolgun arm api describe` | The JSON API: its operations, limits and defaults |
| `toolgun arm api submit REQUEST.json` | Runs a request: `inspectSource`, `inspectTarget` or `convert` |
| `toolgun arm mano REQUEST.json` | Puts a MANO hand pose onto a rig's hand |

`convert` also takes `--to MODEL.vmdl`, `--graph PATH` (the weapon's graph, when
a prefab assigns it rather than the model), `--offset X,Y,Z` (moves the weapon space your arms are placed in), `--dry-run` (bake
without writing) and `--json`, besides the option flags above.

```console
$ toolgun arm inspect …/weapons/mp5/v_mp5.vmdl
…/weapons/mp5/v_mp5.vmdl
graph    AnimGraph1 (legacy) (…/weapons/mp5/v_mp5.vanmgrph)
bones    80
mapping  Mapped
  Left wrist       hand_L
  Left index       (finger_index_meta_L) > finger_index_0_L > finger_index_1_L > finger_index_2_L
  …
clips    120
```
