# Asset check

Asset check reads every file of an s&box project and lists what is wrong with its
assets: references to files that are not there, paths that only work on Windows,
materials whose shader is gone, compiled files older than their sources, textures
far bigger than they are ever drawn, duplicates and files nothing uses. Most
findings come with a fix, every fix run can be undone, and nothing is deleted:
unused files move to a quarantine folder you can put back.

```console
$ toolgun check ~/MyGame
```

Open it from **Tools** in the toolgun window, or **Asset check** under Tools in
the sidebar. Below, a test project (an empty game with sandbox's hydraulics
models copied in) is broken on purpose: a texture moved to another folder,
materials edited after they were compiled, a 4096 x 4096 UI image, a path in
the wrong case and a material pointing at a shader folder that does not exist.

## 1. Check a project

![Checking a project](images/check-open.gif)

**Choose...** the project's folder (or its `.sbproj`), then **Check**. The
check reads the project, its libraries and the s&box install it builds against,
and groups what it finds by kind, errors first. The command it matches is shown
under the path, with **Copy**. A 1,500-file project takes a fraction of a
second; s&box's own citizen addon (4.3 GB, 6,821 files) a few seconds.

| Kind | Severity | What it means | Fix |
|---|---|---|---|
| `missing` | error | A file names an asset that is not in the project, its libraries or the install | Repoint to the file found (when one file of that name exists) |
| `case` | warning, or info when s&box itself loads the file anyway | A path in the wrong case: fine on Windows, broken on Linux for anything that reads the file itself | Repoint to the file's own case |
| `absolute` | error | A path like `C:/Users/me/...` | Repoint to the file in the project |
| `shader` | error | A material's shader is not in the project or the install | Repoint to the shader found |
| `broken` | error | A file that does not parse | none |
| `compile-failed` | error | The compiler gave up on a file | Compile again |
| `stale` | warning | A compiled file older than its source | Compile |
| `not-compiled` | info | A source with no compiled file yet | Compile |
| `oversized` | warning | A texture far bigger than it is ever drawn | Downscale |
| `uncompressed` | warning | A texture stored without compression | Compress |
| `no-mips` | warning | A texture without mips | Make mips |
| `normal-as-color` | warning | A normal map in a colour slot | Move to the normal slot |
| `no-lods` | info | A model without levels of detail | Make LODs ([LOD tool](LODs-and-collision)) |
| `no-collision` | info | A model without collision | Make collision ([LOD tool](LODs-and-collision)) |
| `huge-scene` | warning | A scene too big to open quickly | none |
| `duplicate` | info | The same file more than once | Keep one, repoint the rest |
| `unused` | info | A file nothing in the project uses | Move to quarantine |

How it decides:

- **References** come from materials, models, prefabs, scenes, styles, code and
  every other file s&box reads, with the line they are on. A file that is only
  named in a cloud package the scene uses is a warning, not an error: the editor
  downloads those into `.sbox/cloud`.
- **Stale** compares the checksum each compiled file records of its source
  (the low 32 bits of XXH3-64, the same value s&box writes), not file dates, so a
  fresh clone where every source is newer than its compiled file is not stale.
- **Oversized** compares a texture with the largest size the models using it
  draw it at, in pixels per metre.
- **Duplicates** never move a copy that code names, builds the path of, or
  ships through Resources. The other copies' references are pointed at the one
  that stays before they move.
- **Unused** files are those nothing reaches from the project's scenes, code,
  styles and Resources.

## 2. Fix

![Fixing](images/check-fix.gif)

**Fix** on a finding fixes that one; **Fix all** (Ctrl+Enter) fixes every
finding that has a fix. The confirmation lists every change before it is made;
**Apply** (Ctrl+Enter) makes them, Esc cancels. The result says what changed:
references edited, files moved to the quarantine, images written smaller and
files compiled. Fixes that compile run the s&box compiler: through the editor
when it has the project open, else with the install's content worker.

From the command line, `--fix` takes kinds or `all`, and `--dry-run` prints what
would change:

```console
$ toolgun check ~/MyGame --fix missing,case,shader --dry-run
$ toolgun check ~/MyGame --fix all --yes
```

## 3. Undo

![Undoing](images/check-undo.gif)

Every fix run writes a journal under `<project>/.toolgun/asset-check/<time>`:
a copy of each file before it changed, each file moved to the quarantine and
each file made. **Undo this fix** in the result, **Undo last fix** (Ctrl+Z) at
the top, or `toolgun check ~/MyGame --undo` plays it backwards and gives back
every file byte for byte.

## 4. Filter

![Showing errors only](images/check-filter.gif)

Untick **Errors**, **Warnings** or **Info** to hide them. On the command line,
`--only KINDS` limits the check, `--json` prints the report for scripts, and
`--fail-on error|warning|info|never` sets the exit code, for a build step:

```console
$ toolgun check --fail-on error
```

## Addons and shared projects

![citizen, an addon with no parent game](images/check-shared.png)

A file looks unused to one project when another project uses it. So the
quarantine of unused files is off by default for:

- s&box's own addons (sandbox, citizen and the others in the install);
- library and content projects;
- addons with no parent game.

The report says why, and the GUI shows a banner with **Offer the quarantine
anyway**; on the command line, `--quarantine-shared` turns it on. An addon with
a parent game (a sandbox gamemode, say) keeps its quarantine: its files are its
own.

## Real projects

| Project | Errors | Warnings | Info | Notes |
|---|---|---|---|---|
| sandbox | 9 | 18 | 929 | 98 unused, no quarantine (ships with s&box) |
| citizen | 33 | 27 | 5,222 | 1,267 unused, 78 duplicates, 4.3 GB in 5.2 s |
| menu | 0 | 3 | 15 | 15 unused |
| bullshido | 0 | 4 | 65 | 28 duplicates, 12 unused |
| tgdocs | | | | 1 missing, 101 duplicates, 2,324 unused |
| a 1,577-file sandbox addon | 0 | 1 | 6 | 0.14 s |

sandbox's 9 errors are real: `backup.scene` names
`materials/default/shit.vmat` and `scientist.prefab` names an eyebrows
clothing file, neither of which exists; the editor's console reports the same
files as missing when the game runs.

We checked the fixes in s&box itself, on the 1,577-file addon: an untouched
copy, the copy after Fix all, and a broken copy (a texture moved, a material
edited, an oversized UI image, a path in the wrong case, a wrong shader path)
before and after Fix all, each opened in the editor and played. Broken, the
copy gave 12 missing-asset lines the untouched one does not; after Fix all,
neither fixed copy gave any, and both played.

## macOS and Linux

The check, the fixes and undo run anywhere toolgun runs. Two things differ:

- **Case.** Windows ignores case in paths, and so do s&box's compiler and
  resource system, but Linux does not, nor does anything else that reads the
  file itself. A path in the wrong case is reported on every system.
- **Compiling.** s&box's compiler is a Windows program unless you built s&box
  from source. On Linux, toolgun runs it in the s&box editor's Proton prefix
  (`compatdata/2129370`), so start the editor through Steam once first. We
  tried it with Steam's s&box: a test material compiled in 8 seconds, and one
  naming a texture that is not there failed with the compiler's own message. On
  a Mac it runs in toolgun's own Wine, with s&box installed in its Steam (see
  [macOS](macOS)); that path has not been tried yet, so compile from the
  editor there if it fails. The check, the fixes that need no compiler and undo
  are tested on macOS.
