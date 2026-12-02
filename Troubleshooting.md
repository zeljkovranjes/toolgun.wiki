# Troubleshooting

## No s&box install found

Symptom:

```console
toolgun: no s&box install found
  FACEPUNCH_ENGINE  /mnt/projects/sbox/engine/game  has no sbox or sbox.exe
Install s&box from Steam, or name the folder holding sbox or sbox.exe with --engine or FACEPUNCH_ENGINE.
```

Each line is a place toolgun looked and why it is not an install, after the
search also came up empty (see [Engine](Engine)). `FACEPUNCH_ENGINE` must name
the folder holding `sbox` or `sbox.exe`, such as `sbox-public/game` for a
source build, not the repository root. For an install deeper than the search
goes, start it and run `toolgun engine --choose`: a running s&box is found and
the choice is saved. Or pass it with `--engine` on each run.

## No .sbproj

Symptom: `toolgun: no .sbproj in /home/me/stuff or a folder above it`

The path is not inside a project. Pass the project's folder or its `.sbproj`.

## Not valid JSON

Symptom: `toolgun: /home/me/MyGame/mygame.sbproj is not valid JSON: line 12, column 3: trailing comma before '}'`

The engine refuses the same file. Fix the line named; comments are fine.

## A project the engine opens has errors

`project check` follows the engine's current rules. A `ParentPackage` such as
`facepunch.sandbox#local` came from older launchers: the engine still opens the
project, but no longer reads the parent, so the addon does not compile against
it. Change it to `facepunch.sandbox`.

## The template is not listed

A template folder needs `$ident.sbproj` with a `Metadata.ProjectTemplate`
object, and the file must be valid JSON. Others are left out, as in the
launcher.

## The wrong install is used

Run `toolgun engine --choose` to pick again; the answer replaces the saved
one. `--engine DIR` uses another install for one run.
