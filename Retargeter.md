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

## 6. Adjust, if needed

Every change shows in the Target preview at once.

### Trim and cut

![Trimming a clip](images/retarget-trim.gif)

**Trim…**, then drag over frames on the timeline (or Shift-drag at any time):
**K** keeps only them, **Delete** cuts them out. The Output panel has the same
as **Keep frames** and **Cut frames** with typed frame numbers, and **Undo**,
**Redo** and **Restore**.

### Split one clip into several

![Splitting a clip at markers](images/retarget-split.gif)

On the **Clips** tab, **Marker at frame N** (or **M** on the timeline) cuts the
clip there; each piece becomes a clip with the name you give it.

### Mirror

![Mirroring a clip](images/retarget-mirror.gif)

**Mirror** swaps left and right, root motion and footsteps included, and writes
`<clip>_mirror` beside the clip. To mirror every clip, use the Export tab.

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
| 2 · Foot contacts | Finds where feet are planted and pins them, so they don't slide or sink. Also writes footstep events |
| 3-4 · Sphere proxies and contact terms | Keeps hands and limbs where they touch the body |
| 5 · Penetration pass | Pushes limbs out of the body |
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
Clips tab, sums up the convert.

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

The window's options as `convert` flags:

| Window | Flag |
|---|---|
| Preset (source, target) | `--preset NAME`, `--target-preset NAME` |
| Steps to run | `--passes baseline,contacts,proxies,penetration,check` |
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
retarget Run: 22 frames in 274.48 ms (80 frames/s)
         aligned to A pose, proportion trick: on (shoulders, neck, head, feet), root x34.616; …
         check: 0 of 22 frames penetrated, 0 now (worst 0.0 cm, now 0.0 cm)
…
wrote Assets/animations/soldier_run.vmdl
clip     Run, 22 frames at 30 fps, loops, 2 footsteps
read back: 96 bones, 7 meshes (22492 triangles), 4 materials (4 textured), 443 clips
```
