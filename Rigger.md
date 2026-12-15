# Rigger

The Rigger turns an unrigged humanoid mesh into a rigged, skinned s&box
character: it finds the joints, places the bones of an s&box skeleton on them,
weights the mesh, checks every joint in stress poses, and saves a VMDL that s&box
opens as it is. Its skeleton is the Citizen's or the Human Citizen's, so the
character plays their animations.

```console
$ toolgun rig Michelle.glb --profile human-female --to Assets/models/michelle/michelle.vmdl
```

It takes FBX, OBJ, glTF and GLB: one character with two arms and two legs, best
standing in a T pose or an A pose. Open it from **Tools** in the toolgun window,
or the **Rigger** entry under Tools in the sidebar.

The steps run down the left. The blue button at the top always does the next one
(Ctrl+Enter); under it is the command line that does the same.

## 1. File

![Opening the Rigger and a file](images/rigger-open.gif)

**Choose file…** (Ctrl+O), or drop the file on the window. The mesh is read and
its body points found right away.

## 2. Body points

![Checking and moving body points](images/rigger-body.gif)

Each point is a joint: pelvis, spine, neck, head, and the clavicles, arms, legs
and feet. A point to check is marked with a ring. To move one, drag it in the
preview, or select it in the list and press Ctrl+arrows (Shift: 10 cm). **Undo**
and **Redo** (Ctrl+Z, Ctrl+Y) step through your moves; **Detect again** starts
over.

The **centerline** splits left from right. If the character doesn't stand on
X = 0, type its X or drag the line in **Front** view; the points are found again
from it.

## 3. Hands

![Detecting the hands](images/rigger-hands.gif)

Set the fingers of each hand (the thumb counts), or leave **Auto** to count them
on the mesh. **Refine with the hand model** uses a hand-tracking model
(MediaPipe, a 26 MB download the first time) to place the fingers better.
**Detect hands** finds every finger joint; check them as you did the body.

## 4. Rig

![Generating the rig](images/rigger-rig.gif)

Choose the skeleton:

| Profile | |
|---|---|
| Citizen (Complete) | The classic Citizen skeleton with its controls, twists and correctives. Four fingers |
| Human Citizen Male (Complete) | The Human Citizen skeleton from the male reference. Five fingers |
| Human Citizen Female (Complete) | The same from the female reference. Five fingers |

The profiles come from your s&box install. **Generate rig** places the bones,
weights the mesh and bends every joint through stress poses. **No problems
found** means it is ready to save. Otherwise the list says what is wrong and
where: click an issue to look at that joint, and **Adjust points** takes you back
to the body points.

## 5. Test

![Testing poses](images/rigger-test.gif)

See the rig in a **T pose**, **A pose 30°** or **A pose 45°**, or bend a bone:
drag its joint in the preview, or select it and press Ctrl+Left / Ctrl+Right
(Shift: 45°). Nothing here changes the rig; **Reset pose** puts it back.

## 6. Save

![Saving the rig](images/rigger-save.gif)

| Format | |
|---|---|
| VMDL | The s&box model, with the s&box constraints. It has to go in an s&box project's Assets folder |
| FBX, glTF, GLB | The rigged character for other tools |
| OBJ | The mesh and materials only |

Give a filename and a folder (**Choose folder…**), then **Save rig**. Files that
exist are never overwritten. **Show in file manager** and **Copy path** follow.

If the only errors are stretching or folding, bend the affected joints in
**Test**. To keep the rig as it is, tick **Save despite deformation errors**
in **Rig** or **Save**. This doesn't repair the mesh. Generating a new rig
clears the checkbox.

![Ragdoll and hitboxes in the Save step](images/rigger-ragdoll.png)

**Ragdoll and hitboxes**, on by default, gives a saved VMDL physics bodies,
joints and hitboxes, fitted to the rigged mesh as the
[Ragdoll and hitboxes](Ragdoll-and-hitboxes) tool fits them. The Save report
says what was added ("Ragdoll in michelle.vmdl: 16 bodies, 15 joints, 18
hitboxes, 72.3 kg"). Untick it for a model without them; the other formats
never get them.

## 7. See it in s&box

![The rigged character running in the s&box editor](images/rigger-sbox.gif)

The saved model uses the Human Citizen skeleton, so the [Retargeter](Retargeter)
can put s&box's animations on it. Here the stock Human's run was retargeted onto
the saved VMDL (**Add to existing VMDL**, then **Convert**), and the rigged model
plays it in the s&box editor: no stand-in, the run is on the character itself.

## The preview

**Front**, **Side** and **Orbit** turn the view; drag empty space or press the
arrow keys to orbit, scroll or press + and − to zoom. **Mesh**, **Points** and
**Bones** show or hide each. Esc cancels a step that is running.

## Command line

![The command line in the window](images/rigger-command.png)

**Copy** (Ctrl+Shift+C) copies the command the window shows: the file, profile,
fingers, the points you moved and the files to save.

```console
$ toolgun rig Michelle.glb --profile human-female --to michelle.fbx
Michelle.glb
  Human Citizen Female (Complete), 16,558 vertices, No problems found
  left hand: 5 fingers
  right hand: 5 fingers
  96 bones, 73 deforming
Saved 1 file in …
```

| Window | Flag |
|---|---|
| Profile | `--profile citizen\|human-male\|human-female` |
| Fingers per hand | `--fingers L,R` (0 to 5, or `auto`) |
| Centerline | `--centerline X` (centimetres) |
| A point you moved | `--point ROLE=X,Y,Z` (repeat it) |
| Refine with the hand model | `--hand-prior` |
| Save despite deformation errors | `--allow-deformation-errors` with `--to` |
| Formats, filename, folder | `--to FILE.vmdl`, `--to FILE.fbx`, … (repeat it) |
| Ragdoll and hitboxes | On by default for a `.vmdl`; `--no-ragdoll` leaves them out (`--ragdoll` says it explicitly) |
| Other | `--pose auto\|t\|a1\|a2\|relaxed` the pose the mesh stands in; `--json` landmarks, bones and checks as JSON; `--timing` |

A successful export returns 0, even if you allowed deformation errors.
The report still lists those errors and `--json` still shows `"passed": false`.
Without `--to`, a failed validation always returns 1.
