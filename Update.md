# Update

`toolgun update` brings s&box up to date, and the [GUI](GUI) does the same from
its update window. How depends on the install:

| Install | How it is updated |
|---|---|
| Steam | Steam updates it. toolgun waits until s&box and its editor are closed, asks Steam if it has not started, and follows it to the end |
| Checkout of `sbox-public` | `git pull --ff-only`, then `Setup.sh` (`Setup.bat` on Windows), as its README says under "Staying up to date" |
| Anything else (a copied folder) | Not updated: copy it again from Steam or a checkout |

Following an update Steam makes (here a test library whose manifest a script
rewrites the way Steam does):

```console
$ toolgun update --engine /tmp/test/steamapps/common/sbox
01:26:14  Steam has build 200 for s&box at /tmp/test/steamapps/common/sbox, which has build 100
01:26:14  Waiting for Steam to start the update
01:26:16  Steam queued the update; it starts after the downloads ahead of it
01:26:18  Downloading: 238 MiB of 954 MiB
01:26:20  Installing: 0 KiB of 954 MiB
01:26:21  Installing: 572 MiB of 954 MiB
01:26:23  s&box is up to date: build 200
```

While s&box runs, the first line after the build is:

```console
01:25:43  Waiting for s&box to close (sbox-editor.exe, sbox-dev.exe, crashpad_handler.exe): the update cannot replace files in use. It goes on when you close it.
```

| Option | What it does |
|---|---|
| `--engine DIR` | Update this install only |
| `--branch NAME` | Switch to branch `NAME` and bring `sbox-editor` / `sbox-dev` up to date with it |
| `--editor` | Bring `sbox-editor` (`2129370`) and `sbox-dev` up to date with the current branch |
| `--restart-steam` | Close Steam before changing Steam manifests or user config, then start it again |
| `--all` | Update every install that can be updated, without asking |
| `--dry-run` | Say what would be done, and do nothing |

With several installs (a Steam install, a checkout, a copy), a terminal lists
them, marks those with the same version, and asks which to update: numbers
apart by commas, `a` for all, Enter for the first. Without a terminal the
first is updated. The command exits with 1 when an update fails.

## Steam

Steam does not install an update while s&box or its editor runs, and installs
it by itself once they close. The s&box editor app (2129370) is a small
launcher that runs `sbox-dev.exe` from s&box's own folder, so updating s&box
(590830) updates the editor too, and the launcher running from
`steamapps/common/sbox-editor` counts as s&box running.

1. While programs run from the install or the editor launcher's folder,
   toolgun waits and says which.
2. When Steam has not started 10 s after they close, toolgun hands
   `steam://install/590830` to the Steam client that owns the install's
   library: `steam.exe -- URI` on Windows, `open URI` on macOS, and on Linux
   `steam URI`, `flatpak run com.valvesoftware.Steam URI` or
   `snap run steam URI`.
3. When Steam still has not started 15 s later, toolgun opens Steam's
   Downloads page and asks you to press the update button there.
4. It follows `appmanifest_590830.acf` once a second (`StateFlags`,
   `BytesDownloaded`/`BytesToDownload`, `BytesStaged`/`BytesToStage`,
   `UpdateResult`) and the s&box lines of Steam's `logs/content_log.txt`.

The update is done when the installed build is the one that was waiting and
Steam's update flags are clear. When Steam gives up, toolgun says why, such as
not enough disk space or no internet connection. Stopping toolgun does not stop
Steam.

## Branches and `sbox-editor`

`toolgun branch` lists the branches available for an install, its active branch,
and whether `sbox-editor` and `sbox-dev` match it. Pass a branch name to switch
branches and sync the editor in one step:

```console
$ toolgun branch
install      /mnt/sbox/home/.local/share/Steam/steamapps/common/sbox
kind         Steam, public
branch       public
sbox-editor  Up to date (sbox-dev and sbox-editor (build 22976601) match public)

  Branch              Build     Updated               Notes
  * public            27072947  2026-12-01 22:57 UTC
    staging           27125055  2026-12-03 19:24 UTC  Bleeding edge builds
    borealis          27103817  2026-12-03 01:47 UTC  new renderer

$ toolgun branch staging --restart-steam
$ toolgun update --editor --restart-steam
```

| Option | What it does |
|---|---|
| `NAME` | Switch to this Steam beta branch or git branch and sync `sbox-editor` |
| `--engine DIR` | Inspect or switch this install only |
| `--restart-steam` | Restart Steam so manifest and `localconfig.vdf` edits take effect |
| `--dry-run` | Print what would change without editing files or running commands |
| `--json` | Print branch and `sbox-editor` status as JSON |

On Steam installs, toolgun reads the available branches and their latest build
IDs from Steam's `appcache/appinfo.vdf` for both s&box (`590830`) and
`sbox-editor` (`2129370`). Switching a branch waits for s&box and its editor to
close, restarts Steam when `--restart-steam` is given, updates `BetaKey` in
`appmanifest_590830.acf` and `UserAppConfig` in each user's `localconfig.vdf`,
queues validation (`StateFlags=6`, `FullValidateAfterNextUpdate=1`) on `590830`
(which ships `sbox-dev`) and `2129370` (when installed), and triggers
`steam://validate/590830` and `steam://validate/2129370` after Steam restarts.
`toolgun update --editor` runs the validation step on the current branch so
`sbox-dev` and `sbox-editor` match even when Steam has not queued an update on
its own.

In the GUI, the **Install** screen shows the selected install's branch,
`sbox-editor` sync state, an **Update sbox-editor** button, and the **Branches**
table with **Switch branch…** opening the update window with a **Restart Steam
if running** toggle and live console.

![Install screen showing Branches and Update sbox-editor](images/update-branches.png)

## Checkouts

People who build the open source editor from `sbox-public` have no Steam
install to update. For a checkout, toolgun runs `git pull --ff-only` in it,
then its Setup, and shows their output as it comes. A pull that cannot
fast-forward (local commits) stops with git's reason. Setup needs the .NET 10
SDK.

`toolgun branch` on a checkout lists local branches and `origin/*` refs.
Switching branches refuses a dirty working tree, runs `git fetch --prune origin`,
switches to the branch (`git switch` or `git checkout -B`), runs
`git pull --ff-only`, and runs `Setup` so `sbox-dev` and native binaries match
the new branch. `toolgun update --editor` pulls when the working tree is clean
and runs `Setup` to rebuild `sbox-dev`.

## Performance

While it waits, toolgun reads one manifest (about 1 kB) and lists the running
programs every one or two seconds, reads Steam's log only from where it last
ended, and frees what each pass took. A program's output is read without
blocking, so a build server that keeps the pipe open cannot hold the update.
