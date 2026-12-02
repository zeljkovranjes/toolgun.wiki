# Performance

toolgun is built to answer at once, on large trees and slow file systems.

- **One arena per run.** `main` puts every allocation in one growing arena that
  the exit frees: no allocator bookkeeping and no frees along the way. Short
  lived scratch goes to the temporary allocator.
- **Folders listed with `getdents` on Linux.** `core:os` opens and stats each
  entry of a folder it lists. toolgun reads the entry types `getdents` returns
  in batches and stats only links and entries whose type the file system does
  not report.
- **Nothing read twice.** A command reads each file it needs once and parses it
  in one pass; checks walk the parsed document without copying it.

Measured on a Ryzen 7 7800X3D, warm cache:

| Command | Tree | Time |
|---|---|---|
| `project list` with `core:os` listing | 46 projects, 7,136 folders, 49,857 files on an NTFS FUSE mount | 4.4 s |
| `project list` with `getdents` | Same | 0.37 s |
| `project check` | One project | 3 ms |
| `engine` | Steam install | 3 ms |
| `doctor` | Steam install, first run: two GitHub requests at once | 0.38 s |
| `doctor` | Source checkout, first run: adds GitHub's comparison, about 1 MB | 1.2 s |
| `doctor` | Cached | 2 ms |
| `./build.sh` | | 0.9 s |
| `./build.sh test` | | 2 ms to run |

## The editor

The [hook](Hook) makes s&box's editor itself faster and lighter, in memory.
bullshido through Steam and Proton:

| | Stock | With the hook |
|---|---:|---:|
| Editor window, nothing changed | 99.3 s | 79.4 s |
| Memory 20 s after the window | 6.0 GB | 4.3 GB |
| Fresh clone, cache filled | 106.4 s | 47.8 s |

The [Hook](Hook) page has the native build's numbers, and [macOS](macOS) a Mac's.
