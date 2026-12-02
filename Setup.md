# Setup

When toolgun finds no s&box, it offers to set it up: `toolgun setup`, or the
**s&box isn't set up** card in the [GUI](GUI). When s&box is installed but
won't run, `toolgun doctor --fix` (or **Fix** under Doctor's Problems) puts
right what it can.

```console
$ toolgun setup --dry-run
$ toolgun setup
$ toolgun doctor --fix
```

Running setup again only does what is still missing. Anything that needs your
password asks for it through the system's dialog, or prints the command for you.

| System | What setup does |
|---|---|
| Linux with Steam | Installs s&box and its editor through Steam, picks a Proton that runs them, and adds the [hook](Hook) |
| Linux without Steam | Installs Steam from Flathub, then waits for you to sign in |
| Linux from source (`--source`) | Clones `sbox-public`, installs the .NET SDK it needs and builds it |
| macOS | Everything on the [macOS](macOS) page |
| Windows | Installs s&box and its editor through Steam |

## What `doctor --fix` puts right

| Problem | |
|---|---|
| "You must install .NET Desktop Runtime" when the editor starts under Proton | A `DOTNET_ROOT` from your shell setup reached s&box; toolgun keeps it away from s&box and tells you which file sets it |
| Games started from Steam behave differently after Steam was started from a terminal | Steam is restarted the way your desktop starts it |
| A Proton version that can't run s&box | Switched to one that can |
| The .NET SDK a source build needs is missing or too old | Installed |
| Your projects sit on an NTFS drive mounted with ntfs-3g, which adds about 45 s to every editor launch | The drive is switched to the kernel's ntfs3 driver, or `toolgun project move` moves the project to a fast drive |
