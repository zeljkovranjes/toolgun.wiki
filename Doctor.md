# Doctor

`toolgun doctor` reports the machine, the s&box install and how the install
compares to upstream, then lists what needs attention. Paste it into a bug
report, or read `--json` from a script or an agent.

```console
$ toolgun doctor
toolgun 0.1.0, Odin dev-2026-12

System
  os      CachyOS, Linux 7.3.4-1-cachyos
  kernel  7.3.4
  arch    amd64
  cpu     AMD Ryzen 7 7800X3D 8-Core Processor, 8 cores, 16 threads
  ram     30.2 GiB
  gpu     amdgpu 1002:164E
  gpu     amdgpu 1002:7550

s&box
  install        /home/chomnr/.local/share/Steam/steamapps/common/sbox
  found through  Steam
  executable     sbox.exe (the Windows build)
  version        26.11.24a, build 45695632283 from build-pr by DevulTj
  released       2026-11-25 20:31 UTC
  steam          build 26931795 on public, 8.5 GiB
  updated        2026-11-26 05:24 UTC
  engine built   2026-11-26 05:24 UTC

Upstream, Facepunch/sbox-public
  release  26.12.01
  master   e8449df, 2026-12-01 22:34 UTC
           Sync mounts from Facepunch/sbox-mounts@6b803643c4 (#6932)

Problems
  FACEPUNCH_ENGINE /mnt/projects/sbox/engine/game has no sbox or sbox.exe
  Steam has build 27072947 ready to install over 26931795
  1 release(s) behind: 26.12.01 is out, 26.11.24a is installed
```

| Option | What it does |
|---|---|
| `--engine DIR` | Report on this install, as in [Engine](Engine) |
| `--offline` | Leave GitHub alone: no Upstream section |
| `--json` | One JSON object with every field below and `problems`: a list of objects with `kind` (such as `Passed_Over` or `Steam_Update`), `severity` (`error` or `warning`), `message` (the line the text report prints) and `hint` (what to do about it) |

The command always exits with 0; problems are listed, not failed on.

## System

From Odin's `core:sys/info`: the OS's full name and version, the kernel's
version, the architecture, the CPU with its cores and threads, and the RAM.
GPUs come from the registry on Windows (model, driver version, VRAM) and from
`/sys/class/drm` on Linux (kernel driver and PCI vendor:device id). macOS and
the BSDs list none yet.

## s&box

| Row | Where it comes from |
|---|---|
| install, found through, executable | The lookup in [Engine](Engine) |
| version, released | The install's `.version`, which the engine reads in `Application.TryLoadVersionInfo`: version, build id, branch, builder and build date. Source builds have none. |
| checkout | For a source build in `sbox-public/game`, the branch and commit of the git checkout, read from `.git` without running git |
| steam, updated | `appmanifest_590830.acf` of the library holding the install: build id, Steam branch (`public` or a beta), size and when Steam last updated it |
| engine built | When `bin/managed/Sandbox.Engine.dll` was last written |

## Upstream

The latest release and the head of `master` of
[Facepunch/sbox-public](https://github.com/Facepunch/sbox-public), from GitHub's
API. Releases are the repository's `yy.mm.dd` tags; an install's version
belongs to the release it starts with (`26.11.24a` is a hotfix of
`26.11.24`). For a source checkout, GitHub's comparison of its commit with
`master` gives how many commits it is behind.

Requests go through `curl`, which Windows 10 and later, macOS and Linux
distributions ship, all at the same time. Answers are kept for 10 minutes in
toolgun's cache folder (`~/.cache/toolgun` on Linux), as GitHub allows 60
requests an hour without a token; a second run takes about 2 ms. When GitHub
cannot be reached, the reason is listed under Problems and the rest of the
report is unchanged.

## Problems

| Problem | Meaning |
|---|---|
| `<place> <path> <reason>` | A place toolgun looked for s&box that does not hold an install, such as a stale `FACEPUNCH_ENGINE` |
| `no s&box install found` | See [Troubleshooting](Troubleshooting#no-sbox-install-found) |
| `Steam has build N ready to install over M` | The manifest's `TargetBuildID` differs from its `buildid`: restart Steam or let it update |
| `N release(s) behind` | Newer `sbox-public` releases are out than the installed version's |
| `release R is not one of Facepunch/sbox-public's` | The installed version is not a public release, such as a staging build |
| `the checkout is N commit(s) behind` | A source checkout's commit is that far behind `master`: pull and rebuild |
| `upstream not checked: <reason>` | `curl` is missing, GitHub refused (rate limit) or the network is down |
