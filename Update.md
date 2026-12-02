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

## Checkouts

People who build the open source editor from `sbox-public` have no Steam
install to update. For a checkout, toolgun runs `git pull --ff-only` in it,
then its Setup, and shows their output as it comes. A pull that cannot
fast-forward (local commits) stops with git's reason. Setup needs the .NET 10
SDK.

## Performance

While it waits, toolgun reads one manifest (about 1 kB) and lists the running
programs every one or two seconds, reads Steam's log only from where it last
ended, and frees what each pass took. A program's output is read without
blocking, so a build server that keeps the pipe open cannot hold the update.
