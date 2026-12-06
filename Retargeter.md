# Retargeter

The Retargeter moves animations from one rig onto an s&box armature: a Mixamo
run onto the s&box Human, a BVH capture onto the Citizen, or a horse's walk onto
your own model. It reads FBX, glTF/GLB (and VRM), BVH, s&box VMDL, Valve DMX,
Source MDL, MMD, RenderWare and EA ANT files, and writes VMDL models s&box opens
as they are.

```console
$ toolgun retarget convert Soldier.glb:Run --target …/sbox/addons/citizen/Assets/models/citizen_human/human.vmdl --to Assets/animations/soldier_run.vmdl
```

Open it from **Tools** in the toolgun window, or the **Retargeter** entry under
Tools in the sidebar. Below, the Run clip of a Mixamo soldier goes onto the s&box
Human, step by step.

## 1. Open a file

![Opening the Retargeter and a file](images/retarget-open.gif)

**Open file…** (Ctrl+O), or drop the file on the window. toolgun finds the
humanoid roles in the rig (hips, spine, arms, legs, fingers) and the preset that
names its bones, here Mixamo.

## 2. Pick the clips

![Picking the clips](images/retarget-clips.gif)

Ticked clips are converted; the selected one plays in the preview. **All** and
**None** tick or clear every clip; a file with many clips gets a filter box.
**Edit…** opens a clip in the [clip editor](#edit-a-clip).

## 3. Choose the target

![Choosing the target](images/retarget-target.gif)

The target is always an s&box armature: one of your install's, or **Custom
VMDL…** for a model of yours. The badge at the top says whether the motion fits:
**Compatible**, **Compatible with losses** (the banner says what is dropped, such
as fingers the target doesn't have), or **Incompatible** (the bodies differ, as a
human onto a dog; see [patch matching](#options)).

## 4. Check the mapping

![Checking the bone mapping](images/retarget-mapping.gif)

The **Mapping** tab lists each role and the bone that plays it, with how sure
toolgun is. If a role is wrong, pick its bone from the list, or select the role
and click the bone in the preview. **Show fingers** lists the finger roles.

- **Preset**: the naming scheme used (Mixamo, UE5 Mannequin, Rigify, DAZ, VRM,
  HumanIK, Character Creator, MMD, SMPL, Valve Biped, s&box and more), or
  **Auto-detect** from names and shape. `toolgun retarget presets` lists them.
- **Save as preset…** keeps your mapping for files of the same rig.
- **Blender mapping Import… / Export…** reads or writes both mappings as a bone
  mapping file of the Toyxyz Blender Retargeter add-on.

The **Body** tab shows what toolgun found in each rig: its kind, height, trunk
and limbs, and where each foot touches the ground.

![The Body tab](images/retarget-body.png)

## 5. Watch the result

![Source and target side by side](images/retarget-preview.gif)

**Side by side** plays the source and the retargeted clip together; **One**
shows one rig, **Source** or **Target**. Drag to orbit, scroll to zoom, or pick
**Front**, **Side** or **Orbit**. Under the preview: **Play**, the timeline,
the speed (0.25× to 2×) and **◀ Frame** / **Frame ▶** (comma and period).

![Skin contact on the target](images/retarget-skin.png)

**Skin contact** shows the target's skin pressed in where it touches itself, as
soft tissue would be. It changes the preview only; nothing of it is exported.

## 6. Adjust, if needed

Every change shows in the Target preview at once.

### Edit a clip

![The clip editor](images/retarget-editor.gif)

**Edit…** beside a clip, or **Edit clip…** (E) under the preview, opens the clip
editor: a preview of its own (**Source** or **Target**) and a timeline of every
frame.

- **Cut** frames: drag on the timeline to select them, then **Cut frames**
  (Delete). **Keep frames** (K) keeps only the selection, **Restore frames** (R)
  brings cut frames back.
- **Trim** the ends: **In** and **Out**, **Set in** / **Set out** (I and O at the
  playhead), or drag the brackets at the ends.
- **Split** it into clips: **Add marker** (M) at the frame shown; each piece
  becomes a clip, named in the list on the right.
- **Undo**, **Redo** and **Restore all** (Ctrl+Z, Ctrl+Y, Ctrl+R). **Zoom in**,
  **Zoom out** and **Fit** (+, −, 0) for long clips.

**Apply edits** (Enter) hands them to the clip list, the preview and Convert;
**Cancel** (Esc) drops them. The clip list then shows the frames kept and the
clips a split makes.

### Mirror

![Mirroring a clip](images/retarget-mirror.gif)

**Mirror**, under Output, swaps left and right, root motion and footsteps
included, and writes `<clip>_mirror` beside the clip. To mirror every clip, use
the Export tab.

### The Clips tab

![The Clips tab](images/retarget-clips-tab.png)

| Option | What it does |
|---|---|
| Speed, Frame rate, Reverse | Play faster or slower, resample, play backwards |
| Root motion | **Auto** extracts the motion of clips that travel; **Keep** leaves it in; **In place** takes the travel out; **Extract** lets the model move the character, as the Citizen's walks do |
| Loop | **Auto** loops a clip whose last pose matches its first and blends the seam; **On** or **Off** forces it |
| Ground | Lifts or lowers a clip that floats or sinks |
| Reduce keys | Drops keys a straight blend gives back |
| Names | **Source names** keeps the clip names; **Motion names** names them by what they do (`Run_N`, `Walk_E`) |
| Starter graph | Writes an AnimGraph2 graph beside the model: idle, walk and run by speed |

### The Export tab

![The Export tab](images/retarget-export-tab.png)

**Mirrored variants** writes `<clip>_mirror` for every clip. **Additive
variants** writes `<clip>_delta`, the clip minus a reference pose (its first
frame, the rest pose, or a frame of another clip), as s&box's own `_delta` clips
are.

### Options

![The Options tab](images/retarget-options.png)

**Options** lists the steps of the retargeter and their settings:

| Step | What it does |
|---|---|
| 1 · Baseline | Copies the motion through the mapping. **Reference pose** (Auto, T, A, own rests), **Twist bones**, **Root motion scale**, **In place**, and the **proportion trick**, which keeps the target's own shoulder slope, neck, head and foot angles (**Natural parts**) |
| 1b · Limb reach | Solves the legs and arms as the Toyxyz Blender Retargeter does: hips travel by leg length, feet and hands follow the source's path |
| 1c · Egocentric arm mapping | Keeps where the hands and elbows are relative to the body (on the hips, crossed, on the chest) when the target is built differently. Off by default |
| 2 · Foot contacts | Finds where feet are planted and pins them, so they don't slide or sink. Also writes footstep events |
| 3-4 · Sphere proxies and contact terms | Keeps hands and limbs where they touch the body |
| 5 · Penetration pass | Pushes limbs out of the body. On the command line, `--penetration guard` uses a smoother solve on the target's skin instead: much smoother motion, but some limbs stay partly inside the body; `legacy` (the default) is the window's |
| 6 · Patch matching | For bodies that differ (a human onto a dog): rebuilds the motion from the target's own clips |
| Final check | Counts frames where a limb goes through the body |

**Use the Source engine method**, under the proportion trick, makes a model of the
target that plays an s&box model's own animations (the Citizen's) with the
target's proportions, instead of copying every clip.

## 7. Convert

![Converting and the result](images/retarget-convert.gif)

Under **Output**:

- **New VMDL**: a new model of the target, with your clips, in a folder of the
  open project's Assets (or any absolute folder) under the name you give.
- **Add to existing VMDL**: the clips are added to a model you have. Nothing in
  it is overwritten; a clip whose name is taken gets a number, and a backup is
  written first.

![Adding clips to an existing VMDL](images/retarget-append.png)

**Convert** (Ctrl+Enter) writes the clips, then reads the model back to check
it. Each clip gets footstep events where the feet come down, loops when it
should, and its root motion extracted when it travels. **Last convert**, on the
Clips tab, grades each clip: foot slide, ground, self-penetration, joint pops,
bone length and loop seam, green for good, amber for fair, red for poor.

**Export new VMDL** writes the source itself as an s&box model (its mesh,
materials, textures, skeleton and the picked clips), without retargeting.

## 8. See it in s&box

![The retargeted run in the s&box editor](images/retarget-sbox.gif)

Open the project in the s&box editor and put the model on a **Model Renderer
(skinned)**. To play one clip, turn off **Use Animation Graph** and pick it under
**Sequence**, as here.

## Several files at once

![The batch list](images/retarget-batch.png)

**Batch**, under the source: **Add file…**, **Add folder…**, or drop several
files. They are converted with the source, onto the same target, into the same
model, each with all its clips.

## Two characters

![Two characters](images/retarget-duo.png)

**Two characters**, at the top, retargets two people who touch (a handshake, a
hug, a fight) onto two targets together, so their hands still meet. Each
character takes a source (a file holding both, or one file each) and a target, or
keeps its own motion with **Onto itself**. **Retarget both** previews them;
**Write both** writes a new VMDL of each target, or adds the clips to the
targets.

## Smart Port

![Smart Port](images/retarget-smartport.gif)

Smart Port gives your character a whole animation setup from another model, such
as the Citizen's: not one clip, but every animation, the animation graph, events,
attachments and IK targets, so the character moves like the source in game. It
makes a new model and changes neither of the two.

**Smart Port…**, at the top of the Retargeter, opens it:

- **Source**: the model with the animations, such as the Citizen's
  `citizen.vmdl`. It is read from its compiled files.
- **Target**: your character, as its editable `.vmdl` in a project's Assets.
- **Use the source's setup**: the new model has the source's animations, graph
  and rig settings, and the target's mesh, materials and collision. On the same
  skeleton the clips are copied; on another humanoid they are retargeted.
- **Keep the target's setup, add the source's clips**: the target keeps its own
  animations and graph; the source's clips are retargeted and added, played
  through a new graph parameter, `hr_smartport_clip` (0 plays the target's own).
  The source graph's logic is not merged.
- **Folder** and **Model name**: the new model goes in that folder of the
  target's Assets, with its files in `NAME_smart_port` beside it.

![The ported Soldier in s&box](images/retarget-smartport-sbox.gif)

The target needs its editable `.vmdl`, and its only model modifier may be a
scale.

```console
$ toolgun retarget smart-port --source models/citizen/citizen.vmdl --target Assets/models/soldier/soldier.vmdl --mode setup --to models/smart_port --name soldier_ported
```

`--mode add` adds the clips instead; `--keep` keeps the target's own entries of
lists such as `GameDataList` or `BoneMarkupList`; `--role ROLE=BONE` names bones
for humanoid roles the mapping misses; `--graph` picks the source graph;
`--root DIR` adds folders to look assets up in; `--timing` prints how long each
stage took.

### AnimGraph2

Smart Port reads AnimGraph2 graphs (`.ag`) as well as AnimGraph1 ones. Pick the
source's `.ag` in **Graph**, or leave it empty to use the one its model names;
each side shows which graph drives it.

- **Use the source's setup** gives the target its own skeleton (`.skel`, with the
  source's bone masks), an `.anim` per clip the graph plays, and the source's
  `.ag` rebased onto them. The new model plays that graph. The Human's graph
  onto the Citizen writes its 307 clips in about 3 seconds.
- **Keep the target's setup, add the source's clips** on an AnimGraph2 target
  extends its `.ag` with a state machine that plays the added clips, chosen with
  `hr_smartport_clip` (by clip name; "Existing animations" plays the target's
  own graph). An AnimGraph2 source's clips are added too.
- Each clip is read from its `.anim` and the take in its source file when both
  are there. When the source comes compiled only (a cloud package), its clips are
  decoded from their `.anim_c` files and its masks from the `.skel_c`. The `.ag`
  itself must be there as a source file: s&box compiles AnimGraph2 graphs only
  from their `.ag`. An AnimGraph2 target's own clips must be there as source
  files for its graph to be extended.
- A weapon whose model has the same skeleton as the source's (the M4A1's
  `m4a1.ag` onto a model built from `v_m4a1.fbx`) gets the clips copied as they
  are, without retargeting.

```console
$ toolgun retarget smart-port --source models/citizen_human/human.vmdl --graph models/citizen_human/animgraphs/human.ag --target Assets/models/citizen/citizen.vmdl --mode setup --to models/ported --name citizen_ag2
```

A custom player model gets the Human's graph the same way. Here `dude.vmdl`, a
textured character rigged with the [Rigger](Rigger), plays `human.ag`:

```console
$ toolgun retarget smart-port --source models/citizen_human/human.vmdl --graph models/citizen_human/animgraphs/human.ag --target Assets/models/targets/dude.vmdl --to models/ported --name human_dude
```

In s&box, `models/ported/human_dude.vmdl` is driven around a circle through the
graph's own movement parameters (`move_x`, `move_groundspeed`,
`move_rotationspeed`), set every frame as a character controller would: a
walking lap, then a running lap.

![The ported dude walking, then running, from the side](images/retarget-smartport-ag2-circle-side.gif)
![The same laps from above](images/retarget-smartport-ag2-circle-top.gif)

## Command line

Every step above has a command. `FILE:CLIP` picks clips; flags not given keep
the defaults the window shows.

| Command | What it does |
|---|---|
| `toolgun retarget map FILE [--target VMDL]` | The mapping, preset, body profile, and whether the motion fits the target |
| `toolgun retarget clips FILE` | The clips of a file |
| `toolgun retarget check FILE` | Each mesh's materials and textures, found or not |
| `toolgun retarget presets` | The shipped presets and yours |
| `toolgun retarget save-preset FILE NAME` | Saves the mapping of FILE as a preset |
| `toolgun retarget mapping-export SOURCE TARGET --to FILE.json` | Writes a Toyxyz Blender mapping file |
| `toolgun retarget mapping-import FILE.json SOURCE TARGET --save NAME` | Reads one into two presets |
| `toolgun retarget convert FILE[:CLIP,…] --target VMDL --to NEW.vmdl` | Retargets into a new model |
| `toolgun retarget convert FILE[:CLIP,…] --append VMDL` | Retargets into a model you have |
| `toolgun retarget export FILE --to NEW.vmdl` | Writes a file as an s&box model as it is |
| `toolgun retarget append VMDL --clip FILE[:CLIP]` | Adds one clip to a model, without retargeting |
| `toolgun retarget mirror VMDL_OR_FILE --clip NAME --to NEW.vmdl` | Writes a clip's mirror |
| `toolgun retarget duo --a SRC --a-target VMDL --b SRC --b-target VMDL --to DIR` | Two characters |
| `toolgun retarget smart-port --source MODEL --target VMDL --to DIR --name NAME` | [Smart Port](#smart-port) |

The window's options as `convert` flags:

| Window | Flag |
|---|---|
| Preset (source, target) | `--preset NAME`, `--target-preset NAME` |
| Steps to run | `--passes baseline,reach,egocentric,contacts,proxies,penetration,check` |
| Penetration pass method | `--penetration legacy\|guard` (command line only) |
| Limb reach | `--reach` (and `--reach-strength`, `--foot-reach`, `--hand-reach`, …) |
| Patch matching | `--mode auto\|patch`, `--examples`, `--pair`, `--unpair` |
| Reference pose | `--reference auto\|t\|a\|rest` |
| Proportion trick, Natural parts | `--proportion-trick on\|off`, `--natural shoulders,neck,head,feet` |
| Use the Source engine method | `--proportion-trick source` |
| Twist bones | `--twist` |
| Root motion scale, In place | `--root-scale X`, `--in-place` |
| Footstep events | `--no-footsteps` turns them off |
| Root motion | `--root-motion auto\|keep\|in-place\|extract`, `--no-motion-extraction` |
| Speed, Frame rate, Reverse | `--speed X`, `--fps N`, `--reverse` |
| Loop | `--loop auto\|on\|off`, `--loop-blend S` |
| Ground, Reduce keys | `--ground on\|off`, `--reduce on` |
| Names, Starter graph | `--names source\|motion`, `--graph` |
| Trim, Cut, Split | `--trim [CLIP:]A-B`, `--cut [CLIP:]A-B`, `--split A-B:NAME,…` |
| Mirror, Additive | `--mirror`, `--additive first\|rest\|CLIP:FRAME` |
| Batch | more `FILE`s, folders or globs |
| — | `--dry-run` shows what would be written; `--report json` |

The command finds s&box as the [Engine](Engine) page says; `--engine DIR` names
the install whose armatures and materials the target uses.

```console
$ toolgun retarget convert Soldier.glb:Run --target …/citizen_human/human.vmdl --to Assets/animations/soldier_run.vmdl
source   Soldier.glb (mixamo)
target   …/citizen_human/human.vmdl (sbox_human)
verdict  compatible
retarget Run: 22 frames in 254.98 ms (86 frames/s)
         aligned to A pose, proportion trick: on (shoulders, neck, head, feet), root x34.616; …
         check: 0 of 22 frames penetrated, 0 now (worst 0.0 cm, now 0.0 cm)
…
  clip   Run ← Run, retargeted in 255.0 ms
         run N, 3.97 m/s; 22 frames at 30 fps; root motion kept, looped (seam 0.7° → 0.0°)
         Foot slide        good  0.2 mm (worst 0.6, 6 contacts)
         Ground            good  on or above
         Self-penetration  good  0 of 22 frames (body 0, limbs 0)
         Joint jumps       poor  30.7° (ball_L), 12 frames over
         Bone length       good  0.00% (finger_index_2_L)
         Loop seam         good  0.00°, 0.0 mm
…
wrote Assets/animations/soldier_run.vmdl
clip     Run, 22 frames at 30 fps, loops, 2 footsteps
read back: 96 bones, 7 meshes (22492 triangles), 4 materials (4 textured), 443 clips
```
