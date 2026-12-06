# toolgun

toolgun is a toolkit for s&box developers, written in [Odin]: a command line
tool and a desktop app. It works on projects and the s&box install from outside
the editor, as s&box phases out editor libraries: it checks project files by
the engine's own rules, makes new projects from the install's templates, opens
projects in the editor, and finds the install.

[Odin]: https://odin-lang.org

```console
$ toolgun project check ~/MyGame
/home/me/MyGame/mygame.sbproj: no problems found
```

## Start here

1. [Installation](Installation)
2. [Setup](Setup)
3. [Engine](Engine)
4. [Projects](Projects)
5. [New projects](New-Projects)
6. [Doctor](Doctor)
7. [Update](Update)
8. [Hook](Hook)
9. [macOS](macOS)
10. [GUI](GUI)
11. [Tools](Tools)
12. [Troubleshooting](Troubleshooting)

Every command exits with 0 when it worked, 1 when it failed or a checked
project has an error, and 2 for a bad command line.
