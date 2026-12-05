# Weapon Importer

The Weapon Importer turns a weapon file into a weapon s&box can use: a textured
world model with its clips and an action graph, a first-person viewmodel when the
file has its own arms, and prefabs of the Citizen or the Human holding it.

```console
$ toolgun weapon ~/Downloads/remington/remington.fbx --project ~/MyGame
```

Open it from **Tools** in the toolgun window, or **Weapon Importer** under Tools
in the sidebar. Below, the Simple Weapon Base (SWB) colt, remington and SCAR go
onto the Citizen.

## What it reads

- **FBX, GLB or glTF**, with or without the file's own first-person arms and
  clips. Arms are found and kept out of the weapon; their clips become the
  viewmodel's.
- **An s&box VMDL** (a viewmodel such as `weapons/mp5/v_mp5.vmdl`): its mesh,
  materials and sequences are used as they are.
- **Choose another…** (Ctrl+O), or drop the file on the window. A re-import
  of the same file keeps what you changed: it is saved next to the output as
  `<name>.weapon.json`.

It works out the weapon's type (pistol, revolver, rifle, shotgun, …), its length
and scale (a file in centimetres or metres is scaled to inches), its forward and
up, the muzzle and the ejection port, moving parts (slide, bolt, pump, magazine,
cylinder), and which clip is idle, fire, reload, draw and so on. The size can be
set by hand too (see [Size](#size)).

## 1. Weapon

![The Weapon page and placing the first-person camera](images/weapon-eye.gif)

The **Weapon** page shows what was found and lets you correct it:

- **Character**: the Citizen or the Human. The grip is fitted to that
  character's hands.
- **Type** and **Holdtype**: **Automatic** shows the guess and how sure it is;
  pick another to override it.
- **Name**: the folder and file names in your project.

The preview on the right has **First person** and **Third person**.

### Size

![The Size row: the Grease Gun set to 1.3 times its size](images/weapon-size.png)

**Size** shows the weapon's length in inches and its scale, with why the
automatic size was chosen (for example "size looks right", or a unit mix-up
put right).

- **Length**: type the length in inches; the scale follows.
- The **slider** sets the scale from half to twice the automatic size.
- **Auto** goes back to the automatic size.
- **Real-world size** (the default) gives the weapon a typical length for its
  type. **Fit to character** grows or shrinks that by how the character's
  hands compare with a real person's (the Human's): the Citizen's hands are
  1.29 times bigger, so a real-size weapon looks small in them.

Everything follows the size when the weapon is read again: the hands are
fitted again, and the grip points, the muzzle and ejection attachments, the
eye and the hands you placed by hand move with the weapon. The type stays the
one of the weapon's real size (a Grease Gun made 1.3 times bigger is still an
SMG). The size is saved in `<name>.weapon.json` (`Scale`, `ScaleManual` and
`ScaleFit`), apart from the weapon's orientation, so a re-import keeps it.

![The Grease Gun on the Citizen in s&box at its real size (left) and at 1.3 (right)](images/weapon-sbox-greasegun-scale.gif)

### Placing the first-person camera

In **First person** the preview shows the 16:9 screen the viewmodel is baked
for. The eye is picked automatically: the file's own camera when it sees the
hands, otherwise a place above the shoulders, then moved so the weapon sits in
the lower right with the hands in view. The line next to the eye says which
and how far it was moved.

To place it yourself, type the **Eye** position (inches, X forward, Y left,
Z up) and angles, or drag in the preview: a drag turns the eye, Shift+drag
moves it, the wheel moves it forward. **FOV** is the field of view across the
screen. **Reset to automatic** goes back to the automatic eye. The GIF above
lowers the eye's Z step by step (outlined in red).

## 2. Grip

![Turning the weapon in the hand](images/weapon-grip.gif)

The **Grip** page fits the weapon into the character's hands: the firing hand
on the grip with the index finger on the trigger, the support hand on the
fore-end or the pump. The summary at the top says how many fingers touch and
how far each wrist bends.

**Drag** picks what a drag in the third-person preview does:

