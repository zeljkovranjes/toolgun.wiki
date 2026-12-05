# Tools

Besides its screens, toolgun has tools for making content, each in a window of
its own and each with a command.

| Tool | What it does | Command |
|---|---|---|
| [Retargeter](Retargeter) | Moves animations from FBX, glTF, BVH, VMDL and other rigs onto an s&box armature, humans and animals alike | `toolgun retarget` |
| [Rigger](Rigger) | Turns an unrigged humanoid mesh (FBX, OBJ, glTF or GLB) into a rigged, skinned s&box character | `toolgun rig` |
| [Arm Retargeter](Arm-Retargeter) | Moves first-person hand and arm animations, weapons and their graphs onto your FPS arms | `toolgun arm` |
| [Weapon Importer](Weapon-Importer) | Turns a weapon file into an s&box world model, viewmodel and prefabs of the Citizen or the Human holding it | `toolgun weapon` |
| [Ragdoll and hitboxes](Ragdoll-and-hitboxes) | Fits physics bodies, joints and hitboxes to any rigged character, humans and animals alike | `toolgun ragdoll` |
| [LODs and collision](LODs-and-collision) | Makes levels of detail and convex collision for any model, from a quick prop to a million-triangle scan | `toolgun lod` |
| [Material converter](Material-converter) | Turns the materials of glTF, FBX and OBJ models, Unity and Unreal materials and texture sets into s&box materials, terrain materials and decals | `toolgun material` |
| [Unity importer](Unity-importer) | Brings Unity packages, projects and built games into s&box: models, prefabs, scenes, materials and humanoid animations | `toolgun import unity` |
| [Godot importer](Godot-importer) | Brings Godot 3 and 4 projects and exported games into s&box: scenes, prefabs, models with clips, materials, lights and collision | `toolgun import godot` |
| [Unreal importer](Unreal-importer) | Brings Unreal projects and cooked games into s&box: meshes with their LODs and collision, ragdolls, animations, materials and levels with their decals and terrain | `toolgun import unreal` |
| [Asset check](Asset-check) | Finds missing, broken, stale, oversized, duplicate and unused assets in a project, fixes them and undoes the fixes | `toolgun check` |
| [Face shapes](Face-shapes) | Copies facial expressions, visemes and blend shapes from one head onto another and writes it as an s&box model with morphs and lipsync | `toolgun face` |
| [Shader quality](Shader-quality) | Finds what makes a shader or Shader Graph expensive and writes quality tiers that follow the video settings, measured in s&box | `toolgun shader quality` |

![The Tools screen](images/tools-screen.png)

In the [GUI](GUI), **Tools** lists them: tick the ones you use, and they show in
the sidebar under Tools too. **Open** (or the sidebar entry) opens a tool's
window, or brings it to the front when it is open. Ctrl+W closes it.

They all write s&box models into a project's Assets folder, ready for the editor:
make a project first, as [New projects](New-Projects) says.
