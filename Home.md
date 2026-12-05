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
2. [Setup](Setup): no s&box yet, or one that does not run? toolgun sets it up.
3. [Engine](Engine): how toolgun finds s&box.
4. [Projects](Projects): show, list and check projects.
5. [New projects](New-Projects): make a project from a template.
6. [Doctor](Doctor): the machine, the install and what is out of date.
7. [Update](Update): bring s&box up to date, through Steam or git.
8. [Hook](Hook): a faster, lighter editor, changed in memory only.
9. [macOS](macOS): the s&box editor on a Mac.
10. [GUI](GUI): all of the above in a window.
11. [Tools](Tools): the [Retargeter](Retargeter) for animations, the [Rigger](Rigger) for characters, the [Arm Retargeter](Arm-Retargeter) for first-person arms and weapons, the [Weapon Importer](Weapon-Importer) for weapon models, [Ragdoll and hitboxes](Ragdoll-and-hitboxes) for physics and hit detection, [LODs and collision](LODs-and-collision) for levels of detail and collision shapes, the [Material converter](Material-converter) for the materials of bought and downloaded packs, the [Unity importer](Unity-importer) for Unity packages, projects and games, the [Godot importer](Godot-importer) for Godot projects and exported games, the [Unreal importer](Unreal-importer) for Unreal projects and cooked games, [Asset check](Asset-check) for missing, broken and wasteful assets in a project, [Face shapes](Face-shapes) for giving one head's expressions and lipsync to another, and [Shader quality](Shader-quality) for shaders that get cheaper on low video settings.
12. [Troubleshooting](Troubleshooting): when something does not run.

Every command exits with 0 when it worked, 1 when it failed or a checked
project has an error, and 2 for a bad command line.
