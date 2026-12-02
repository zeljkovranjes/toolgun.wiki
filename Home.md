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

1. [Installation](Installation): build toolgun and put it on the `PATH`.
2. [Engine](Engine): how toolgun finds s&box.
3. [Projects](Projects): show, list and check projects.
4. [New projects](New-Projects): make a project from a template.
5. [Doctor](Doctor): the machine, the install and what is out of date.
6. [Update](Update): bring s&box up to date, through Steam or git.
7. [GUI](GUI): all of the above in a window.
8. [Troubleshooting](Troubleshooting): when something does not run.

Every command exits with 0 when it worked, 1 when it failed or a checked
project has an error, and 2 for a bad command line.
