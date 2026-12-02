# Projects

A project is a folder with a `.sbproj` file. Commands that take a `PATH` take
the file itself, the folder holding it, or any folder inside the project: like
`sbox-cli`, toolgun walks up to the nearest folder with a `.sbproj`. Without a
`PATH` they start in the working directory. A folder with two `.sbproj` files
is refused with both names.

toolgun reads a `.sbproj` the way the engine does: strict JSON in which
comments are skipped and setting names match without regard to case. Trailing
commas, single quotes and hexadecimal numbers are refused with the line and
column, as the engine refuses them.

## Show a project

```console
$ toolgun project info games/testbox
TestBox
  ident    local.testbox
  type     game
  file     /mnt/projects/sbox/games/testbox/testbox.sbproj
  startup  scenes/basic_example.scene
```

Settings are shown as the engine fills them in when it loads the project
(`ProjectConfig.Init`): a missing `Org` is `local`, a missing `Ident` is the
folder's name in lower case, and a `map` without `Metadata.PrimaryAsset` is
`content`. Empty rows are left out.

| Row | Setting |
|---|---|
| ident | `Org.Ident` |
| type | `Type` |
| file | The `.sbproj` |
| startup | `Metadata.StartupScene` |
| parent | `Metadata.ParentPackage` |
| references | `PackageReferences` |
| summary | `Metadata.Summary` |

## List projects

```console
$ toolgun project list libraries
local.collaborator                           library  collaborator/collaborator.sbproj                             Collaborator
notpointless.chomnr_humanoid_mocap_x         library  humanoid-mocap-x/humanoid-mocap-x.sbproj                     Humanoid Mocap X
notpointless.chomnr_humanoid_mocap           library  humanoid-mocap/humanoid-mocap.sbproj                         Humanoid Mocap
```

Every `.sbproj` under the folder (the working directory by default), sorted by
path: the ident, type, path and title. Projects inside projects are listed too,
such as libraries in a game's `Libraries/`. Hidden folders (`.git`, `.sbox`)
and links to folders are not entered. A file that cannot be read is listed
with `?` and the reason.

## Check a project

```console
$ toolgun project check addons/chomnrs-playground
/mnt/projects/sbox/addons/chomnrs-playground/chomnrs_playground.sbproj
  error  ParentPackage "facepunch.sandbox#local" is not a package ident such as facepunch.sandbox, so the addon is not compiled against its parent
1 error, 0 warnings
```

Errors are settings the engine cannot read or refuses; warnings are settings it
changes on load or files that are not there. The command exits with 1 when
there is an error, so it can gate a commit or a CI job.

| Setting | Error | Warning |
|---|---|---|
| Every setting | Not the JSON the engine reads it as: a string, a list of strings, an object, a whole number, or `true`/`false` (which may not be `null`) | |
| `Title` | Missing, or not 3 to 64 characters | |
| `Type` | Missing, or not `game`, `map`, `menu`, `tool`, `library`, `addon` or `content` | A `map` without `Metadata.PrimaryAsset` loads as `content` |
| `Org` | Empty | Missing: the engine uses `local` |
| `Ident` | Not 2 to 64 lower case letters, digits, dashes and underscores | Missing: the engine uses the folder's name |
| `Schema` | | Missing or below 1: the engine upgrades the project and makes it a `game`. Above 1: newer than toolgun knows |
| `PackageReferences`, `EditorReferences` | An entry that is not a package ident | An entry listed twice |
| `Metadata.ParentPackage` | Not a package ident: the addon is not compiled against its parent | |
| `Metadata.StartupScene` | | Not a file in `Assets/` |

Package idents are read as `Package.TryParseIdentParts` reads them:
`org.package` or `org/package`, or an `sbox.game` or `asset.party` URL, each
with an optional `#version` that is a whole number. `#local` is not a version.

## Open a project in s&box

```console
$ toolgun project open games/testbox --dry-run
steam -applaunch 2129370 -project 'Z:\mnt\projects\sbox\games\testbox\testbox.sbproj'
```

Starts the editor on the project and returns. A native install runs its
`sbox-dev -project PATH`; on Windows, `sbox-dev.exe`. The Windows build on
Linux or macOS goes through Steam, which starts it under Proton with the path as
Wine sees it (`Z:\` is `/`). `--dry-run` prints the command instead, and
`--engine DIR` picks the install as in [Engine](Engine). The project goes first
in the recent projects the [GUI](GUI) lists.

## Next

[New projects](New-Projects) makes a project from a template.