| Drag | |
|---|---|
| Moves a hand | Arrows on each hand: red forward, green to the side, blue up. The hand is fitted again where you let go. |
| Moves the weapon | Arrows on the weapon: it moves in the firing hand, and both hands follow. |
| Turns the weapon | Rings on the weapon: it turns in the firing hand. |

**Weapon in the hand** holds the same move as numbers: X, Y, Z in inches and
pitch, yaw, roll in degrees. Typing a value, dragging, or **Reset weapon to
automatic** reseats the weapon at once. The GIF above turns the remington's
yaw from 0 to 20 degrees (outlined in red: the **Turns the weapon** switch and
the Yaw field).

- **Support hand on the weapon**: off for one-handed weapons.
- **Index finger on the trigger**: off to rest it along the frame.
- **Reset grips to automatic**: undoes every hand you moved.

**Play** plays the clips in third person with the weapon's parts moving in the
hands; **Next clip** steps through them.

## 3. Animations

![The Animations page](images/weapon-animations.png)

**Actions** lists the clip each action plays (idle, fire, reload, holster,
sprint, walk, and a shotgun's reload start, insert and end), as found from the
clip names. **Clips in the file** lists every clip with its length; **Play**
plays one in the first-person preview.

In third person the character's own holdtype animations play the actions; the
support hand follows the weapon through planned contacts (it lets go during a
reload and takes the weapon again at its end).

### Third-person animations

Weapons the Citizen has no holdtype animations for (melee weapons, grenades,
items) play third-person clips instead:

- **Stock animations**: **Download stock animations** on this page (or
  `--stock-download`) installs 47 clips into `Assets/weapon_importer/stock`:
  one- and two-handed melee, fists, throws, dual pistols and item use. The
  style is picked from the weapon; `--stock-style` overrides it.
- **Your own clips** (`--third-person FILES`): FBX, glTF, BVH or DMX clips of
  any humanoid, retargeted onto the character and set as the actions their
  names say (`Bat_Swing` becomes the attack).

A two-handed weapon keeps both hands on the handle when it swings. The stock
two-handed swings let go of it, so the bake holds the left hand on the handle
wherever the left arm reaches it. Where the handle is just out of reach, the
weapon is brought in towards the left shoulder, by up to about 8 inches. Where
it is further away or behind the back, the left hand lets go for a moment; the
bake's notes say for how many frames.

The weapon is kept clear of the character's head and body. Its head, neck and
trunk are capsules measured from each character's mesh, and the bake solves
the grip again in every third frame of the clips the character plays:

- A melee weapon takes the turn in the fist that keeps it at least 2 inches
  from the head and 1.5 from the neck, and out of the trunk. Its blade comes
  out of the thumb's side of the fist, leaning towards the fingers as a
  handle lies across the palm, with its flat against the palm and its edge
  towards the fingers.
- Where a swing brings the hands themselves to the face (a bat swing made
  for a person is too close for the Citizen's big head), the right hand is
  moved out until the weapon clears it, and the left hand follows it.
- A firearm is moved the shortest way to the right, forward or down until it
  clears them, and the hands follow it: the P90's stock rests on the chest in
  front of the shoulder, and the RPG-7's tube passes beside the jaw.

The bake's notes say how close the weapon comes, and to which part.

The character then gets a model of its own: a copy of its `.vmdl` with these
clips added, and its graph with the weapon's layer over the upper body. The
layer plays only while the character holds this weapon's holdtype:
`b_attack` attacks (or throws), `b_reload` reloads and `b_deploy` draws.

## 4. Materials

![The Materials page](images/weapon-materials.png)

The **Materials** page lists each material with its colour texture (a warning
when none was found). Each becomes a `.vmat` beside the model with its
textures copied in. **Texture sets found** says how a material that links no
texture got one: the set named like it, or the file's own.

## 5. Export

![The Export page](images/weapon-export.png)

Choose the project, and the folder under its `Assets` (by default
`weapons/<name>`), then **Bake** (Ctrl+Enter).

## What it writes

In `Assets/weapons/<name>/`:

| File | |
|---|---|
| `<name>.vmdl` | The world model: the weapon body as the root, its moving parts as bones, every clip, and `muzzle`, `eject`, `hand_r` and `hand_l` attachments (where each hand grips, the same for both characters) |
| `<name>.vanmgrph` | The world model's action graph |
| `<name>_fp.vmdl`, `<name>_fp.vanmgrph` | The first-person viewmodel: the file's arms and weapon with their clips (only when the file has arms) |
| `materials/*.vmat` | The materials, with their textures |
| `<name>.prefab` | The weapon on its own |
| `<name>_citizen.prefab`, `<name>_human.prefab` | The character holding the weapon |
| `<name>_citizen_body.vmdl`, `<name>_citizen_body.vanmgrph` (and `_human_`) | The character's own model and graph with the weapon's third-person clips and the hands kept on the weapon |
| `<name>_citizen_clips.vmdl` (and `_human_`) | Clips given with `--third-person`, retargeted onto the character |
| `<name>_fp.prefab` | The viewmodel, placed for the baked eye |
| `<name>.weapon.json` | Everything you set, for the next import |

## Using it in your game

**Third person.** Use `<name>_citizen.prefab` (or `_human`). It sets `holdtype`
on the character's CitizenAnimationHelper, puts the weapon in the right hand,
and points the left hand's IK at the weapon. When you moved the weapon in the
hand, the right hand also follows it by IK.

![The SCAR on the Citizen in s&box: idle, fire and reload](images/weapon-sbox-scar-third.gif)

![The remington on the Citizen in s&box: pump, fire and shell-by-shell reload](images/weapon-sbox-remington-third.gif)

![The SCAR on the Human in s&box](images/weapon-sbox-scar-human-third.gif)

Other types in s&box, each on the Citizen: idle, attack (three times) and
reload, from the side.

![A sniper rifle on the Citizen in s&box](images/weapon-sbox-sniper-third.gif)

![The P90 (SMG) on the Citizen in s&box, from the side, from in front of the head and from above: its stock rests on the chest in front of the right shoulder](images/weapon-sbox-p90-third.gif)

![A machete on the Citizen in s&box, from the side, from in front of the head and from above: the stock one-handed idle and attacks, the blade forward and up out of the thumb's side of the fist](images/weapon-sbox-machete-third.gif)

![A katana on the Citizen in s&box, from the front, from in front of the head and from above: the stock two-handed idle (the blade forward, clear of the face) and attack](images/weapon-sbox-katana-third.gif)

![A sledgehammer on the Citizen in s&box, from the front, from in front of the head and from above: a bat swing of another rig, retargeted with --third-person, the hands moved out where it would take the head into the face](images/weapon-sbox-batswing-third.gif)

![An RPG-7 on the Citizen in s&box, from the side, from in front of the head and from above: resting on the right shoulder beside the jaw, fire and reload](images/weapon-sbox-rpg7-third.gif)

![A frag grenade on the Citizen in s&box: the stock throw](images/weapon-sbox-grenade-third.gif)

**First person.** Put `<name>_fp.prefab` under your camera. Its origin is the
eye it was baked for.

![The SCAR in first person in s&box](images/weapon-sbox-scar-first.gif)

![The remington in first person in s&box](images/weapon-sbox-remington-first.gif)

![The colt in first person in s&box: fire and reload](images/weapon-sbox-colt-first.gif)

![The s&box MP5 read from its VMDL, in first person: fire and reload](images/weapon-sbox-mp5-first.gif)

**The graph.** Your code drives both graphs with the same parameters:

| Parameter | |
|---|---|
| `b_attack`, `b_attack_dry`, `b_attack2` | Fire, fire when empty, the secondary attack |
| `b_reload` | Reload; keep it on for a shell-by-shell reload and turn it off to end it |
| `b_empty` | The weapon is empty (the empty reload and idle) |
| `b_deploy`, `b_deploy_skip`, `b_holster` | Draw, draw without the animation, holster |
| `b_pump` | Work the pump or bolt |
| `b_inspect`, `b_melee`, `b_block`, `b_use`, `b_throw` | The other actions, when the file has them |
| `b_sprint`, `b_jump`, `b_firemode` | Sprint, jump, change the fire mode |
| `ironsights` | 1 to aim down the sights |
| `attack_variant` | Which fire clip plays, when there are several |
| `speed_deploy`, `speed_reload`, `speed_ironsights` | Playback speeds |

## The command line

```text
toolgun weapon FILE [--project DIR] [--character citizen|human] [--type TYPE] [--hold N]
                    [--name NAME] [--setup FILE.weapon.json] [--folder DIR]
                    [--eye X,Y,Z] [--eye-angles P,Y,R] [--fov DEG] [--eye-auto]
                    [--offset X,Y,Z] [--offset-angles P,Y,R] [--hand-r X,Y,Z] [--hand-l X,Y,Z] [--grip-auto]
                    [--scale N | --length IN | --scale-auto] [--fit real|character]
                    [--stock-download] [--stock-style STYLE] [--third-person FILES] [--engine DIR]
                    [--dry-run] [--json] [--timing]
```

Without `--project` it reads and analyses the file and prints what it found.
`--eye`, `--offset` and `--hand-r`/`--hand-l` do what the window's fields do,
in the weapon's space (inches, X forward, Y left, Z up; angles in degrees);
`--eye-auto` and `--grip-auto` go back to the automatic ones. `--scale` sets
the weapon's scale, `--length` the length it gets in inches, and `--scale-auto`
goes back to the automatic size; `--fit character` sizes it to the
character's hands (see [Size](#size)). `--setup` reads a
saved `.weapon.json`. `--dry-run` bakes without writing. `--stock-download`,
`--stock-style` and `--third-person` are the third-person animations above
(files, a folder or a glob, comma separated); `--engine` names the s&box
install the character's model and graph are copied from.

```console
$ toolgun weapon Grease_Gun.fbx --scale 1.3
weapon   grease_gun (SMG, 56%), 32.1 in long, scale 1.3 (set by hand; automatic 1, size looks right)
$ toolgun weapon Grease_Gun.fbx --fit character
weapon   grease_gun (SMG, 56%), 31.8 in long, scale 1.288 (size looks right, times 1.29 to fit the Citizen's hands)
```

## Limits

- No runtime components come with it: shooting, ammo and shell counting are
  your game's code, which sets the graph parameters above.
- A file without an idle clip rests on its fire clip in first person.
- During a reload the character's own animation moves the hands: the Human's
  rifle reload passes the weapon to the left hand, and a shell carried by the
  file's own hand stays in the weapon instead of floating beside the character.
- A launcher rests on the right shoulder, so its sights sit below the eye
  (about 8 inches on the Citizen, 6 on the Human). Its fire is the Citizen's
  own RPG gesture at a quarter of its strength, and its reload moves the right
  hand off the grip.
- A grenade sits partly inside the stock throw's open hand.
- A two-handed swing that takes the handle far out of the left arm's reach
  changes: the weapon is brought in towards the left shoulder, and a stock
  swing that still lets go of the handle for long is left out while another
  one holds (the bake's notes name it). A single swing of your own
  (`--third-person`) is never left out, so its left hand can let go for a
  moment.
- The head and body are capsules, so the margin is measured from a smoothed
  head: the RPG-7's tube clears the Citizen's jaw and neck by about 1.7
  inches, and seen from above it still lines up with the edge of its head.
- On the Citizen's big head, a swing made for a person needs its hands moved
  out to keep the weapon clear. The bat swing then lets go of the handle with
  the left hand for about a third of its frames (it reaches the handle again
  for the strike), and only the first of the stock two-handed katana swings
  still holds the handle long enough to play. In the stock two-handed idle the
  sledgehammer stands upright beside the Citizen's eye, about 2 inches from
  its head.
- The P90 stays small in the Citizen's big hands: its stock rests on the chest
  in front of the shoulder, but the hands cover most of the receiver.
- Both characters share one weapon model. With **Fit to character**, the size
  fitted to the character baked first stays when the other one is baked.
